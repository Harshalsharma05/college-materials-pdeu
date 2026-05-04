# Unit 5 — The Hadoop Ecosystem: Pig, Hive, Kafka

> **READ THIS FIRST.** This file is built so you don't need to memorize. Every section says **what the thing is**, **why it exists** (the problem it solves), **how to picture it in your head**, and **the exam-quotable one-liner**. If a concept ever feels confusing, that's a signal to slow down at the "intuition" boxes — they're built so the rest follows automatically.
>
> Coverage: every slide from `5 PIG and HIVE.pdf` (87 slides), `Apache Kafka I.pdf` (24 slides), and `Apache Kafka II.pdf` (21 slides), plus supporting context that makes the slides actually click.

---

## Table of Contents

- **§0** — The 30-second mental model of Unit 5
- **§1** — Where we are in the Hadoop ecosystem (recap from Unit 1)
- **§2** — Query Languages for Hadoop (Java, Pig, Hive, HBase)
- **§3** — Levels of Abstraction (the ladder)

**PART A — APACHE PIG**
- **§4** — What Pig is and why it exists
- **§5** — Pig's Big Picture (input → engine → output)
- **§6** — Features of Pig (the 6-feature slide)
- **§7** — Pig vs MapReduce, vs SQL, vs Hive (3 comparison tables)
- **§8** — Applications of Pig
- **§9** — Pig Architecture (Grunt, Parser, Optimizer, Compiler, Execution Engine)
- **§10** — Pig Compilation (the 6-step pipeline → MapReduce jar)
- **§11** — Logical Plan vs Physical Plan vs MapReduce Plan (the three stages)
- **§12** — Data Model (Atom, Tuple, Bag, Map) — the most exam-frequent slide
- **§13** — Speaking Pig Latin (LOAD, FOREACH, FILTER, COGROUP, JOIN, STORE, …)
- **§14** — Compilation deep dive — building logical + physical plans, optimizations
- **§15** — Efficiency: parallelism, algebraic functions, combiners, inefficiencies
- **§16** — High-level Pig examples (5 real scripts from the deck)
- **§17** — Joins in Pig — Repartition Join vs Replicated Join (map-only)
- **§18** — Pig Latin vs SQL — the "why both exist" comparison
- **§19** — Pig: 5 reasons it's an abstraction worth using

**PART B — APACHE HIVE**
- **§20** — What Hive is and why it exists
- **§21** — Hive vs Pig vs Sqoop (sub-projects)
- **§22** — Hive *is not* (3 things) and what it *is* (4 features)
- **§23** — Hive @ Facebook — what they actually use it for
- **§24** — Hive Process (user → Hive → MR → Hadoop)
- **§25** — Architecture (UI, Metastore, HiveQL engine, Executor, HDFS/HBase)
- **§26** — Data flow inside Hive (the 9-step diagram)
- **§27** — Hive Data Types (primitive + complex)
- **§28** — Hive Modes (Local vs MapReduce)
- **§29** — Hive Components — language + 2 execution modes + 2 run modes
- **§30** — Hive Data Units (Databases, Tables, Partitions, Buckets)
- **§31** — DDL (CREATE / SHOW / DESCRIBE / ALTER / DROP)
- **§32** — DML (LOAD DATA INPATH, OVERWRITE vs INTO, partitioned LOAD)
- **§33** — Query examples — SELECT, INSERT OVERWRITE, aggregation, multi-insertion, joins
- **§34** — Partitioning vs Bucketing — the *real* big-data optimization
- **§35** — Managed vs External tables (a slide-implicit but exam-favourite topic)

**PART C — APACHE KAFKA**
- **§36** — Request-Response model and its limits
- **§37** — Event-driven model (loose coupling, offline tolerance, delivery issues)
- **§38** — Software platforms for event-driven apps (the landscape)
- **§39** — Use cases — events, IoT, CDC, near real-time
- **§40** — Why Web APIs are not enough — point-to-point vs pub/sub
- **§41** — Apache Kafka — what it is, why it's special, JMS note, history
- **§42** — Main Components — Producer, Broker, Consumer
- **§43** — Pub/Sub paradigm with Topics
- **§44** — Key Concepts — Topic, Partition, Offset, FIFO inside partition
- **§45** — Log Anatomy (producer side + consumer side)
- **§46** — Kafka Messages — key, value, timestamp, headers, byte arrays
- **§47** — Producers — partitioning strategy (hash key, round robin, custom)
- **§48** — Consumers and Consumer Groups (the magic feature)
- **§49** — Replication — leader, follower, ISR
- **§50** — Fault tolerance — leader failure → replica promotion
- **§51** — Unclean leader election — availability vs consistency tradeoff
- **§52** — Producer guarantees — acks=0, acks=1, acks=all
- **§53** — The Publish primitive — ProducerRecord, serializer, partitioner, batches
- **§54** — Configuration — batch.size, linger.ms, compression.type
- **§55** — Consumers: Pull vs Push (and why Kafka chose pull)
- **§56** — End-to-End path (5 stages of latency)
- **§57** — Log Compaction
- **§58** — Delivery guarantees — at-most-once, at-least-once, exactly-once
- **§59** — Updating the Offset — auto commit vs manual commit, idempotency
- **§60** — Data Retention Policy
- **§61** — Log implementation on file system (.log, .index, .timeindex, segments)

**PART D — REVISION**
- **§62** — Cheat sheet (Pig in 10 lines, Hive in 10 lines, Kafka in 10 lines)
- **§63** — One-line summaries of every comparison
- **§64** — High-probability exam Q&A (40+ questions)
- **§65** — The single mental picture for Unit 5

---

# §0. The 30-second mental model

Unit 5 = **the layer above raw Hadoop that real humans use**.

- Unit 3 taught Java MapReduce — *50 lines* to count words.
- Unit 5 says: nobody writes raw MR for this. Three tools sit on top:

| Tool | One-liner | Built by | Style |
|---|---|---|---|
| **Pig** | Scripting Hadoop in 5 lines instead of 50 | Yahoo | Procedural data-flow |
| **Hive** | "Run SQL on petabytes of HDFS files" | Facebook | Declarative SQL |
| **Kafka** | "Real-time pub/sub bus" between every system | LinkedIn | Distributed log |

Pig + Hive both **compile to MapReduce/Tez/Spark** — they're *productivity wrappers*, not replacements. Kafka is **completely different**: it's not a query engine at all, it's how data **moves in real time** between producers and consumers.

> **The whole unit in one picture:**
>
> ```
>   Apps ─► Kafka ─► Spark Streaming ┐
>                                     ├─► HDFS / S3
>                                     │
>                       Pig + Hive ◄──┘ ─► Reports / BI / Dashboards
> ```
>
> *Kafka brings data in. Pig + Hive ask questions of it.*

---

# §1. Where we are in the Hadoop ecosystem

The Hadoop ecosystem has roughly four layers (slide 2 of the deck):

```
┌─ Business Intelligence / Analytic Layer ──────────────┐
│ Query, Reporting, Data Mining, Predictive Analytics    │
├─ Data Connections ─────────────────────────────────────┤
├─ Management ───────────────────────────────────────────┤
│ ZooKeeper       Chukwa                                  │
├─ Data Access ──────────────────────────────────────────┤
│ Pig       Hive       Avro                               │  ← Unit 5 lives HERE
├─ Data Processing ──────────────────────────────────────┤
│ MapReduce Framework   YARN                              │  ← Unit 3 / 4
├─ Data Storage ─────────────────────────────────────────┤
│ HDFS        HBase                                       │  ← Unit 2
└────────────────────────────────────────────────────────┘
```

**Pig and Hive live at the Data Access layer.** They sit on top of MapReduce/YARN, which sits on top of HDFS. They're how *humans* talk to Hadoop without writing Java.

Kafka isn't on this older layered diagram — it lives **outside** Hadoop, as a *streaming pipe* into and out of HDFS. Newer ecosystem diagrams show Kafka under "Streaming" alongside Apache Storm. (In modern stacks, Kafka often *feeds* HDFS / S3, and Spark Streaming reads from Kafka.)

> **Intuition.** Imagine a giant warehouse (HDFS) full of boxes. MapReduce is a forklift army that processes boxes. Pig is a clipboard-and-checklist for the forklift drivers. Hive is a barcode scanner that lets the manager run SQL queries against the inventory. Kafka is the conveyor belt at the loading dock — boxes arrive in real time and are also handed off to other warehouses simultaneously.

---

# §2. Query Languages for Hadoop

The deck lists four ways to "talk to" Hadoop:

| Language | Description | Audience |
|---|---|---|
| **Java** | Hadoop's *native* language. You write MR by hand. | Developers writing custom MR jobs. |
| **Pig** | Query + workflow language (Pig Latin). | Data engineers building ETL pipelines. |
| **Hive** | SQL-based language (HiveQL). | Analysts and BI users who already know SQL. |
| **HBase** | Column-oriented NoSQL DB on Hadoop. | Apps needing fast random row reads/writes. |

### 2.1 Java is Hadoop's native language

- Hadoop itself is **written in Java**.
- It provides **Java APIs** for: mappers, reducers, **combiners**, **partitioners**, input formats, output formats.
- *Other languages* like Pig and Hive **convert their queries to Java MapReduce code** under the hood.

> **Intuition.** Pig and Hive are not separate engines. They are *translators* — they output the same Java MR jobs you would have written by hand, but a clever optimizer wrote it for you. So writing Pig is like writing Java MR with autopilot.

### 2.2 The Java pain (slide 6 — Java Example)

The classic word-count example in raw Java MR has three blocks:

- **`map`** — splits each line into tokens and emits `(word, 1)`.
- **`reduce`** — sums the 1s for each word.
- **`Job conf`** — wires the classes together, sets input/output classes, formats, paths.

That's ~50 lines for the simplest possible MR. Pig does the same in 5 lines. Hive does it as `SELECT word, COUNT(*) FROM lines GROUP BY word`. **That gap is the entire reason Unit 5 exists.**

---

# §3. Levels of Abstraction (the ladder, slide 5)

```
                 ↑ Less Hadoop visible          ↑ More DB view
       ┌────────┐
       │ HBase  │  ← Queries against tables
       └────────┘
       ┌────────┐
       │ Hive   │  ← SQL-like language
       └────────┘
       ┌────────┐
       │  Pig   │  ← Query and workflow language
       └────────┘
       ┌────────┐
       │ Java   │  ← Write map-reduce functions
       └────────┘
                 ↓ More Hadoop visible          ↓ More map-reduce view
```

> **Intuition.** As you climb the ladder, you stop seeing "MapReduce + HDFS" and start seeing "tables + queries". The bottom of the ladder is *machine-friendly* (cheap, fast, exact control). The top is *human-friendly* (compact, productive, less control). You pick a rung based on how much hand-holding the machine deserves vs how much typing you can stomach.

---

# PART A — APACHE PIG

# §4. What is Pig?

> **Apache Pig** is a **platform for analyzing large data sets**. It consists of a **high-level language** for *expressing* data analysis programs, called **Pig Latin**, plus an **engine** that compiles those programs into MapReduce jobs and runs them on Hadoop.

Three facts the slide highlights:

- **Compiles down to MapReduce jobs** (the engine handles this).
- **Developed by Yahoo!** (so it's the "Yahoo answer to Hadoop ergonomics", just like Hive is Facebook's answer).
- **Open-source** (Apache project).

### 4.1 Pig is *an abstraction over MapReduce*

A common phrasing on the slides:
> "Pig is a tool/platform used to analyze larger sets of data representing them as **data flows**."

In other words, **a Pig script reads top-to-bottom as a pipeline**: load → filter → group → aggregate → store. That linear "do this, then this, then this" is what they mean by *data flow*.

### 4.2 Why we need Pig

- **Java MR is verbose.** ~200 LoC for typical ETL.
- Pig's **multi-query approach** condenses that to ~10 LoC. The slide quotes "**16× development-time reduction**".
- **Pig Latin is SQL-like** — anyone with SQL skills picks it up in hours.
- **Built-in operators** for joins, filters, ordering. **Nested data types** (tuples, bags, maps) that MR doesn't have.

> **Intuition.** Java MR is like writing assembly. Pig is like writing Python. Same machine, very different developer experience.

---

# §5. Pig's Big Picture (slide 9)

```
                ┌────────────────┐
  Pig Latin ──► │                │
  Script        │                │ ──► MapReduce statements ──► Hadoop MapReduce
                │     PIG        │                                       ▲ │
  User-Defined  │  Compile       │                                       │ │
  Functions ──► │  Optimize      │                                       │ ▼
  (UDFs)        │                │                                  Read Data    Write Results
                └────────────────┘                                  ◄────────────────►
                                                                        Hadoop HDFS
```

**Inputs to Pig:**
1. Pig Latin script.
2. UDFs (User-Defined Functions, written in Java/Python/JS).

**Pig does two things:** **Compile** (parse + translate to MR) and **Optimize** (rewrite the script to be cheaper).

**Output:** A series of MapReduce statements that read from / write to HDFS.

---

# §6. Features of Pig (slide 11 — six bullets)

| Feature | What it means |
|---|---|
| **Rich set of operators** | 40+ operators: join, sort, filter, group, foreach, etc. |
| **Ease of programming** | Pig Latin syntax is SQL-like; easy if you know SQL. |
| **Optimization opportunities** | Tasks **optimize themselves** — you focus on *what*, the engine on *how*. |
| **Extensibility** | Add your own operators by writing UDFs. |
| **UDFs** | User-defined functions in Java (and others), embedded in Pig Latin. |
| **Handles all kinds of data** | Structured, semi-structured (JSON), and unstructured (logs). Stores results in HDFS. |

> **Intuition.** "Optimization opportunities" sounds vague but means something concrete: if you write `FILTER X` after `JOIN`, Pig will quietly *push the filter before the join*, so less data is shuffled. You didn't ask for it, you got it free. SQL DBs do this too — it's why declarative languages can be fast.

---

# §7. Three comparisons (Pig vs MapReduce, vs SQL, vs Hive)

### 7.1 Pig vs MapReduce (slide 12)

| Apache Pig | MapReduce |
|---|---|
| Data-flow language | Data-processing paradigm |
| **High-level** | **Low-level**, rigid |
| Joins are easy | Joins are hard |
| SQL knowledge enough | Java knowledge required |
| **Multi-query approach** — short scripts | ~20× more lines for the same task |
| **No compilation step** for the user — every operator becomes an MR job internally | Long compile cycle |

### 7.2 Pig vs SQL (slide 13)

| Pig | SQL |
|---|---|
| **Procedural** ("do this, then this") | **Declarative** ("give me this result") |
| **Schema is optional** (values can be `$0`, `$1`, …) | Schema is **mandatory** |
| **Nested relational** data model (tuples in bags in maps) | **Flat relational** (row × column tables) |
| **Limited query optimization** | More query optimization |

Plus — **Pig Latin extras over SQL:**
- Allows **splits in the pipeline** (one stream → many).
- Can **store data anywhere** in the pipeline (intermediate dumps).
- Can **declare execution plans** (you can hint the optimizer).
- Has explicit **ETL operators** (extract / transform / load).

### 7.3 Pig vs Hive (slide 14)

| Apache Pig | Hive |
|---|---|
| **Pig Latin** language | **HiveQL** language |
| Created at **Yahoo** | Created at **Facebook** |
| Data-flow language | Query-processing language |
| **Procedural** (pipeline paradigm) | **Declarative** |
| Handles **structured + semi + unstructured** | Mostly **structured** |

> **One-liner.** Pig = procedural Hadoop scripting. Hive = SQL on Hadoop. Same engine underneath, different developer experience and audience.

---

# §8. Applications of Apache Pig (slide 15)

Apache Pig is generally used for **ad-hoc processing** and **quick prototyping** by data scientists. Three example use cases on the slide:

- Process huge data sources such as **web logs**.
- Perform data processing for **search platforms**.
- Process **time-sensitive data loads** (data must be ready before a deadline → multi-step pipelines benefit from Pig's structure).

> **Intuition.** Pig shines when the workflow is *many small transformations*: load → clean → tokenize → join → filter → group → store. SQL has to nest those into one giant statement. Pig writes them top-to-bottom like a script. That's *exactly* the ETL pattern.

---

# §9. Pig Architecture (slide 16)

```
        ┌─────────────────────┐
        │   Pig Latin Script  │
        └──────────┬──────────┘
                   ▼
   ┌───────────────────────────────────────┐
   │              Apache Pig                │
   │ ┌────────────┐    ┌─────────────────┐ │
   │ │ Grunt Shell│    │   Pig Server    │ │  ← entry points
   │ └────────────┘    └─────────────────┘ │
   │           ┌─────────┐                  │
   │           │ Parser  │                  │  ← syntax + type-check → DAG
   │           ├─────────┤                  │
   │           │Optimizer│                  │  ← projection, filter pushdown
   │           ├─────────┤                  │
   │           │Compiler │                  │  ← logical plan → MR jobs
   │           ├─────────┤                  │
   │           │ Exec    │                  │  ← submits to Hadoop
   │           │ Engine  │                  │
   │           └─────────┘                  │
   └──────────────────┬────────────────────┘
                      ▼
                  MapReduce
                      ▼
                    HDFS
```

### Pig Components (slide 17)

| Component | Role |
|---|---|
| **Parser** | Checks syntax, type-checks, produces a **DAG** (Directed Acyclic Graph) of logical operators. |
| **Optimizer** | Applies logical optimizations — **projection pushdown**, **filter pushdown**, etc. |
| **Compiler** | Compiles the optimized logical plan into a **series of MapReduce jobs**. |
| **Execution Engine** | Submits jobs to Hadoop in sorted order; the jobs execute and produce results. |

> **What's a DAG?** A directed acyclic graph — a flow chart where arrows only point forward and there are no cycles. Each node is an operator (LOAD, FILTER, JOIN, …). Pig builds this once it parses your script, then walks it.

### Two execution modes (slide 54)

| Mode | What it does | When |
|---|---|---|
| **Local** | Reads/writes the **local file system**. | Testing on small data, no Hadoop cluster. |
| **MapReduce** | Connects to a **Hadoop cluster**, reads/writes **HDFS**. | Production. |

### Two run modes (slide 54)

| Mode | What it does |
|---|---|
| **Interactive** (Grunt shell) | Console — type one statement, see one result. |
| **Batch** | Submit a script (`pig myscript.pig`). |

---

# §10. Pig Compilation Pipeline (slide 18)

The compile pipeline has **6 stages**:

```
Pig Latin Programs
       │
       ▼
  ┌──────────────┐
  │ Query Parser │  → Logical Plan
  └──────────────┘
       │
       ▼
  ┌──────────────┐
  │   Semantic   │  → Logical Plan
  │   Checking   │
  └──────────────┘
       │
       ▼
  ┌──────────────┐
  │   Logical    │  → Optimized Logical Plan
  │  Optimizer   │
  └──────────────┘
       │
       ▼
  ┌──────────────────────────┐
  │ Logical → Physical       │  → Physical Plan
  │   Translator             │
  └──────────────────────────┘
       │
       ▼
  ┌──────────────────────────┐
  │ Physical → MR Translator │  → MapReduce Plan
  └──────────────────────────┘
       │
       ▼
  ┌──────────────────────────┐
  │   MapReduce Launcher     │  → submits a job jar to the Hadoop cluster
  └──────────────────────────┘
```

Six stages, three plans (logical → physical → MR), one jar at the end. Memorize these *names* in order — exam loves this.

> **Intuition.** Same idea as a programming language compiler: source → AST → optimized AST → IR → machine code. Pig adds one extra step because the "machine" is MapReduce, not raw CPU.

---

# §11. Logic Plan vs Physical Plan vs MapReduce Plan

### 11.1 Logical Plan (slide 19)

Example script:
```pig
A = LOAD 'file1' AS (x, y, z);
B = LOAD 'file2' AS (t, u, v);
C = FILTER A BY y > 0;
D = JOIN C BY x, B BY u;
E = GROUP D BY z;
F = FOREACH E GENERATE group, COUNT(D);
STORE F INTO 'output';
```

The logical plan looks like:
```
   LOAD       LOAD
    │          │
    ▼          │
  FILTER       │
     \        /
      \      /
       JOIN
        │
        ▼
      GROUP
        │
        ▼
      FOREACH
        │
        ▼
      STORE
```

Just a DAG of *what to do*, abstracted from MapReduce.

### 11.2 Physical Plan (slide 20)

> **"1:1 correspondence with the logical plan, EXCEPT for: Join, Distinct, (Co)Group, Order. Several optimizations are done automatically."**

Most operators map straight across (FILTER → physical filter, FOREACH → physical foreach). But **Join, Distinct, Group, Order** *require* expansion — they each become a (Map, Reduce) pair because they involve shuffling data across the cluster.

### 11.3 Generation of Physical Plans (slide 21)

The slide shows three stages:

```
LOGICAL PLAN          ARROW           PHYSICAL/MR PLAN
   LOAD  LOAD                          LOAD  LOAD
     │   │                              │   │
   FILTER│                            FILTER│
       \ │            ──►                 ▼ │
        JOIN                            ┌─Map──┐
         │                              │      │
       GROUP                            ├Reduce┤
         │                              ├ Map ─┤
       FOREACH                          │      │
         │                              │Reduce│
       STORE                            └──────┘
                                          FOREACH
                                            ▼
                                          STORE
```

> *"If the JOIN and GROUP BY are on the same key → the two MapReduce jobs would be merged into one."*

That's a key Pig optimization — **multi-query / merge** — saves a whole shuffle stage.

---

# §12. Pig Data Model (slides 11–14, 22–24) — *the* most exam-frequent topic

Pig has **4 data structures** built into the language. The canonical example shown on the slides:

```
( 'alice', { ('lakers', 1), ('iPod', 2) }, [ age → 20 ] )
```

Read it as: a tuple containing 3 fields →
- field 1: an **atom** `'alice'`,
- field 2: a **bag** of two tuples,
- field 3: a **map** `age → 20`.

### 12.1 Atom — a single atomic value

A simple value: `'alice'`, `25`, `3.14`, `'\n'`. Any primitive: int, long, float, double, chararray (string), bytearray.

> **Intuition.** Like a single cell in a spreadsheet.

### 12.2 Tuple — a sequence of fields, each field can be any type

```
('Alice', 25, 'Mumbai')
```

A tuple is **ordered** and **fixed-length** (per definition). Like one row of a SQL table.

> **Intuition.** A tuple is one row.

### 12.3 Bag — a *collection* of tuples

```
{ ('Alice', 25), ('Bob', 30), ('Carol', 28) }
```

Three rules from the slide:
- A bag is a **collection of tuples**.
- **Duplicates are possible**.
- Tuples in a bag can have **different field lengths and field types** (it's a *heterogeneous* collection).

> **Intuition.** A bag is roughly a SQL *table*. The whole world Pig works in is "bags of tuples". Almost every Pig statement transforms one bag into another.

### 12.4 Map — collection of key-value pairs

```
[ name # 'Alice', age # 25 ]
```

- **Key is an atom**, **value can be any type** (atom, tuple, bag, even another map).
- Used for semi-structured fields like JSON-style records.

> **Intuition.** A map is a JSON object. Useful when each record's fields aren't fixed.

### 12.5 Relation — a *named* bag

A named bag at the top level — what you assign to a variable in a Pig script:
```pig
users = LOAD 'users.txt' AS (name:chararray, age:int);
```

`users` is a **relation** (named bag). All Pig operators consume and produce relations.

### 12.6 Control over data flow (slide 15)

```pig
-- Less efficient
spam_urls    = FILTER urls BY isSpam(url);                 -- (expensive UDF)
culprit_urls = FILTER spam_urls BY pagerank > 0.8;

-- More efficient
highpgr_urls = FILTER urls BY pagerank > 0.8;              -- cheap, kills most rows
spam_urls    = FILTER highpgr_urls BY isSpam(url);          -- now isSpam runs on tiny set
```

> **Intuition.** Filter order matters because each filter shrinks the data flowing into the next step. Cheap filters first, expensive last.

### 12.7 Other slide-specific bullet points

- **Fully nested** — bags can hold tuples that hold bags (real-world data is messy and nested).
- More **natural for procedural programmers** than SQL's normalized flat tables.
- **Data is often stored on disk in nested fashion** — easier to keep nested in memory too.
- Facilitates **writing UDFs** (your function gets the whole nested record, not a denormalized join).
- **No schema required** — Pig can run with `$0, $1, $2` if you don't declare types.

### 12.8 UDFs (slide 16)

- Used inline: `spam_urls = FILTER urls BY isSpam(url);`
- Can be used in **many Pig Latin statements**.
- Useful for **custom processing**.
- Can take/return **non-atomic** (nested) values.
- Currently must be written in **Java** (Python/JS support exists in newer versions).

---

# §13. Speaking Pig Latin (slides 17–23) — every operator

### 13.1 LOAD

```pig
newBag = LOAD 'filename'
         <USING functionName()>
         <AS (fieldName1, fieldName2, …)>;
```

- Input is assumed to be a **bag** (sequence of tuples).
- `USING` specifies a **deserializer** (e.g. `PigStorage(',')` for CSV).
- `AS` provides a **schema**.

Example:
```pig
Queries = LOAD 'query_log.txt' USING myLoad()
          AS (userID, queryString, timeStamp);
```

### 13.2 FOREACH

```pig
newBag = FOREACH bagName GENERATE field1, field2, …;
```

- Applies processing to each tuple in a bag.
- Each output field can be:
  - A **fieldname** (passthrough or projection),
  - A **constant**,
  - A **simple expression** (`f1 + f2`),
  - A **predefined function** (`SUM, AVG, COUNT, FLATTEN`),
  - A **UDF** (`sumTaxes(gst, pst)`).

### 13.3 FILTER

```pig
newBag = FILTER bagName BY expression;
```

- Selects a subset of tuples.
- Expression supports **comparison operators** `==, !=, <, >, <=, >=` and **logical connectors** `AND, NOT, OR`.

```pig
some_apples = FILTER apples BY colour != 'red';
some_apples = FILTER apples BY NOT isRed(colour);   -- with a UDF
```

### 13.4 COGROUP — *the* underrated operator

```pig
grouped_data = COGROUP results BY queryString, revenue BY queryString;
```

- **Group two relations** by a common key.
- Produces **nested bags**: for each group, the output is `(group_key, bag_from_left, bag_from_right)`.

Example structure (lakers/kings query example):
```
(lakers, { (lakers, nba.com, 1), (lakers, espn.com, 2) }, { (lakers, top, 50), (lakers, side, 20) })
(kings,  { (kings, nhl.com, 1), (kings, nba.com, 2) }, { (kings, top, 30), (kings, side, 10) })
```

### 13.5 Why COGROUP and not JOIN? (slides 21–22)

A **JOIN** in Pig is *equivalent* to a COGROUP followed by a FLATTEN:

```pig
JOIN results BY queryString, revenue BY queryString;
-- equivalent to:
temp = COGROUP results BY queryString, revenue BY queryString;
join_result = FOREACH temp GENERATE FLATTEN(results), FLATTEN(revenue);
```

So why both?
- **JOIN** does the cross-product directly (you get flat tuples).
- **COGROUP** keeps each side in its own *nested bag* — you can **process the bags before taking the cross product** (e.g., filter, dedupe, aggregate inside a group).
- This **keeps Pig's "single high-level transformation per statement" goal** — COGROUP gives you the raw groups, FOREACH does the transformation, FLATTEN flattens them out.

> **Intuition.** JOIN = "merge and flatten now". COGROUP = "merge but keep both sides separate so I can do something fancy with them per group".

### 13.6 STORE & DUMP

```pig
STORE bagName INTO 'filename' <USING serializer()>;
```

- `STORE` writes to a file.
- `DUMP` prints to console (interactive use only).

### 13.7 Other commands (slide 23)

| Operator | What it does |
|---|---|
| **UNION** | Union of two or more bags. |
| **CROSS** | Cross product of two or more bags. |
| **ORDER** | Order tuples by specified fields. |
| **DISTINCT** | Eliminate duplicate tuples. |
| **LIMIT** | Limit results to a subset. |
| **SPLIT** | Partition one bag into multiple bags by predicates. |
| **DESCRIBE** | Show a relation's schema. |
| **EXPLAIN** | Show the execution plan. |
| **ILLUSTRATE** | Trace sample data through the script (debug). |

### 13.8 Aggregate functions

`COUNT, SUM, AVG, MIN, MAX, TOKENIZE, FLATTEN`.

- `TOKENIZE(line)` → bag of words.
- `FLATTEN(bag)` → unnests a bag into individual tuples.

---

# §14. Compilation Deep Dive (slides 24–34)

> "Pig system does **two tasks**:
> 1. Builds a **Logical Plan** from a Pig Latin script.
>    - Supports **execution platform independence**.
>    - **No data is processed at this stage.**
> 2. Compiles the Logical Plan to a **Physical Plan** and executes.
>    - Converts the Logical Plan into a series of MapReduce statements (in this case, executed by Hadoop MapReduce)."

### 14.1 Building a Logical Plan

> "Verify input files and bags referred to are valid; create a logical plan for each bag (variable) defined."

### 14.2 Logical-plan example walkthrough (slides 26–30)

Script:
```pig
A = LOAD 'user.dat' AS (name, age, city);
B = GROUP A BY city;
C = FOREACH B GENERATE group AS city, COUNT(A);
D = FILTER C BY city IS 'kitchener' OR city IS 'waterloo';
STORE D INTO 'local_user_count.dat';
```

Logical plan as built:
```
Load(user.dat)
   ↓
  Group
   ↓
 Foreach
   ↓
  Filter
   ↓
  STORE
```

Now the **optimizer** does **filter pushdown** (slide 30). The plan becomes:

```
Load(user.dat)
   ↓
  Filter        ← was at the bottom; pushed up to BEFORE Group
   ↓
  Group
   ↓
 Foreach
```

Why? Filtering early → fewer rows to shuffle in the GROUP → cheaper.

> **Intuition.** This is the *single most important* class of optimization in any data system. "Reduce data size as early as possible." DBs do it, Pig does it, Spark does it, Hive does it.

### 14.3 Physical Plan (slide 32)

The physical plan **only happens when output is specified by STORE or DUMP**. Pig is **lazy** — it doesn't process data until you ask for output.

### 14.4 Building the Physical Plan (slides 33–34)

- **Step 1.** Create a Map-Reduce job for each `COGROUP` (each grouping is one shuffle).
- **Step 2.** Push other commands (FILTER, FOREACH, …) **into** the map and reduce functions where possible.
- Some commands need their own MR job — e.g. `ORDER` requires a separate MR job (because global sort needs all reducers to coordinate).

So in our example:
```
   Load(user.dat)
        ↓
      Filter            ← runs in the Map of the Group's MR job
        ↓
   ┌─Map(Group)─┐       ← shuffle/sort for grouping
   │            │
   ├Reduce(Group/Foreach)─┤   ← Foreach runs in the Reduce
   │            │
   └────────────┘
        ↓
      STORE
```

### 14.5 Efficiency in Execution (slide 35)

- **Parallelism**: data is loaded from HDFS in parallel (one mapper per HDFS block); statements compiled into MR jobs run in parallel where possible.

### 14.6 Efficiency with Nested Bags (slides 36–41)

This is a subtle but examable section. The idea:

> "In many cases, the nested bags created in each tuple of a COGROUP statement **never need to physically materialize**."

Why? Because we usually do an **aggregation** on the bag right after grouping (`COUNT(A)`, `SUM(A)`, `AVG(A)`).

If the function is **algebraic** (COUNT, MAX, MIN, SUM, AVG), it can be **structured as a tree** of sub-functions — each leaf works on a *subset* of the data:

```
            SUM (in Reduce)
           /     \
        COUNT    COUNT  (in Combine, on each map output)
```

This is the *same* combiner trick from Unit 3 / 4! Pig automatically uses the Hadoop **Combiner** for algebraic UDFs. **Result:** each map sends a partial count instead of a full bag of tuples → less network shuffle → faster.

- Pig provides an **interface for writing algebraic UDFs** so they get the same optimization.

### 14.7 Inefficiencies (slide 41)

- **Non-algebraic aggregate functions** (e.g. **MEDIAN**) need the **entire bag to materialize** — may **spill to disk** if it doesn't fit in memory.
- Every MR job requires data to be **written to HDFS and replicated**, which is expensive (somewhat offset by parallelism).

> **Intuition.** Algebraic = "you can pre-aggregate per chunk, then combine the partial results". Non-algebraic = "you need to see all the data at once". MEDIAN needs the whole sorted list, so you can't pre-aggregate.

---

# §15. (the same as §14.6–14.7 above, kept logically here)

*Already covered.*

---

# §16. High-level examples (slides 53–61)

### 16.1 Example 1 — Excite log analysis

```pig
raw    = LOAD 'excite.log' USING PigStorage('\t')
         AS (user, id, time, query);
clean1 = FILTER raw BY id > 20 AND id < 100;
clean2 = FOREACH clean1 GENERATE
            user, time,
            org.apache.pig.tutorial.sanitze(query) AS query;
user_groups       = GROUP clean2 BY (user, query);
user_query_counts = FOREACH user_groups
                    GENERATE group, COUNT(clean2),
                             MIN(clean2.time), MAX(clean2.time);
STORE user_query_counts INTO 'uq_counts.csv' USING PigStorage(',');
```

The annotated slide labels each line:
- `LOAD` — read from HDFS.
- `PigStorage('\t')` — input is **tab-delimited text**.
- `AS (...)` — define run-time schema.
- `FILTER … BY` — filter rows on predicates.
- `FOREACH … GENERATE` — for each row, transform.
- `GROUP BY` — group records.
- `FOREACH grouped GENERATE …` — compute aggregations per group.
- `STORE … USING PigStorage(',')` — output as CSV.

### 16.2 Pig Language Features (slide 57)

- **Keywords**: Load, Filter, Foreach Generate, Group By, Store, Join, Distinct, Order By, …
- **Aggregations**: Count, Avg, Sum, Max, Min.
- **Schema**: defined at **query-time**, not when files are loaded (= schema-on-read, just like Hive).
- **UDFs**.
- **Packages** for common input/output formats (PigStorage, BinStorage, JsonLoader, …).

### 16.3 Example 2 — Specifying parallelism

```pig
A = LOAD '$widerow' USING PigStorage('')
       AS (name: chararray, c0: int, c1: int, c2: int);
B = GROUP A BY name PARALLEL 10;
C = FOREACH B GENERATE group,
              SUM(A.c0) AS c0,
              SUM(A.c1) AS c1,
              AVG(A.c2) AS c2;
D = FILTER C BY c0 > 100 AND c1 > 100 AND c2 > 100;
STORE D INTO '$out';
```

- Scripts can take `$args` (e.g. `$widerow`, `$out`).
- `` = ctrl-A delimiter.
- `PARALLEL 10` — explicitly request **10 reduce tasks** (a hint to the engine).

### 16.4 Example 3 — Re-partition Join (slide 59)

```pig
register pigperf.jar;
A     = LOAD 'page_views' USING org.apache.pig.test.udf.storefunc.PigPerformanceLoader()
        AS (user, action, timespent, query_term, timestamp, estimated_revenue);
B     = FOREACH A GENERATE user, (double) estimated_revenue;
alpha = LOAD 'users' USING PigStorage('')
        AS (name, phone, address, city, state, zip);
beta  = FOREACH alpha GENERATE name, city;
C = JOIN beta BY name, B BY user PARALLEL 40;
D = GROUP C BY $0;          -- column by position
E = FOREACH D GENERATE group, SUM(C.estimated_revenue);
STORE E INTO 'L3out';
```

- `register pigperf.jar` — **register a UDF / custom InputFormat jar**.
- `JOIN … PARALLEL 40` — 40 reducers for the join.
- `GROUP C BY $0` — refer to columns by position.
- **Note:** because the JOIN and the GROUP that follows are on the **same key**, Pig can do **both in one MR job** (multi-query optimization).

### 16.5 Example 4 — Replicated Join (slide 60)

```pig
C = JOIN Big BY user, small BY name USING 'replicated';
```

- A **map-only join** — when one side is small enough to fit in memory.
- The small dataset is **broadcast (replicated)** to every mapper.
- No reducer needed → much faster.
- The small dataset must be the **second** in the JOIN.

> **Intuition.** A regular JOIN shuffles both sides by the join key (expensive). A replicated join hands every mapper a tiny lookup table in memory and joins as the big side streams through. Same idea as a "broadcast join" / "map-side join" in Spark/Hive.

### 16.6 Example 5 — Multiple outputs via SPLIT (slide 61)

```pig
A = LOAD 'data' AS (f1:int, f2:int, f3:int);
DUMP A;
-- (1,2,3)
-- (4,5,6)
-- (7,8,9)

SPLIT A INTO X IF f1 < 7,
              Y IF f2 == 5,
              Z IF (f3 < 6 OR f3 > 6);

DUMP X; -- (1,2,3)(4,5,6)
DUMP Y; -- (4,5,6)

STORE X INTO 'x_out';
STORE Y INTO 'y_out';
STORE Z INTO 'z_out';
```

- `SPLIT` is the inverse of `UNION`: one bag → many bags by predicate.
- A tuple can match multiple branches (it's not a partition).

### 16.7 Run independent jobs in parallel (slide 62)

```pig
D1 = LOAD 'data1' …
D2 = LOAD 'data2' …
D3 = LOAD 'data3' …
C1 = JOIN D1 BY a, D2 BY b;     -- independent of C2
C2 = JOIN D1 BY c, D3 BY d;     -- independent of C1
```

The slide notes: "**C1 and C2 are two independent jobs that can run in parallel.**" Pig figures this out from the DAG.

---

# §17. (Joins discussed in §16.4–16.5)

*Already covered.*

---

# §18. Pig Latin vs SQL (slide 63)

| In Pig Latin | In SQL |
|---|---|
| **Lazy evaluation** — data not processed until `STORE` | Query plans solely decided by the system |
| **Data can be stored at any point** during the pipeline | Data **cannot** be stored mid-pipeline |
| **Schema and data types are lazily defined at run-time** | Schema and data types defined at **creation time** |
| Execution plan can be **explicitly defined** (optimizer hints) | The system decides the plan |

> **Intuition.** Pig Latin gives you more *control* (which is also more *responsibility*). SQL is more "tell me what you want, I'll figure out how". Pig optimizers are *less sophisticated* than SQL optimizers, so Pig gives you the steering wheel.

---

# §19. Why Pig? Five reasons (slide 55)

1. **Common design patterns as keywords** — joins, distinct, counts.
2. **Data-flow analysis** — one script can map to multiple MR jobs (you don't think about MR boundaries).
3. **Avoids Java-level errors** — not everyone can write Java.
4. **Interactive mode** — issue commands in a shell and get results.
5. **Compact** — Pig's "abstraction" payoff: 200-line Java MR → 10-line Pig script.

---

# PART B — APACHE HIVE

# §20. What is Hive? (slides 67–69)

> **Apache Hive** is a **data warehousing infrastructure tool** that processes **structured data** in Hadoop. It resides on top of Hadoop to **summarize big data**, and makes querying and analyzing easy.

- Initially developed by **Facebook**.
- Apache Software Foundation took it over → **Apache Hive**.
- **Amazon uses it inside Amazon Elastic MapReduce (EMR)**.

### 20.1 The big idea — "SQL on Hadoop"

Pig is for engineers. But the world is full of **analysts and BI users who only know SQL**. Hive lets *anyone with SQL skills* query Hadoop.

History: Facebook had petabytes in HDFS in 2008 and a team of analysts who couldn't write Java MR. Hive was built so they could write `SELECT … FROM … GROUP BY` and have it compiled into MR.

### 20.2 The mechanism — schema on read

- Traditional databases: **schema on write** — you must define a table *before* loading data.
- Hive: **schema on read** — files sit in HDFS as plain text/Parquet/ORC; you define the schema **when you query**.

This is **huge** for big data because:
- Data arrives in many forms (CSV, JSON, Parquet, Avro).
- You don't want to *rewrite* the data; you want to *interpret* it differently with different schemas.

> **Intuition.** Schema-on-read = "the file is the source of truth, the schema is just a lens". Schema-on-write = "the table definition is the source of truth, the file follows". Hive picks lens-on-demand because petabytes of files don't want to be rewritten.

---

# §21. Hive vs Pig vs Sqoop (slide 68)

The slide explicitly groups three Hadoop *sub-projects*:

- **Sqoop** — **imports/exports data between HDFS and RDBMS** (e.g., MySQL → HDFS).
- **Pig** — **procedural** scripting language platform for MapReduce.
- **Hive** — **SQL-type** scripting platform for MapReduce.

Slide note — three ways to execute MapReduce:
1. Traditional **Java MR** (structured, semi, unstructured data).
2. **Pig** (structured + semi-structured).
3. **Hive (HiveQL)** (structured data).

> **Intuition.** Sqoop is the *bridge* between HDFS and your old MySQL world. Pig is for engineers writing pipelines. Hive is for analysts writing SQL.

---

# §22. Hive is *not*, and Hive *is* (slide 69)

### Hive is NOT:
- A **relational database** (it's a data warehouse on top of one).
- A design for **OLTP** (Online Transaction Processing — fast row-level reads/writes).
- A language for **real-time queries** or **row-level updates**.

### Features of Hive:
- **Stores schema in a database** and processed data in **HDFS**.
- Designed for **OLAP** (Online Analytical Processing — big aggregations).
- Provides **HiveQL / HQL** — a SQL-type language.
- **Familiar, fast, scalable, extensible.**

### What Hive provides (slide 70):
- **ETL** (Extract, Transform, Load).
- **Structure** (tables, columns, types).
- **Access to different storage** (HDFS or HBase).
- **Query execution via MapReduce** (or Tez or Spark in newer versions).

### Key building principles:
- **SQL is a familiar language.**
- **Extensibility** — Types, Functions, Formats, Scripts.
- **Performance.**

> **OLTP vs OLAP** — OLTP is your bank app (fast small transactions, ACID). OLAP is your business analytics dashboard (huge aggregations, no rush, run overnight). Hive is OLAP. MySQL is OLTP. Don't confuse the two.

---

# §23. Hive @ Facebook — what they actually use it for (slide 71)

- **Summarization**
  - Daily/weekly aggregations of impression/click counts.
  - Complex measures of user engagement.
- **Ad hoc Analysis**
  - "How many group admins by state/country?"
- **Data Mining (assembling training data)**
  - User engagement as a function of user attributes.
- **Spam Detection**
  - Anomalous patterns for site integrity.
  - Application API usage patterns.
- **Ad Optimization**
- *And too many to count.*

> **Intuition.** This is the canonical OLAP workload. None of these is "show me one user's profile" (that's OLTP). All of them are "aggregate billions of rows, group by something". That's Hive's home turf.

---

# §24. Hive Process (slide 72)

```
   User ── Hive queries ──► Hive ── MapReduce tasks ──► Hadoop
```

User talks to Hive in HiveQL. Hive translates to MR. Hadoop runs the MR. Result comes back.

---

# §25. Architecture of Hive (slides 73–74)

```
┌──────────────────────────────────────────────────────┐
│                USER INTERFACES                        │
│   Web UI    Hive Command Line    HD Insight (Win)     │
└──────────────────────┬───────────────────────────────┘
                       │
            ┌──────────┴───────────┐
            ▼                      ▼
   ┌────────────────┐   ┌──────────────────────┐
   │   Meta Store   │ ◄─┤  Hive QL Process     │
   │ (schemas, etc) │   │  Engine              │
   └────────┬───────┘   ├──────────────────────┤
            │           │   Execution Engine   │
            │           ├──────────────────────┤
            └──────────►│      MapReduce       │
                        └──────────┬───────────┘
                                   ▼
                       ┌────────────────────────┐
                       │  HDFS or HBASE Storage │
                       └────────────────────────┘
```

The 5 components from the table on slide 74:

| Unit | Operation |
|---|---|
| **User Interface** | Hive supports Web UI, command line, **HD Insight** (Windows server). Hive creates interaction between user and HDFS. |
| **Meta Store** | Chooses respective database servers (MySQL/Postgres) to store **schema/metadata** of tables, databases, columns, data types, **HDFS mapping**. |
| **HiveQL Process Engine** | HiveQL is similar to SQL for querying schema info from the Metastore. It **replaces writing MapReduce in Java** — write a query, it becomes an MR job. |
| **Execution Engine** | The **conjunction** between HiveQL Process Engine and MapReduce. Processes the query, generates results "as same as MapReduce results". Uses the flavor of MR. |
| **HDFS / HBase** | The data storage. |

### The Metastore — *the* component to remember

Without the Metastore, Hive would just be a folder of files. The Metastore knows:
- What tables exist.
- What columns each table has.
- The data types of each column.
- Where on HDFS each table's files live.
- How tables are partitioned.

It's a regular RDBMS (MySQL/PostgreSQL). When you `CREATE TABLE`, you're updating the metastore — *not* moving data.

> **Intuition.** Metastore = **the lens factory**. The files in HDFS are just bytes. The Metastore tells Hive "interpret bytes 0–1000 as a CSV with these columns". Drop the Metastore and your data is still there but Hive can't read it.

---

# §26. Data Flow inside Hive (slide 75)

The 9-step flow when a user runs a query:

```
   ┌──────────────────────── HIVE ─────────────────────────┐
   │                                                        │
   │   ┌───────────────┐                                    │
UI ┼─► │ 1. executeQry  │                                    │
   │   │     Driver     │ ◄─────9. sendResults───┐           │
   │   │                │ ─────6. executePlan──► │ Execution │
   │   │                │                        │  Engine   │
   │   │   2.getPlan    │                        │           │
   │   │   3.getMetadata▼                        │           │
   │   │  ┌──────────┐                  7. Metadata ops      │
   │   │  │ Compiler │ ◄──4.sendMetadata──── ┌─────────┐    │
   │   │  └────┬─────┘                       │Metastore│    │
   │   │       │ 5.sendPlan                  └─────────┘    │
   │   │       └──► back to Driver                           │
   │   │                                                      │
   │   │   8.fetchResults ──► UI                              │
   │   └───────────────────────────────────────────────────── │
   └────────────────────────────────────────────────────────────┘
                          │
                          ▼  (Hadoop)
                   MapReduce + HDFS
```

The 9 steps (in order):
1. **executeQuery** — UI sends query to Driver.
2. **getPlan** — Driver asks Compiler for a plan.
3. **getMetadata** — Compiler asks Metastore for schema info.
4. **sendMetadata** — Metastore returns it.
5. **sendPlan** — Compiler sends plan back to Driver.
6. **executePlan** — Driver tells Execution Engine to run.
7. **Metadata ops** — Execution Engine reads Metastore again as needed.
8. **fetchResults** — Driver fetches results.
9. **sendResults** — Driver sends to UI.

(Plus an arrow from Execution Engine to **MapReduce + HDFS** in Hadoop.)

> **Intuition.** Driver = traffic cop. Compiler = planner. Metastore = catalog. Execution engine = the worker that talks to Hadoop. The user only sees steps 1, 8, 9.

---

# §27. Hive Data Types (slide 76)

### Primitive
1. **Numeric** — integral, float, decimal.
2. **String** — char, string.
3. **Date/Time** — timestamp, date, interval.
4. **Miscellaneous** — Boolean, binary.

### Complex
1. **Arrays** — collection of same entities. `array<data_type>`.
2. **Maps** — key-value pairs. `map<primitive_type, data_type>`.
3. **Structs** — collection of complex data with comments. `struct<col_name : data_type [COMMENT col_comment], …>`.
4. **Unions** (slide says "Units" — typo for `uniontype`) — collection of heterogeneous data types. `uniontype<data_type, data_type, ...>`.

> **Intuition.** Hive has *richer* data types than vanilla SQL precisely because Hadoop data is messy. JSON-like maps and structs and arrays are first-class. SQL can do this too with newer versions, but Hive had it earlier.

---

# §28. Different Modes of Hive (slide 77)

Two operational modes based on how much data and how many nodes:

1. **Local Mode** — when Hadoop has one data node and the dataset is small. Processing is very fast on small local data.
2. **MapReduce Mode** — when data is spread across multiple data nodes. More efficient for large datasets.

(Same idea as Pig's local vs MR mode.)

---

# §29. Hive Components (slide 78)

The same "two components / two modes" structure as Pig:

- **Two main components:**
  1. **High-level language** (HiveQL) — set of commands.
  2. **Two execution modes** — Local (local FS) and MapReduce (HDFS cluster).
- **Two run modes:**
  1. **Interactive** mode (console).
  2. **Batch** mode (submit a script).

---

# §30. Hive Data Units (slides 79, 82–83)

### "Hive deals with structured data" (slide 79) — re-uses RDBMS concepts:

- **Database** — set of tables, used for name-conflict resolution.
- **Table** — set of rows that have the same schema (same columns).
- **Row** — a single record; a set of columns.
- **Column** — provides value and type for a single value.

> "Very similar to SQL and Relational DBs."

### Three storage levels (slide 82)

```
Table   →   Partitions   →   Buckets
```

- **Table** — maps to an **HDFS directory**. Example: `Table R: users all over the world`.
- **Partition** — maps to **sub-directories under the table**. Example: partition R by country name. *It is the user's responsibility to upload the right data to the right partition.*
- **Bucket** — maps to **files** under each partition. Created by a **hash function on a column**.

### Data Model (Cont'd) (slide 83)

```
HDFS                                MetaStore
─────                                ─────────
/hive/clicks                       Tables  →  clicks  ─┐
/hive/clicks/ds=2008-03-25                              ├─► Schema
/hive/clicks/ds=2008-03-25/0                            │   Library
                                                        │   #Buckets=32
            (logical                                    │   Bucketing Info
             partitioning)                              │   Partitioning Cols
            (hash                                       │
             partitioning)                              │
                                                        │
```

**Key insight:** the Metastore holds the table **schema**, **library** (input/output formats), **#Buckets** count, **bucketing info**, and **partitioning columns**. The data is on HDFS, but how to interpret it lives in the Metastore.

---

# §31. Hive DDL — Data Definition Language (slide 80)

Hive DDL commands look exactly like SQL DDL:

| Command | Example |
|---|---|
| **CREATE TABLE** | `CREATE TABLE sample (foo INT, bar STRING) PARTITIONED BY (ds STRING);` |
| **SHOW TABLES** | `SHOW TABLES '.*s';` (regex match) |
| **DESCRIBE** | `DESCRIBE sample;` |
| **ALTER TABLE** | `ALTER TABLE sample ADD COLUMNS (new_col INT);` |
| **DROP TABLE** | `DROP TABLE sample;` |

### A more elaborate `CREATE TABLE`

```sql
CREATE TABLE table_name (
  id          int,
  dtDontQuery string,
  name        string
)
PARTITIONED BY (date string);
```

Two slide annotations:
- **"Schema is known at creation time (like DB schema)."**
- **"Partitioned tables have sub-directories, one for each partition."**

> **Big takeaway: "A table in Hive is an HDFS directory in Hadoop."**

---

# §32. Hive DML — Data Manipulation Language (slide 81)

```sql
LOAD DATA LOCAL INPATH './sample.txt' OVERWRITE INTO TABLE sample;

LOAD DATA INPATH '/user/falvariz/hive/sample.txt'
   INTO TABLE partitioned_sample
   PARTITION (ds='2012-02-24');
```

Slide annotations:
- **`LOCAL`** → load from local file system (without LOCAL → load from HDFS).
- **`OVERWRITE`** → delete previous data in the table; without it → augment.
- **`PARTITION (ds=...)`** → must specify a partition for partitioned tables.

> "Loaded data are files copied to HDFS under the corresponding directory."

So `LOAD DATA` literally just **moves a file** into the right HDFS folder — no parsing, no validation. The schema is applied later when you query (schema on read).

---

# §33. Query Examples — SELECT, JOIN, multi-insert (slides 84–88)

### 33.1 Select & Filter (slide 84)

```sql
SELECT foo FROM sample WHERE ds='2012-02-24';

INSERT OVERWRITE DIRECTORY '/tmp/hdfs_out'
   SELECT * FROM sample WHERE ds='2012-02-24';

INSERT OVERWRITE LOCAL DIRECTORY '/tmp/hive-sample-out'
   SELECT * FROM sample;
```

- `SELECT … WHERE` — standard SQL.
- `INSERT OVERWRITE DIRECTORY` — create an **HDFS directory** for the output.
- `INSERT OVERWRITE LOCAL DIRECTORY` — create a **local directory** for the output.

### 33.2 Aggregation & Grouping (slide 85)

```sql
SELECT MAX(foo) FROM sample;

SELECT ds, COUNT(*), SUM(foo)
  FROM sample
GROUP BY ds;

-- Hive allows the FROM clause to come FIRST !!
FROM sample s
INSERT OVERWRITE TABLE bar
   SELECT s.bar, count(*) WHERE s.foo > 0
   GROUP BY s.bar;
```

> "This new syntax is to facilitate the **multi-insertion**."

That last statement is unusual — the **`FROM` comes before `INSERT/SELECT`**. Why? It's the syntax that supports **multi-insertion**: scan the table once, write to many destinations.

### 33.3 Multi-Insertion (slide 86)

```sql
FROM page_view_stg pvs

INSERT OVERWRITE TABLE page_view PARTITION(dt='2008-06-08', country='US')
   SELECT pvs.viewTime, … WHERE pvs.country = 'US'

INSERT OVERWRITE TABLE page_view PARTITION(dt='2008-06-08', country='CA')
   SELECT pvs.viewTime, … WHERE pvs.country = 'CA'

INSERT OVERWRITE TABLE page_view PARTITION(dt='2008-06-08', country='UK')
   SELECT pvs.viewTime, … WHERE pvs.country = 'UK';
```

**One table scan → three writes.** Massive performance win when you'd otherwise scan three times.

### 33.4 Dynamic partition insertion (slide 87)

```sql
INSERT OVERWRITE TABLE table_name
PARTITION (col1, col2)
   SELECT column_list, col1, col2 FROM source_table;

INSERT OVERWRITE TABLE page_view
PARTITION (dt, country)
   SELECT viewTime, userId, dt, country FROM page_view_stg;
```

Hive figures out the partition values **from the data**, creating the partitions on the fly.

### 33.5 Joins (slide 88)

```sql
CREATE TABLE customer (id INT, name STRING, address STRING)
   ROW FORMAT DELIMITED FIELDS TERMINATED BY '#';

CREATE TABLE order_cust (id INT, cus_id INT, prod_id INT, price INT)
   ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';

SELECT * FROM customer c JOIN order_cust o ON (c.id = o.cus_id);

SELECT c.id, c.name, c.address, ce.exp
  FROM customer c
  JOIN (SELECT cus_id, sum(price) AS exp
          FROM order_cust
         GROUP BY cus_id) ce ON (c.id = ce.cus_id);
```

- **`ROW FORMAT DELIMITED FIELDS TERMINATED BY`** — what character separates fields in the file. `'#'` for one table, `'\t'` (tab) for another.
- Standard SQL `JOIN ... ON ...` syntax.
- Sub-queries work like in SQL.

---

# §34. Partitioning vs Bucketing — *the* big-data optimization

Although the deck shows them as just "data units", in practice these are **the two performance-defining choices** in Hive.

### 34.1 Partitioning

- **Definition.** A subdirectory on disk, keyed by a column value.
- **Effect on queries.** Filtering on the partition column **skips entire directories** (this is **partition pruning**).
- **Layout example:**

```sql
CREATE TABLE logs (msg STRING, level STRING)
PARTITIONED BY (dt STRING);

-- Files on HDFS:
-- /warehouse/logs/dt=2026-04-30/file1
-- /warehouse/logs/dt=2026-05-01/file1
-- /warehouse/logs/dt=2026-05-02/file1

SELECT * FROM logs WHERE dt='2026-05-01';
-- Reads ONLY the dt=2026-05-01 directory. 1000× faster on PB-scale.
```

### 34.2 Bucketing

- **Definition.** A fixed number of files per partition, split by a **hash function on a column**.
- **Two benefits:**
  - **Sampling.** Read just one bucket → exactly 1/N of the data.
  - **Map-side joins.** If both tables are bucketed by the same key with the same number of buckets, joins become much cheaper because matching keys are guaranteed to be in matching files.

```sql
CREATE TABLE users (id INT, name STRING, age INT)
   CLUSTERED BY (id) INTO 8 BUCKETS;
```

> **Intuition.** Partitioning = "pick a column whose value you usually filter by, and store data in folders named after it". Bucketing = "within each folder, hash-split into N files so we can do clever joins/sampling". Both are about not reading data you don't need.

---

# §35. Managed vs External tables — exam favourite

Not on a single slide but implied throughout (`/user/hive/warehouse/...` is the *managed* warehouse path):

| | **Managed (Internal)** | **External** |
|---|---|---|
| Data location | Hive's warehouse (`/user/hive/warehouse/`) | Anywhere — you specify the path |
| `LOAD DATA` behavior | **Moves files** into the warehouse | Just **registers the location** |
| `DROP TABLE` behavior | **Deletes the data files** | **Keeps the data files** (drops only metadata) |
| Use when | Hive owns the data exclusively | Multiple tools share the same data |

```sql
CREATE EXTERNAL TABLE logs (...)
LOCATION 's3://my-bucket/logs/';
```

> **Rule of thumb.** If Spark / Pig / other tools also read those files → use **EXTERNAL**. If only Hive reads them → MANAGED is fine.

---

# PART C — APACHE KAFKA

# §36. The Pre-Kafka Problem — Request-Response (Kafka I, slides 2–3)

The classic web pattern is **client → request → server → response**:

```
Server  ◄─request──  Client
        ──response─►
```

This is **synchronous** and works great for "fetch the homepage". The problems show up at scale.

### Request-Response: some problems (slide 3)

- **Bad for multiple receivers** — if 5 systems all need that response, you have to call the server 5 times.
- **Tightly coupled** — client must know server URL, format, version.
- **Client is waiting** — the client thread blocks. Blocked threads = wasted resources.
- **Web Service chaining** — A calls B calls C calls D. If D is slow, A waits.

> **Intuition.** Request-response is fine when one client wants one answer. It breaks the moment many things care about the same event.

---

# §37. Event-Driven Model (slides 4–5)

```
Generators ──┬─► [ Distribution Layer ] ─┬─► Consumer
             │                            │
             └─►                          └─► Consumer
                                          │
                            Long-Lived Connections
```

### Considerations (slide 5)

- **Loosely coupled** — generators don't know consumers.
- **Works even though clients are offline** — events are stored; consumers catch up later.
- **Message delivery issues** — duplicates, ordering, retries.

> **Intuition.** Switch from "I'll call you when I need the answer" to "I'll publish announcements; whoever cares can listen." Generators just keep working; consumers come and go at their own pace.

---

# §38. Software platforms for event-driven apps (slide 6)

The slide shows the landscape: **ActiveMQ, RabbitMQ, Oracle WebLogic Server, Apache Pulsar, Confluent Cloud, Pravega, Amazon Kinesis, Oracle Event Hub Cloud, Aiven, CloudKarafka, Solace, Oracle Cloud Infrastructure Streaming, Oracle Advanced Queuing, Azure Event Hub, Strimzi (xkok)**.

That entire industry is "Kafka or a Kafka competitor." For exams: **Kafka, RabbitMQ, ActiveMQ, AWS Kinesis, Azure Event Hub** are the names to know.

---

# §39. Use cases for the event-driven model (slide 7)

- **Managing "Events"**:
  - Anything that happened (or didn't happen).
  - A **change in the state**.
  - A condition that triggers a **notification**.
- **IoT (Internet of Things)** as a data source.
- **Change Data Capture (CDC)** for databases.
- **Near real-time** data processing.
- (Many more.)

---

# §40. Why event-driven over Web APIs? (slides 8–10)

### Web APIs as an "internal bus" for microservices

Microservices typically communicate via REST APIs. That's **point-to-point** — each service knows its dependencies' URLs.

### Point-to-Point pattern (slide 9)

> "A point-to-point channel delivers a message to **exactly one** consumer that is reading from the channel. Each service depends on other services directly. Services are directly coupled to each other's APIs. Services know about and understand their dependencies."

### Pub/Sub pattern (slide 10)

```
   ┌─Microservice─┐
   │              │ ─┐
   ├──────────────┤  │
   │              │  ├─► Message Bus ◄─┤ Microservice
   ├─Microservice─┤  │                  │
   │              │ ─┘
   └──────────────┘
```

- Services **publish messages** to a common message bus.
- Other services **subscribe**.
- The publishing service has **no knowledge** of subscribers.
- Subscribers have **no knowledge** of publishers.
- Services are **completely decoupled**.
- They are coupled only **to the message format**.

> **Intuition.** Replacing N×M point-to-point connections with N+M pub/sub connections. That's the *entire* business case for Kafka. As you add new consumers, you don't touch any producer.

---

# §41. Apache Kafka (Kafka I, slide 11)

> **Apache Kafka** is a **distributed publish-subscribe messaging system**, designed for processing of **real-time activity stream data** (logs, metrics, collections, social media streams, …).

Five facts the slide highlights:

- **Distributed pub-sub messaging system.**
- **Designed for real-time activity stream** processing.
- **Does NOT use JMS** (Java Messaging Service) API and standards.
  - JMS is the standard Java messaging API. Kafka skipped it because JMS doesn't fit Kafka's design (high throughput, log-based storage, partitioning).
- **Maintains feeds of messages in *topics*.**
- **Initially developed at LinkedIn**, then part of Apache.
- **Current commercial version** by **Confluent** (a company spun out of LinkedIn).

> **Intuition.** Think of Kafka as a *durable, partitioned, replayable log* with pub/sub on top. That's it. Three words: log, distributed, pub/sub.

---

# §42. Main Components (slide 12)

```
              APACHE KAFKA CLUSTER
   ┌──────────┬──────────┬──────────┐
   │          │          │          │
   │ BROKER   │ BROKER   │ BROKER   │
   │          │          │          │
   └──────────┴──────────┴──────────┘
        ▲                      │
        │                      ▼
   PRODUCER                CONSUMER
   PRODUCER                CONSUMER
   PRODUCER                CONSUMER
```

- **Producer** — application that **publishes data** to a Kafka cluster (which is made of **brokers**).
- **Broker** — a Kafka **server** that receives + stores data when a producer publishes.
- **Consumer** — reads data from a broker at a **specified offset** (position).

> **Intuition.** Producer = writer. Broker = the disk + the postman. Consumer = reader. Brokers form a cluster for scale and redundancy.

---

# §43. Pub/Sub Paradigm with Topics (slide 13)

```
                     ┌──────── Broker(s) ────────┐
   Producer ────────►│                            │
                     │   ┌─────────────────┐      │
   Producer ────────►│   │     Topic 1     │ ────►│ Consumer
                     │   └─────────────────┘      │
                     │   ┌─────────────────┐      │
   Producer ────────►│   │     Topic 2     │ ────►│ Consumer
                     │   └─────────────────┘      │
                     └────────────────────────────┘
```

Producers send to topics. Consumers subscribe to topics. Brokers hold topics. The broker is the **decoupling layer**.

---

# §44. Key Concepts (slide 14)

This slide is a *gold mine* — every word matters:

- A **Topic** is a **category/feed name** to which records are stored and published.
- Each Topic is **divided into partitions**.
- Each partition is an **ordered, immutable sequence of messages that is continually appended to**.
- **The message order is only guaranteed inside a partition** (the FIFO property is only inside a partition).
- A message in a partition is identified by a sequence number called **offset**.
- **Consumers subscribe** to topics.
- Consumers with **different group-id** receive **all** messages of the topics they subscribe to. **They consume the messages at their own speed.**
- **Consumer offsets are persisted** by Kafka with a **commit / auto-commit** mechanism.

> **Intuition (the most important paragraph in this whole document):**
>
> A topic is a **log**. The log is **split** into N partitions for parallelism. Each partition is its **own** ordered log — order *within* a partition is guaranteed; order *across* partitions is not. Each message has a sticky number (the **offset**) that never changes. Consumers track *their own* offset, so two consumers can be at different positions in the same partition and that's fine.

---

# §45. Log Anatomy (slides 15–17)

### 45.1 The log (slide 15)

```
              Data Source
                  │ writes
                  ▼
   Log: [ 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 ]
                       │ reads          │ reads
                       ▼                ▼
              Destination 1      Destination 2
              (offset 4)         (offset 7)
```

A *single source* writes to a log. *Multiple destinations* read independently, each at their own offset.

### 45.2 Producer side (slide 16)

```
Partition 0   Partition 1   Partition 2
[ 0 ]         [ 0 ]         [ 0 ]
[ 1 ]         [ 1 ]         [ 1 ]
[ 2 ]         [ 2 ]         [ 2 ]
[ 3 ]         [ 3 ]         [ 3 ]
[ 4 ]         [ 4 ] ◄ write [ 4 ]
[ 5 ]                       [ 5 ] ◄ write
[ 6 ]
[ 7 ] ◄ write
                                              new ↓
```

> "**Partitions are the way that Kafka provides scalability and redundancy.**"

A topic is broken into multiple partitions; new messages get appended at the *end* of one partition (chosen by the producer's partition strategy, see §47).

### 45.3 Consumer side (slide 17)

```
Partition: [ 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 ]
                       ▲          ▲
                       │          │
                  Consumer-1   Consumer-2
                  (offset 3)   (offset 5)
```

> "**Each consumer has its own view about the partition.**"

Two consumers reading the same partition can be at different offsets. They don't interfere — Kafka just streams from disk to whichever offset each one asked for.

---

# §46. Kafka Messages (slide 18)

A Kafka message contains:
- **Key** (optional).
- **Value**.
- **Timestamp**.
- **Headers** (optional).

Plus important properties:
- **All data is stored as byte arrays** (Kafka is bytes-in, bytes-out).
- The producer provides **serializers** to convert keys/values to byte arrays.
- Key and value can be **any data type** (as long as you have a serializer).

> **Intuition.** Kafka doesn't care what you put in. It only cares about: "what partition?", "what's the offset?", "how do I serialize/deserialize?". Schemas are *your* problem (or, in big setups, you use a Schema Registry like Confluent's, but that's out of scope for the slide deck).

---

# §47. Producers — Partitioning Strategy (slide 19)

> "The partitioning strategy is **specified by the Producer**."

Three options:
1. **Default — hash of the message key:** `partition = hash(key) % number_of_partitions`. Same key → same partition → in-order.
2. **No key specified:** messages are sent to partitions on a **round-robin** basis (load-balanced, but no per-key ordering).
3. **Custom partitioner class** — developers can write their own partitioning logic.

> **Intuition.** When in doubt, set a key. Same user_id always goes to the same partition → all events for that user are in order. No key = round-robin = max throughput but no ordering guarantees beyond "within partition".

---

# §48. Consumers and Consumer Groups (slides 20–22)

The single most distinctive feature of Kafka.

### Definition

> "Consumers sharing the **same group-id** will be assigned to **one (or several) partition(s)** of the topics they subscribe to. They only receive messages from their partitions. So a constraint appears here: **the number of partitions in a topic gives the maximum number of parallel consumers**."

> "The assignment of partitions to consumers can be automatic and performed by Kafka (through ZooKeeper). If a consumer stops polling or is too slow, a process called **'re-balancing'** is performed and the partitions are re-assigned to other consumers."

> "When a consumer group consumes the partitions of a topic, **Kafka makes sure that each partition is consumed by exactly one consumer in the group.**"

### Picture (slide 21)

```
              ──── Kafka Cluster ────
              Server 1     Server 2
              ┌─────┐      ┌─────┐
              │P0│P3│      │P1│P2│
              └──┬──┘      └──┬──┘
                 │            │
       ┌─────────┴───┐  ┌─────┴───────────────┐
       ▼     ▼      ▼  ▼     ▼     ▼     ▼
       C1   C2     C3  C4    C5    C6
   ── Group A ──   ── Consumer Group B ──
```

In this diagram:
- **Group A** has 2 consumers; the topic has 4 partitions → each consumer gets 2 partitions.
- **Group B** has 4 consumers; each gets one partition (1:1).
- **Both groups** receive **all** messages — the topic is fanned out across groups, balanced within a group.

### Idling consumer (slide 22)

```
Topic with 3 partitions:
   [ 1 ] [ 2 ] [ 3 ]
     ▲     ▲     ▲      (idle)
     │     │     │       □
   ┌─┴─┐ ┌─┴─┐ ┌─┴─┐    │
   │ C │ │ C │ │ C │    │
   └───┘ └───┘ └───┘    └─┘
        Consumer Group
```

If you have **more consumers than partitions** in a group, the extras are **idle**. They get nothing, because every partition is already assigned. Hence the rule of thumb: pick partition count ≥ peak consumer count.

> **Intuition.** Consumer groups give you BOTH semantics for free:
> - **Queue-like (work distribution):** 1 group, N consumers → split work, each msg goes to one consumer.
> - **Pub-sub fan-out:** N groups, 1 consumer each → every group sees every message.

---

# §49. Replication (Kafka II, slide 2)

> "Each broker holds a number of partitions, and each of these partitions can be either a **leader** or a **replica** for a topic. Thus, each partition has **one leader** and **multiple in-sync replicas (ISR)**. **All writes and reads** to a topic **go through the leader**, and the leader **coordinates updating replicas** with new data."

Picture:
```
   Broker 1            Broker 2            Broker 3
 ┌──────────┐        ┌──────────┐        ┌──────────┐
 │ P0 LEADER│        │ P0 (rep) │        │ P0 (rep) │
 │ P1 (rep) │        │ P1 LEADER│        │ P1 (rep) │
 │ P2 (rep) │        │ P2 (rep) │        │ P2 LEADER│
 └──────────┘        └──────────┘        └──────────┘
```

Each partition's leader is on a *different* broker → load is spread across the cluster. Followers passively replicate.

### Producers (slide 3)

> "Producers **write to a single leader**; this provides a means of **load balancing** production so that each write can be serviced by a separate broker and machine."

Producer writes to leader → leader replicates to followers → replicas are kept in sync.

---

# §50. Fault tolerance (slide 4)

> "**If a leader fails, a replica takes over as the new leader.**"

Picture:
```
Broker 1            Broker 2  (NEW LEADER)   Broker 3 (DEAD)
 P0 LEADER          P0 (rep)                  ╳
 P1 (rep)           P1 LEADER                 ╳
 P2 (rep)           P2 LEADER ← was rep,      ╳
                    promoted because Broker 3
                    held the leader for P2
```

This election is automatic via ZooKeeper / KRaft. The producer briefly retries; clients then talk to the new leader.

---

# §51. Unclean Leader Election (slide 5)

What if **all** ISRs die? The slide presents the **availability vs consistency tradeoff**:

- **Option 1.** Wait for a replica in the **ISR** to come back to life and choose it as leader (hopefully it still has all its data). **Consistent**, but the topic is **unavailable** while you wait.
- **Option 2.** Choose the **first replica** (not necessarily in the ISR) that comes back — even if it missed some messages. **Available**, but **may have data loss**.

> "This is a simple **tradeoff between availability and consistency**."

This is literally the **CAP theorem** in action — you cannot have both during a partition.

> **Intuition.** "Availability" = "I want a leader RIGHT NOW even if it's stale." "Consistency" = "I'd rather have downtime than have a leader that's missing acknowledged messages." Banks pick consistency; chat apps pick availability.

---

# §52. Producer Guarantees — `acks` (slides 6–7)

The producer chooses how strict its write acknowledgment should be:

- **`acks=0` (NONE).** Producer **doesn't wait** for a response. It considers the write successful **the moment the record is sent out**. Fastest, riskiest — if the broker crashes, the message is gone and the producer doesn't know.
- **`acks=1` (LEADER).** Producer waits for the **leader** to receive the record, then the leader immediately responds. Decent durability, decent speed. If the leader crashes *before* replicating to followers, you lose data.
- **`acks=all` (or `acks=-1`).** Producer waits until **all in-sync replicas** receive the record. Slowest, safest — once acked, the message is on every ISR.

Picture (slide 6):
```
Acks 0:   Producer ─write─► Broker(leader)         (no ack)
Acks 1:   Producer ─write─► Broker(leader) ─ack─► Producer
Acks all: Producer ─write─► Broker(leader)
                                │ replicate
                                ▼
                            Followers
                                │ ack to leader
                                ▼
                            Leader ─ack─► Producer
```

> **Intuition.** `acks=0` is "fire-and-forget", `acks=1` is "fire-and-pray", `acks=all` is "fire-and-be-sure". Pick based on whether duplicate is OK and whether loss is OK.

---

# §53. The Publish Primitive (slide 8)

```
   ProducerRecord                Producer
   ┌─────────────────┐
   │ Topic           │ Send()  ┌──────────┐  ┌────────────┐
   │ [Partition]     │ ──────► │Serializer│ →│ Partitioner│
   │ [Timestamp]     │         └──────────┘  └─────┬──────┘
   │ [Key]           │                              ▼
   │ [Headers]       │           Topic A Part 0   Topic B Part 1
   │ Value           │           [Batch 0]        [Batch 0]
   └─────────────────┘           [Batch 1]        [Batch 1]
                                 [Batch 2]   ──►  Kafka Broker
                                  │   ▲
                          (Fail?) │   │ Yes, retry
                          ┌───────┴───┘
                  Yes (can't retry, throw exception)
                  No (success: return metadata)
```

The send pipeline:
1. Build a **ProducerRecord** with topic, optional partition, optional timestamp, optional key, optional headers, and value.
2. Call `send()`.
3. **Serializer** converts key + value to bytes.
4. **Partitioner** picks the partition.
5. Record gets added to a **batch** for that partition.
6. Batch eventually flushed to the broker.
7. If failure → retry; if too many retries → throw exception.
8. On success → return record metadata (offset, partition, timestamp).

This is *async* by default — `send()` returns immediately, the actual flush happens in a background thread.

---

# §54. Configuration parameters (slide 9)

Three you should know:

| Parameter | Default | What it does |
|---|---|---|
| **`batch.size`** | 16 KB | Producer **batches records** before sending. Batches are **per partition**. |
| **`linger.ms`** | 0 | Producer **waits this long** before sending if batch isn't full. Allows grouping records that arrive close together. |
| **`compression.type`** | none | Compress request data. Values: `none`, `gzip`, `snappy`, `lz4`. |

Slide 10 also names other params: `buffer.memory`, `max.block.ms`, `retries.timeout.ms`, `request.timeout.ms`, `delivery.timeout.ms`, `retries.backoff.ms`, `max.in.flight.requests.per.connection`, plus `key.serializer`, `value.serializer`. These tune the buffering, retry, and timeout behavior.

> **Intuition (latency vs throughput).** Batches make throughput high but increase latency for individual messages. `linger.ms` is the explicit knob: 0 = "send immediately" (low latency, low throughput); 100 = "wait up to 100 ms to fill a batch" (high throughput, higher latency).

---

# §55. Consumers: Pull vs Push (slides 11–12)

Why does Kafka use **pull** (consumer-controlled fetching) instead of **push** (broker forces records on consumer)?

### Push approach
- **Flow control needs to be explicit** to deal with diverse consumers — different consumers consume at different rates.
- A push system must choose: **send a request immediately** or **accumulate more data and send later** — without knowing if the downstream consumer can immediately process.
- It's possible to use a **backoff protocol** like additive-increase / multiplicative-decrease (the same algorithm TCP congestion control uses).

### Pull approach
- **Flow control is implicit.** Consumers go at their own pace; the server tracks nothing.
- **Complex tuning** needed to avoid **busy-waiting** and network inefficiency (a consumer hammering "anything new?" with no batching wastes the network).
- **In the end:** Kafka clients tend to be **"thick"** and have a lot of complexity. The broker is **deliberately simple**; the client does the work.

> **Intuition.** Pull means consumers can never be flooded — they ask for what they can handle. Trade-off: consumers must be smart enough to batch their fetches and not poll too aggressively.

---

# §56. The End-2-End Path (slide 13)

```
       App                                        Kafka                        App
        │                                       Brokers                         │
        ▼  send()                                                          poll() │
    ┌────────┐  ProduceRequest      ┌────────┐ Fetch Request   ┌────────┐
    │Producer│─────────────────────►│ Topic A│────────────────►│Consumer│
    │Topic A │                      │Part 0  │                 │ fetch  │
    │Part 0  │                      │ replicate               │  loop  │
    │batch1  │                      │  ▼                       │        │
    │batch2  │                      │Topic A,Part 0            └────────┘
    └────────┘                      │  ▼
                                    │Topic A,Part 0
                                    └────────┘

   produce → publish → commit → catch-up → fetch
   ◄─────────────── end-to-end latency ────────────────►
   KafkaProducer.send()                              KafkaConsumer.poll()
```

Five stages of latency:
1. **Produce.** Time to batch + send from producer.
2. **Publish.** Time for the leader to accept and write to its local log.
3. **Commit.** Time for replicas to acknowledge → message becomes "committed".
4. **Catch-up.** Time for the consumer to be told there's new data.
5. **Fetch.** Time for the consumer's poll to retrieve the message.

> **Intuition.** Tuning these five stages is what Kafka performance work is about. `batch.size`/`linger.ms` tune Produce. `acks` tunes Commit. Consumer poll settings tune Fetch.

---

# §57. Log Compaction (slide 14)

```
Before:   K1 K2 K1 K1 K3 K2 K4 K5 K5 K2 K6
           │  │  │  │  │  │  │  │  │  │  │
          V1 V2 V3 V4 V5 V6 V7 V8 V9 V10 V11

After:                K1 K3 K4 K5 K2 K6
                      V4 V5 V7 V9 V10 V11
```

Log compaction **keeps only the latest value for each key**. Old values for a given key are dropped (eventually).

When is this useful? When the topic represents **state** — e.g., "user 42's profile" or "the price of stock XYZ". You don't care that 5 minutes ago the user had a different photo; you care about the current photo. Compaction lets the topic be used as a *replayable state store* without keeping every historical update forever.

(Contrast with normal *time-based* retention — see §60.)

---

# §58. Consumers: Delivery Guarantees (slide 15)

Three families:

- **At most once** — `1, 3, 4, 5, 6, 8` — *some lost*. Consumer commits its offset *before* processing. If it crashes after committing but before processing, that message is gone.
- **At least once** — `1, 2, 2, 3, 4, 5, 6, 6, 7, 8` — *some duplicates*. Consumer commits its offset *after* processing. If it crashes after processing but before committing, it'll re-process the same message.
- **Exactly once** — `1, 2, 3, 4, 5, 6, 7, 8` — perfect. Achieved with **idempotent producers + transactions** (since Kafka 0.11).

> **Intuition.** "At-least-once + idempotent processing = exactly-once in practice." That's the most common pattern: don't bother with Kafka's transactional API; just make your downstream processing idempotent so duplicates don't matter.

---

# §59. Updating the Offset (slide 16)

Two ways for a consumer to commit its offset:

- **Auto commit** — `enable.auto.commit=true`. **Kafka shifts the offset as soon as it sends batched messages to the consumer.** It does **not** care whether the consumer actually processed them. *May lead to missing messages* (this is at-most-once behaviour).
- **Manual commit** — the consumer **explicitly tells Kafka to advance the offset** *only after it's sure it has processed all incoming messages*. This may produce **duplicate** messages (you crashed after processing but before committing). **If processing is idempotent, this is fine.**

> **Idempotent** = "running it twice has the same effect as running it once". Inserts with a unique key constraint are idempotent. Setting `user.email = 'x@y.com'` is idempotent. Appending to a counter is *not* idempotent.

---

# §60. Data Retention Policy (slide 17)

> "**How long do I want to store my data?**"

- **How long** — default is **1 week**.
- **Set globally** vs **per topic**.
- **Business decision** (cost factor — Kafka stores everything on disk).

So Kafka is *both* a streaming bus AND a storage system. You decide how long the data hangs around. Many companies keep some topics forever (event sourcing); others purge after hours.

---

# §61. Log Implementation on the File System (slides 18–20)

Kafka literally stores partitions as files on the broker's disk:

```
Broker File System
  logs/
    TOPICA-0/
      00000000000000000000.log         ← actual messages
      00000000000000000000.index       ← offset → byte position
      00000000000000000000.timeindex   ← timestamp → offset
    TOPICA-1/
      00000000000000000000.log
      00000000000000000000.index
      00000000000000000000.timeindex
    TOPICB-0/
      …
```

### Three index files (slide 19)

For each `topic-partition` folder:

- **`.log`** — the actual messages, format: **Offset | Position | Timestamp | Message**.
- **`.index`** — offset → byte position in the log file (so seeking by offset is O(1) lookup, not a scan).
- **`.timeindex`** — timestamp → offset (so "give me messages from the last 24 hours" works).

### Segments (slide 20)

A partition's log isn't one giant file — it's **segments**:

```
TOPICA-0/
  segment 1:
    0000000000000.log            (messages with offsets 0…982)
    0000000000000.index
    0000000000000.timeindex
  segment 2:
    0000000000983.log            (messages from offset 983 onwards)
    0000000000983.index
    0000000000983.timeindex
```

The number in the filename is the **offset of the first message** in that segment. The first segment always starts at `0`.

> **Why segments?** Easy retention. To delete data older than X, just **delete whole segment files**. No need to rewrite partial logs. Disk-efficient.

---

# PART D — REVISION

# §62. Cheat Sheet

### 62.1 Pig in 10 lines

- Pig = **Pig Latin** (the language) + **Pig Engine** (the runtime).
- Pig Latin is a **procedural data-flow language**; compiles to MapReduce/Tez/Spark.
- 4 data types: **Atom, Tuple, Bag, Map**.
- 5 must-know operators: **LOAD, FILTER, FOREACH GENERATE, GROUP BY, STORE**.
- Two execution modes: **local** and **MapReduce**.
- Word count is **5 lines** vs Java MR's **50 lines** (and the slide claims **16× development-time win**).
- Sweet spot: **ETL** and **multi-step pipelines** on **semi-structured data**.
- Schema is **optional** (schema on read).
- **UDFs** allow Java/Python/JS extensions.
- Built by **Yahoo!**.

### 62.2 Hive in 10 lines

- Hive = **SQL-on-Hadoop**, built by **Facebook (2008)**.
- HiveQL ≈ standard SQL with extensions.
- Compiles to **MapReduce / Tez / Spark**.
- The **Metastore** (MySQL/Postgres) holds table schemas, partitions, file locations.
- **Schema on read** — files in HDFS, schema applied at query time.
- **Managed** vs **External** tables → DROP behavior differs.
- **Partitioning** = HDFS subdirs by column value → fast filtered queries (partition pruning).
- **Bucketing** = hash-based file split per partition → sampling + bucketed joins.
- File formats: **TextFile, Parquet, ORC, Avro**.
- For **OLAP / analytics / BI**, **NOT OLTP**.

### 62.3 Pig vs Hive

| | Pig | Hive |
|---|---|---|
| Style | **Procedural** | **Declarative** |
| Language | Pig Latin | HiveQL |
| Schema | Optional | Required (Metastore) |
| Audience | Engineers | Analysts |
| Built by | **Yahoo** | **Facebook** |
| Best for | ETL pipelines, multi-step | Ad-hoc analytical SQL |

### 62.4 Kafka in 10 lines

- Kafka = **distributed pub/sub messaging platform** with **durable log storage**.
- Built at **LinkedIn (2011)**.
- Core entities: **Broker, Topic, Partition, Offset, Producer, Consumer, Consumer Group, Replica**.
- **Topic** = stream of messages, split into **partitions** for parallelism.
- **Order is guaranteed inside a partition**, not across partitions.
- **Consumer Group** = consumers cooperating; each partition → exactly one consumer in the group.
- **Replication factor = 3** typical; one replica is **leader**, rest are **followers**.
- **ZooKeeper / KRaft** handles cluster coordination + leader election.
- **Replayability** = Kafka's superpower — rewind to any offset.
- Default delivery: **at-least-once**; **exactly-once** via idempotent producers + transactions.

---

# §63. One-line summaries

- **Pig vs SQL.** Pig is procedural ("how"), SQL is declarative ("what"). Pig handles multi-step + nested + semi-structured better.
- **Pig vs MR.** Pig is high-level (5 lines), MR is low-level (~50 lines), but every Pig operator becomes an MR job.
- **Pig vs Hive.** Pig is procedural / data-flow / engineers / Yahoo; Hive is declarative / SQL / analysts / Facebook.
- **Hive vs RDBMS.** Hive is OLAP / petabytes / batch / schema-on-read. RDBMS is OLTP / GBs / millis / schema-on-write.
- **Schema-on-read vs on-write.** On-read = files exist first, schema applied at query time (Hive/Pig). On-write = schema enforced at load time (RDBMS).
- **Managed vs External.** DROP on managed deletes data; on external only deletes metadata.
- **Why partitioning.** Filtered queries skip whole subdirectories — orders of magnitude faster.
- **Why bucketing.** Hash-split partitions to enable sampling and bucketed map-side joins.
- **Pub/Sub vs Request-Response.** Pub/Sub decouples producer + consumer (async, fan-out); request-response is synchronous and 1:1 (synchronous, tight).
- **Why Kafka beats RabbitMQ.** Higher throughput (millions msg/sec), disk-persistent, replayable, native multi-consumer.
- **Topic vs Partition vs Offset.** Topic is the named stream; partition is one ordered append-only log inside it; offset is the position of a message in a partition.
- **Consumer Group magic.** Same group = work split (queue semantics). Different groups = fan-out (pub/sub semantics). Both at once for free.
- **Replication.** One leader per partition, multiple ISR followers; leader handles I/O, ZK/KRaft elects new leader on failure.
- **Acks tradeoff.** acks=0 fast/risky; acks=1 balanced; acks=all slow/safe.
- **At-least-once + idempotent processing ≈ exactly-once in practice.**
- **Log compaction vs retention.** Compaction keeps latest value per key (state). Retention keeps everything for a fixed time (events).

---

# §64. High-probability exam Q&A (40+)

| Q | A |
|---|---|
| What is Apache Pig? | A high-level platform for analyzing large datasets; you write Pig Latin scripts that compile to MapReduce/Spark. Built by Yahoo. |
| What language does Pig use? | Pig Latin — a procedural data-flow language. |
| List the 4 Pig data types. | **Atom** (single value), **Tuple** (ordered fields), **Bag** (collection of tuples, duplicates allowed), **Map** (key→value pairs, key is atom). |
| Pig vs MR (one sentence)? | Pig is a high-level data-flow language; MapReduce is a low-level paradigm. Pig compiles to MR. |
| Pig vs SQL? | Pig is **procedural** with **optional, lazy schema** and **nested-relational data**. SQL is **declarative** with **mandatory schema** and **flat tables**. |
| Pig vs Hive? | Both compile to MR. Pig (procedural, Yahoo) is for engineers; Hive (declarative, Facebook) is for analysts. |
| Pig features? | Rich operators, ease of programming (SQL-like), automatic optimization, extensibility, UDFs, handles all data types. |
| Two execution modes of Pig? | Local mode (local FS, testing) and MapReduce mode (Hadoop cluster, production). |
| Two run modes of Pig? | Interactive (Grunt shell) and Batch (script file). |
| What are the 4 components of Pig's architecture? | **Parser** (DAG of logical operators), **Optimizer** (filter/projection pushdown), **Compiler** (logical → MR), **Execution Engine** (submits to Hadoop). |
| What are the three plans Pig generates? | **Logical Plan**, **Physical Plan**, **MapReduce Plan**. |
| When does the Physical Plan get built? | Only when output is explicitly requested by `STORE` or `DUMP` (Pig is lazy). |
| Why use COGROUP instead of JOIN? | COGROUP keeps both sides in **nested bags** so you can process them per group before flattening; JOIN does the cross-product directly. |
| What is a Replicated Join in Pig? | A **map-only** join where the small dataset is broadcast to every mapper — fast when one side fits in memory. |
| What is SPLIT in Pig? | Partitions a bag into multiple bags by predicates — inverse of UNION. |
| What does PARALLEL N do in Pig? | Hints the engine to use N reduce tasks. |
| Why are algebraic functions efficient in Pig? | They can be structured as a tree (e.g., COUNT in combiner, SUM in reducer) so partial aggregation happens before the shuffle. |
| Name a non-algebraic function and explain why it's slow. | **MEDIAN** — needs the entire bag to materialize; may spill to disk. |
| Filter pushdown — what is it? | Optimization that moves FILTER above GROUP/JOIN so less data flows downstream. |
| | |
| What is Apache Hive? | SQL-based data warehouse infrastructure on top of Hadoop, built by Facebook. Compiles HiveQL into MR/Tez/Spark jobs. |
| What is the Metastore? | A relational DB (MySQL/Postgres) that stores Hive's table schemas, partitions, columns, types, and HDFS locations. |
| What is HiveQL? | Hive's SQL-like query language (also called HQL). |
| Hive's primitive types? | Numeric, String, Date/Time, Misc (Boolean, binary). |
| Hive's complex types? | Arrays, Maps, Structs, Unions (uniontype). |
| Hive's two modes? | Local mode (single node, small data) and MapReduce mode (cluster, large data). |
| What does Hive's "schema on read" mean? | Files exist in HDFS as plain bytes; schema is applied **when you query**, not when you load. |
| 3-level data model in Hive? | **Tables → Partitions → Buckets**. Tables = HDFS dirs. Partitions = sub-dirs. Buckets = files (hash-split). |
| Managed vs External table? | DROP on **managed** deletes data files; on **external** only deletes metadata. |
| Why partition a Hive table? | Queries that filter on the partition column **skip whole sub-directories** (partition pruning) → orders of magnitude faster. |
| Why bucket a Hive table? | Enables **sampling** (read 1/N of data) and **bucketed map-side joins** when both tables share buckets. |
| Hive is NOT (3 things)? | Not a relational DB, not designed for OLTP, not for real-time queries / row-level updates. |
| Hive features (4)? | Stores schema in DB (Metastore) and data in HDFS, OLAP design, HiveQL, familiar/fast/scalable/extensible. |
| What does Hive's `LOAD DATA` do internally? | Copies the file to the HDFS directory of the corresponding table/partition (no parsing). |
| What's `INSERT OVERWRITE DIRECTORY`? | Writes query results to an HDFS directory (or `LOCAL DIRECTORY` for local). |
| What's a multi-insertion in Hive? | One `FROM` clause, multiple `INSERT OVERWRITE` statements — scan the table once, write to many destinations. |
| | |
| What is Apache Kafka? | Distributed pub/sub messaging platform with durable log storage and real-time delivery. Built by LinkedIn. |
| Why was Kafka created? | To replace tight point-to-point integrations between producers and consumers (N×M connections become N+M). |
| What is a Topic? | A category/feed name to which records are published; divided into partitions. |
| What is a Partition? | An ordered, immutable, append-only sequence of messages. Order guarantees only hold *inside* a partition. |
| What is an Offset? | A monotonically increasing sequence number for each message in a partition — the message's identity. |
| What's a Consumer Group? | A set of consumers sharing a `group-id`. Each partition is consumed by **exactly one** consumer in the group. Different groups read independently. |
| If a topic has 4 partitions and a consumer group has 6 consumers? | 4 consumers each get 1 partition; 2 are **idle**. Number of partitions caps parallelism per group. |
| What does Kafka use for cluster coordination? | **ZooKeeper** (older) or **KRaft** (newer, built-in) — leader election, metadata. |
| Replication factor 3 — what does it mean? | Each partition has 3 copies on different brokers — 1 leader, 2 followers (the in-sync replicas, ISR). |
| Where do producers write? | To the **leader** of the partition. The leader replicates to followers. |
| What if the leader fails? | A replica from the **ISR** is elected leader (automatic via ZK/KRaft). |
| What is Unclean Leader Election? | If all ISRs die, choose the first replica (out-of-sync) to come back as leader. Trade-off: availability over consistency. |
| Producer `acks=0` vs `acks=1` vs `acks=all`? | `acks=0` no wait (fastest, can lose); `acks=1` wait for leader (balanced); `acks=all` wait for all ISR (safest). |
| Three delivery guarantees? | At-most-once (may lose), at-least-once (may duplicate), exactly-once (idempotent producers + transactions). |
| Auto commit vs manual commit? | Auto: Kafka advances offset on send (may lose). Manual: app commits after processing (may duplicate, fine if idempotent). |
| What is log compaction? | Per-key retention — only the **latest value for each key** is kept. Useful when topic represents state. |
| What's the default Kafka data retention? | **1 week**, configurable globally or per topic. |
| Why is Kafka **pull**-based? | Consumers go at their own pace → no flooding. The downside is that clients must batch-poll efficiently. |
| What's `linger.ms`? | How long the producer **waits** before sending an incomplete batch. Higher = better throughput, worse latency. |
| What's stored in a Kafka log directory? | Three files per segment: `.log` (messages), `.index` (offset→byte position), `.timeindex` (timestamp→offset). |
| Why segment files? | Easy retention — delete whole segment files instead of rewriting logs. |

---

# §65. The single mental picture for Unit 5

```
                ┌──────────────────────────────────┐
   live events ─►│    K  A  F  K  A                 │
                 │   topics + partitions             │ ──► Spark Streaming / Flink
                 │   producers / consumer groups     │
                 │   leader + ISR replication        │
                 └─────────────┬────────────────────┘
                               │ (also persists to disk)
                               ▼
                 ┌──────────────────────────────────┐
                 │           HDFS / S3              │  ← Unit 2 + 4
                 └─────────────┬────────────────────┘
                               │
                ┌──────────────┴──────────────────────┐
                ▼                                     ▼
      ┌──────────────────┐                 ┌────────────────────┐
      │   PIG (procedural)│                │   HIVE (SQL-on-Hdp)│
      │   ETL pipelines   │                │   warehouse / BI   │
      │   Pig Latin →     │                │   HiveQL →         │
      │   MR / Tez / Spark│                │   MR / Tez / Spark │
      └──────────┬────────┘                └─────────┬──────────┘
                 ▼                                    ▼
         output to HDFS                        Reports / Dashboards
```

If you can draw this picture and say:
- *"Kafka is the decoupling pub/sub layer that connects every producer to every consumer."*
- *"Pig is procedural Hadoop scripting; Hive is SQL-on-Hadoop. Both compile to MR."*
- *"Schema-on-read means the file is the source of truth; the Metastore (Hive) is just a lens."*
- *"Topics are partitioned logs; consumer groups give you queue OR fan-out semantics for free."*

…then you have *all* of Unit 5.

---

*Made for: rajnikant@9series.com — BDA exam prep, PDEU.*
*Built by reading every slide of the three Unit-5 PDFs and explaining each concept with intuition + the exam-quotable line. If a phrase like "in-sync replicas" or "schema-on-read" comes up in the exam, this file taught you what it means and why it matters — not just how to spell it.*
