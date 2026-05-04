# Unit 5 — Pig, Hive & Kafka (Hadoop Ecosystem Tools)

> **What this unit is.** Unit 3 showed that writing raw MapReduce in Java is *painful* — even simple "count words by category" takes 50 lines of boilerplate. So the Hadoop community built **higher-level languages on top of MapReduce/Spark**:
> - **Pig** — a *data-flow scripting* language. Write `LOAD → FILTER → GROUP → STORE` in 5 lines.
> - **Hive** — *SQL on Hadoop*. Run `SELECT … FROM … GROUP BY` over petabytes.
>
> And Unit 4 talked about *processing*; you also need *real-time movement* of data between systems. That's:
> - **Kafka** — a *distributed publish/subscribe messaging platform*. The "circulatory system" of modern data architecture.
>
> Together these three sit at the **Data Access** + **Data Ingestion** layers of the Hadoop ecosystem.

---

## 0. The big picture in one paragraph

Imagine a 100 TB log archive on HDFS. You can:
- **Write Java MapReduce** — fastest at runtime, slowest to develop (Unit 3).
- **Use Pig** — write `LOAD → FILTER → GROUP → STORE` and Pig compiles it down to MapReduce/Spark for you.
- **Use Hive** — write `SELECT * FROM logs WHERE level='ERROR'` and Hive compiles SQL to MapReduce/Spark.
- **Stream new logs in real time with Kafka** — producers (apps) drop logs into a Kafka topic; consumers (Spark Streaming, search index, alerting) all read from the topic independently.

That's Unit 5. Three tools, two missions: *make Hadoop easier to query* (Pig + Hive) and *move data in real time* (Kafka).

---

## 1. The Hadoop ecosystem layer (where these tools fit)

Recall the four-layer ecosystem from Unit 1:

```
Data Management:   Oozie  Chukwa  Flume  Zookeeper
Data Access:       Hive   Pig    Mahout  Avro   Sqoop          ← Pig + Hive live here
Data Processing:   MapReduce       YARN
Data Storage:      HDFS            HBase
```

**Query Languages for Hadoop** (a slide title from your deck) — four ways to talk to Hadoop:

| Language | What | Who uses it |
|---|---|---|
| **Java** | Hadoop's *native* language. Raw MapReduce. | Developers writing custom MR jobs. |
| **Pig** | Query + workflow scripting language (Pig Latin). | Data engineers building ETL pipelines. |
| **Hive** | SQL-based language (HiveQL). | Analysts who already know SQL. |
| **HBase** | NoSQL column-oriented DB on HDFS. | Apps needing random row reads/writes. |

Pig + Hive both **compile to MapReduce (or Tez/Spark)** — you write high-level code, the engine generates the same map/reduce tasks Unit 3 covered. You're trading a small runtime overhead for a 5–10× productivity gain in development.

---

# PART A — APACHE PIG

## 2. What is Pig?

> **Apache Pig** is a high-level platform for analyzing large datasets. You write programs in **Pig Latin** — a *data-flow scripting language* — and Pig compiles them into a series of MapReduce (or Spark/Tez) jobs.

### 2.1 Two-component design

| Component | Role |
|---|---|
| **Pig Latin** | The language you write. Think "scripting SQL" — chains of operators on relations. |
| **Pig Engine** | The runtime. Parses your script → optimizes → compiles to MapReduce → submits to Hadoop. |

### 2.2 Why Pig exists — the motivation

A typical data engineer's tasks (filter logs, join two tables, group by user, count) are:

- **Verbose in Java MR** — ~200 lines per simple ETL.
- **Awkward in pure SQL** — multi-step pipelines need temporary tables.

Pig hits the sweet spot — **procedural, step-by-step, but compact.** A 200-line Java MR job becomes a 10-line Pig script.

### 2.3 Pig vs SQL — the conceptual difference

| | **Pig** | **SQL** |
|---|---|---|
| Style | Procedural ("do this, then this") | Declarative ("I want this result") |
| Schema | Optional (schema-on-read) | Required (schema-on-write) |
| Workflow | Multi-step pipelines are natural | Multi-step needs temp tables / CTEs |
| Data types | Nested, complex types built-in | Mostly flat tables |
| Best for | ETL, data prep, semi-structured data | Ad-hoc queries on structured data |

> **Intuition.** SQL says "what." Pig says "how." When you're cleaning messy data through 8 transformations, *how* is easier to write step-by-step.

---

## 3. Pig Architecture

```
   ┌──────────────────┐
   │   Pig Latin      │  ← your script
   │   script (.pig)  │
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │     Parser       │  parses + type-checks → produces a Logical Plan (DAG)
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │    Optimizer     │  pushes filters down, removes unused fields, etc.
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │    Compiler      │  converts logical plan → MapReduce jobs
   └────────┬─────────┘
            ▼
   ┌──────────────────┐
   │ Execution Engine │  submits MR jobs to Hadoop
   └────────┬─────────┘
            ▼
        Hadoop / HDFS
```

### 3.1 Two execution modes

| Mode | Where | When |
|---|---|---|
| **Local mode** | One machine, no Hadoop cluster | Testing scripts on small data |
| **MapReduce mode** *(default)* | Real cluster, real HDFS | Production |

### 3.2 Three ways to run Pig

1. **Grunt shell** — interactive REPL (`grunt>`).
2. **Script file** — `pig myscript.pig`.
3. **Embedded** — Pig commands inside Java/Python.

---

## 4. Pig Data Model

Pig has 4 data structures (you must know all 4):

### 4.1 Atom — a single value

```
'Alice'   25   3.14
```
Any primitive: int, long, float, double, chararray (string), bytearray.

### 4.2 Tuple — an ordered list of fields (like a row)

```
('Alice', 25, 'Mumbai')
```
Fields can be of different types. Like a row in a SQL table.

### 4.3 Bag — an unordered collection of tuples

```
{ ('Alice', 25), ('Bob', 30), ('Carol', 28) }
```
Like a SQL table itself. Bags are the main "thing" Pig operates on.

### 4.4 Map — key-value pairs

```
[ name#'Alice', age#25 ]
```
Used for semi-structured fields like JSON-ish records.

> **Intuition.** Atom is one cell, Tuple is one row, Bag is the whole table, Map is a JSON object.

### 4.5 Relation — a bag with a name

```pig
users = LOAD 'users.txt' USING PigStorage(',') AS (name:chararray, age:int);
```
`users` is a relation — a named bag. Almost everything in Pig operates on relations.

---

## 5. Pig Latin — the language

### 5.1 Loading data

```pig
-- comments start with --
data = LOAD 'input.txt' USING PigStorage(',')
       AS (name:chararray, age:int, city:chararray);
```

- `LOAD` reads a file from HDFS.
- `USING PigStorage(',')` says it's CSV-like with `,` as separator.
- `AS (...)` declares the schema.

### 5.2 The standard operators (must know all)

| Operator | What it does | Like SQL |
|---|---|---|
| `LOAD` | Read data from HDFS | `FROM` + table |
| `STORE` | Write data to HDFS | `INSERT INTO` |
| `DUMP` | Print to console | (interactive) |
| `FILTER` | Keep rows matching a condition | `WHERE` |
| `FOREACH … GENERATE` | Project / transform columns | `SELECT` |
| `GROUP BY` | Group rows by a field | `GROUP BY` |
| `COGROUP` | Group two relations on a key | (no direct SQL) |
| `JOIN` | Join two relations | `JOIN` |
| `ORDER BY` | Sort rows | `ORDER BY` |
| `DISTINCT` | Remove duplicates | `DISTINCT` |
| `LIMIT` | Take top N | `LIMIT` |
| `UNION` | Concatenate two relations | `UNION` |
| `SPLIT` | Partition into multiple relations | (no direct SQL) |
| `DESCRIBE` | Show the schema of a relation | (DDL helper) |
| `EXPLAIN` | Show the execution plan | `EXPLAIN` |
| `ILLUSTRATE` | Sample-data trace through script | (debug) |

### 5.3 Aggregate functions (built-in)

`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `TOKENIZE`, `FLATTEN`.

### 5.4 The canonical example — word count in Pig (~5 lines vs Java's 50)

```pig
lines  = LOAD 'input.txt' AS (line:chararray);
words  = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) AS word;
grouped = GROUP words BY word;
counts = FOREACH grouped GENERATE group, COUNT(words);
STORE counts INTO 'output';
```

That's it. Five lines. Pig compiles this to one MapReduce job — same job that took 50 lines of Java.

### 5.5 A more realistic example — top-5 cities by user count

```pig
users  = LOAD 'users.csv' USING PigStorage(',')
         AS (id:int, name:chararray, city:chararray, age:int);

adults = FILTER users BY age >= 18;
by_city = GROUP adults BY city;
counts  = FOREACH by_city GENERATE group AS city, COUNT(adults) AS cnt;
sorted  = ORDER counts BY cnt DESC;
top5    = LIMIT sorted 5;
STORE top5 INTO 'top5_cities';
```

Read top-down: load → filter → group → count → sort → limit → store. Pure data flow.

---

## 6. Pig Features & Use cases

### 6.1 Features (the slide highlights)

- **Rich set of operators** (40+).
- **Ease of programming** — SQL-like, but procedural.
- **Optimization opportunities** — Pig optimizes the script automatically (filter pushdown, projection pushdown, multi-query execution).
- **Extensibility** — write your own UDFs (User Defined Functions) in Java/Python/JavaScript.
- **UDFs** — for domain-specific transformations (parse a custom log format, decode a string).
- **Handles all kinds of data** — structured, semi-structured (JSON), unstructured (text logs).

### 6.2 When to use Pig

- **ETL pipelines** — extract from one source, transform, load to another.
- **Log analysis** — semi-structured data, multi-step.
- **Iterative data processing** — one transformation feeds the next.
- **Quick research / data exploration**.

### 6.3 When NOT to use Pig

- **Real-time queries** — Pig spawns MR jobs, has multi-second latency.
- **Random reads** — HDFS+Pig is for full scans, not point lookups.
- **Pure structured-data SQL workloads** — Hive is better.

---

# PART B — APACHE HIVE

## 7. What is Hive?

> **Apache Hive** is a **data warehousing infrastructure** built on top of Hadoop. You query massive HDFS datasets with **HiveQL** — almost identical to SQL — and Hive compiles your query into MapReduce / Tez / Spark jobs.

### 7.1 Why Hive exists

Pig works for *engineers who can learn a new language*. But the world is full of analysts and BI users who only know SQL. Hive lets *anyone with SQL skills* query Hadoop.

History: **Facebook** built Hive (2008) to let their analysts query the petabytes of data sitting in HDFS without writing Java MR.

### 7.2 The big idea — schema on read

Traditional databases: **schema on write** — you must define a table *before* loading data.
Hive: **schema on read** — data sits as files in HDFS; you define the schema when you query. Same file can be read with different schemas by different queries.

This is huge for big data because:
- Data arrives in many forms (CSV, JSON, Parquet, Avro).
- You don't want to rewrite the data; you want to *interpret* it differently.

---

## 8. Hive Architecture

```
                      ┌──────────────┐
                      │  Hive Client │  (CLI, JDBC, ODBC, Web UI, Beeline)
                      └──────┬───────┘
                             │
                      ┌──────▼───────┐
                      │  Hive Driver │
                      └──────┬───────┘
                             ▼
   ┌──────────────────┬───────────────┬─────────────────┐
   │     Compiler     │   Optimizer   │    Executor     │
   └────────┬─────────┴───────┬───────┴────────┬────────┘
            │                 │                │
            ▼                 ▼                ▼
   ┌──────────────────┐    ┌─────────────────────────┐
   │   Metastore      │    │   Hadoop (MR/Tez/Spark) │
   │ (table schemas)  │    │   reading HDFS files    │
   └──────────────────┘    └─────────────────────────┘
```

### 8.1 The components

| Component | Role |
|---|---|
| **Hive Client** | Where you type your query (CLI, Beeline shell, JDBC/ODBC for BI tools, Web UI). |
| **Driver** | Receives the HiveQL query, manages its lifecycle (compile → optimize → execute → return). |
| **Compiler** | Parses HiveQL → produces an execution plan (DAG of MR/Tez stages). |
| **Optimizer** | Predicate pushdown, partition pruning, join reordering. |
| **Executor** | Submits jobs to MapReduce / Tez / Spark and collects results. |
| **Metastore** | The brain: stores **all table schemas, partitions, column types, file locations**. Usually a MySQL/PostgreSQL DB. |

### 8.2 The Metastore — *the* component to remember

Without the Metastore, Hive would just be a folder of files. The Metastore knows:
- What tables exist.
- What columns each table has.
- Where on HDFS each table's files live.
- How tables are partitioned.

It's a regular RDBMS (MySQL/PostgreSQL). When you `CREATE TABLE`, you're updating the metastore — *not* moving the data.

---

## 9. HiveQL — the language

HiveQL is **mostly identical to SQL**, with extensions for big-data specifics.

### 9.1 Creating a table

```sql
CREATE TABLE users (
  id INT,
  name STRING,
  age INT,
  city STRING
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
STORED AS TEXTFILE;
```

This **doesn't move any data** — it tells the Metastore "when I query `users`, look at files in `/user/hive/warehouse/users/`, parse them as CSV with this schema."

### 9.2 Loading data

```sql
LOAD DATA INPATH '/input/users.csv' INTO TABLE users;
```

This actually **moves the file** into Hive's managed warehouse directory.

### 9.3 Querying

```sql
SELECT city, COUNT(*) AS user_count
FROM   users
WHERE  age >= 18
GROUP  BY city
ORDER  BY user_count DESC
LIMIT  5;
```

Hive compiles this into a MapReduce (or Tez/Spark) job, runs it, returns the result. Looks like normal SQL — but it's reading TBs of HDFS data in parallel.

### 9.4 Built-in extensions over standard SQL

- **PARTITIONED BY** — partition data by a column for fast filtering.
- **CLUSTERED BY (...) INTO N BUCKETS** — bucketing for efficient joins/sampling.
- **STORED AS PARQUET / ORC / AVRO** — pick your file format.
- **EXTERNAL TABLE** — Hive doesn't manage the data lifecycle (no auto-delete on drop).

---

## 10. Hive Tables — Managed vs External (very examable)

| | **Managed (Internal)** | **External** |
|---|---|---|
| Data location | Hive's warehouse (`/user/hive/warehouse/`) | Anywhere — you specify the path |
| `LOAD DATA` behavior | Moves files into warehouse | Just registers the location |
| `DROP TABLE` behavior | **Deletes the data files** | **Keeps the data files** (drops only metadata) |
| Use when | Hive owns this data exclusively | Multiple tools share the same data |

```sql
CREATE EXTERNAL TABLE logs (
  …
) LOCATION 's3://my-bucket/logs/';
```

> **Rule of thumb.** If Spark / Pig / other tools also read those files, use **external**. If only Hive uses the data, **managed** is fine.

---

## 11. Partitioning — *the* big-data optimization

A "partition" in Hive is a **subdirectory on disk** keyed by a column value. Filtering on the partition column then **skips entire directories**.

```sql
CREATE TABLE logs (
  msg STRING,
  level STRING
)
PARTITIONED BY (dt STRING);

-- Loaded data layout:
-- /warehouse/logs/dt=2026-04-30/file1
-- /warehouse/logs/dt=2026-05-01/file1
-- /warehouse/logs/dt=2026-05-02/file1

SELECT * FROM logs WHERE dt='2026-05-01';
-- Only reads the dt=2026-05-01 directory. 1000× faster.
```

This is **partition pruning** — and it's why your queries on logs filtered by date run in seconds even on PB-scale tables.

---

## 12. Bucketing — for sampling and joins

Bucketing splits each partition into a fixed number of files based on a hash of a column.

```sql
CREATE TABLE users (
  id INT, name STRING, age INT
) CLUSTERED BY (id) INTO 8 BUCKETS;
```

Two benefits:
- **Sampling** — read just one bucket to get 1/8 of the data.
- **Map-side joins** — if both tables are bucketed by the same key, joins become much cheaper.

---

## 13. Hive vs Pig — comparison table (frequently asked)

| Feature | **Pig** | **Hive** |
|---|---|---|
| Language | Pig Latin (procedural / data-flow) | HiveQL (declarative / SQL-like) |
| Style | "Do this, then this" | "Give me this result" |
| Schema | Schema on read, optional | Schema required (in metastore) |
| Best for | ETL, semi-structured, multi-step pipelines | Analytical queries, BI, ad-hoc SQL |
| Audience | Programmers / data engineers | Analysts / SQL users |
| Multi-step | Native | Needs subqueries / temp tables |
| Joins | Yes | Yes (better optimized) |
| Built by | Yahoo | Facebook |
| Compiles to | MR / Tez / Spark | MR / Tez / Spark |
| File formats | Anything | TextFile, Parquet, ORC, Avro, Sequence |

> **One-liner.** Pig = scripting Hadoop. Hive = SQL on Hadoop.

---

## 14. Hive vs RDBMS

| | **Hive** | **Traditional RDBMS** |
|---|---|---|
| Data size | Petabytes | Gigabytes |
| Schema | On read | On write |
| Updates | Append-only (older versions); ACID added later | Full ACID, row-level updates |
| Latency | Minutes (batch) | Milliseconds |
| Storage | HDFS | Local disk |
| Use | Data warehouse / analytics | OLTP / live applications |

Hive is **not** a replacement for MySQL — it's a *data warehouse* for huge, mostly-immutable datasets.

---

# PART C — APACHE KAFKA

## 15. The pre-Kafka problem

Imagine a company with 10 producer systems (web app, mobile app, POS terminals, IoT devices) and 10 consumer systems (data warehouse, search index, fraud detection, ML pipeline, dashboards). Without Kafka:

```
   App1 ─┬─▶ Warehouse
         ├─▶ Search
         ├─▶ Fraud
         └─▶ Dashboard

   App2 ─┬─▶ Warehouse
         ├─▶ Search
         ...
```

**N producers × M consumers = N×M connections.** Every consumer must understand every producer's format. Add a new consumer → wire it to all 10 producers. **Spaghetti.**

### 15.1 The Request-Response model and its limits

The classic web pattern is **client → request → server → response**:

```
Client ──request──▶  Server
        ◀─response──
```

This is **synchronous**: the client blocks until the server responds. It's perfect for "fetch the homepage" but terrible for:
- Many consumers needing the same event.
- Async work that should not block the producer.
- High-throughput streaming data.

### 15.2 Kafka's solution — pub/sub through a central log

Producers write to a *topic* in Kafka. Consumers read independently from the topic. Producer doesn't know who's listening.

```
   App1 ─▶┐
   App2 ─▶├─▶ [ Kafka Topic ] ─┬─▶ Warehouse
   App3 ─▶┘                    ├─▶ Search
                               ├─▶ Fraud
                               └─▶ Dashboard
```

**N + M connections instead of N×M.** Every system talks only to Kafka.

---

## 16. What is Kafka?

> **Apache Kafka** is a **distributed, fault-tolerant, publish/subscribe messaging platform** designed for **high-throughput, low-latency, real-time data feeds**. Think of it as a *durable, replayable, distributed event log*.

Built at **LinkedIn (2011)**, open-sourced as Apache project. Today: powers Netflix, Uber, Airbnb, Twitter, every modern data company.

### 16.1 Three things Kafka is

1. **A messaging system** — like RabbitMQ / ActiveMQ but with much higher throughput.
2. **A storage system** — keeps messages on disk, replicated, for days/weeks/forever.
3. **A streaming platform** — Kafka Streams / ksqlDB process events as they flow.

### 16.2 Why Kafka beats traditional message queues

| | RabbitMQ / ActiveMQ | **Kafka** |
|---|---|---|
| Throughput | ~10K msgs/sec | **Millions of msgs/sec** |
| Persistence | Optional, often discarded after read | **Disk-based, retained for configured time** |
| Multiple consumers | Hard (queues) | **Native (consumer groups)** |
| Replay | No | **Yes (read from any offset)** |
| Scaling | Vertical | **Horizontal (more brokers + partitions)** |

---

## 17. Kafka Architecture — the components

```
                         ┌─────────────────────┐
                         │     ZooKeeper /     │  ← cluster metadata, leader election
                         │      KRaft          │     (KRaft replaces ZK in newer Kafka)
                         └──────────┬──────────┘
                                    │
   ┌──────────┐         ┌───────────▼────────────┐         ┌──────────┐
   │ Producer │ ──────▶ │     Kafka Cluster       │ ──────▶ │ Consumer │
   │ (App1)   │         │                         │         │ (App A)  │
   └──────────┘         │  ┌────────┐  ┌────────┐ │         └──────────┘
                        │  │Broker 1│  │Broker 2│ │         ┌──────────┐
   ┌──────────┐         │  └────────┘  └────────┘ │ ──────▶ │ Consumer │
   │ Producer │ ──────▶ │  ┌────────┐  ┌────────┐ │         │ (App B)  │
   │ (App2)   │         │  │Broker 3│  │Broker 4│ │         └──────────┘
   └──────────┘         │  └────────┘  └────────┘ │
                        └─────────────────────────┘
```

### 17.1 Six terms you must know

| Term | What it is |
|---|---|
| **Broker** | A Kafka server. A cluster has many brokers. Brokers store data and serve clients. |
| **Topic** | A named stream of messages — like a log file. "Orders", "Clicks", "Logs". |
| **Partition** | Each topic is split into N partitions for parallelism. A partition is an *ordered, append-only log*. |
| **Offset** | A monotonically increasing number for each message in a partition. *The* primary key for messages. |
| **Producer** | Application that writes messages to a topic. |
| **Consumer** | Application that reads messages from a topic. |
| **Consumer Group** | A set of consumers cooperating to read a topic — each partition goes to exactly one consumer in the group. |
| **Replica** | A copy of a partition on a different broker (for fault tolerance). |
| **Leader / Follower** | One replica of each partition is the *leader* (handles all reads/writes); others are *followers* (passively replicate). |
| **ZooKeeper / KRaft** | Cluster coordination service (older: ZooKeeper; newer: built-in KRaft). |

---

## 18. Topics & Partitions — *the* core abstraction

### 18.1 A topic is a log

A **topic** is just an append-only log:

```
Topic "orders":   [ msg0 | msg1 | msg2 | msg3 | msg4 | ... ]
                   offset 0   1     2     3     4
```

New messages get appended. Each message has a permanent **offset**.

### 18.2 Partitions enable parallelism

A topic is split into N **partitions**, each on a different broker:

```
Topic "orders" (3 partitions):

  Partition 0:  [ msg | msg | msg | ... ]   on Broker 1
  Partition 1:  [ msg | msg | msg | ... ]   on Broker 2
  Partition 2:  [ msg | msg | msg | ... ]   on Broker 3
```

- **Order is guaranteed *within* a partition**, not across partitions.
- More partitions = more parallel consumers = more throughput.
- Producer chooses which partition (round-robin, by key hash, or custom).

### 18.3 Offsets — the message ID

```
Partition 0:  msg₀  msg₁  msg₂  msg₃  ...
              ^0    ^1    ^2    ^3
```

Each consumer **tracks its own offset** — "I've read up to msg₂; next time start from msg₃." Consumers can:
- **Move forward** — normal consumption.
- **Reset to 0** — replay all history.
- **Reset to a timestamp** — replay last 24 hours.

This **replayability** is one of Kafka's superpowers.

---

## 19. Producers, Consumers, and Consumer Groups

### 19.1 Producer

```python
producer.send("orders", key="user_42", value=order_json)
```

- Producer picks the partition (default: hash the key, so all messages from `user_42` go to the same partition → in-order).
- Async by default — fire and (mostly) forget.
- Can request **acks**: 0 (don't wait), 1 (wait for leader), all (wait for all replicas) — tradeoff between speed and durability.

### 19.2 Consumer

```python
consumer.subscribe(["orders"])
for msg in consumer:
    process(msg)
    consumer.commit()    # save offset
```

Consumer pulls in batches. **Pull-based** — consumer controls its own pace.

### 19.3 Consumer Groups — the magic feature

A **Consumer Group** is a set of consumer instances that **share the work** of reading a topic.

```
Topic "orders" with 4 partitions:

Group "fraud-detection":
  Consumer A → reads P0, P1
  Consumer B → reads P2, P3

Group "warehouse-loader":
  Consumer X → reads P0
  Consumer Y → reads P1
  Consumer Z → reads P2, P3
```

Rules:
- Each partition is consumed by **exactly one consumer** in a group.
- **Different groups read independently** — every group sees every message.
- Add a consumer to a group → Kafka rebalances partitions automatically.

> **Why this is brilliant.** It naturally supports both:
> - **Queue semantics** (1 group, N consumers split work) → load balancing.
> - **Pub-sub semantics** (N groups, 1 consumer each) → fan-out.

---

## 20. Replication — fault tolerance

Each partition has **N replicas** spread across brokers (configurable, typically **replication factor = 3**).

```
Partition 0:  Leader on Broker 1, Followers on Broker 2 + 3
Partition 1:  Leader on Broker 2, Followers on Broker 1 + 3
Partition 2:  Leader on Broker 3, Followers on Broker 1 + 2
```

- All reads/writes go to the **leader**.
- Followers asynchronously replicate from leader.
- If a leader broker dies, **ZooKeeper/KRaft elects a new leader** from the followers — automatic failover.
- **In-Sync Replicas (ISR)** — replicas caught up with leader. Only ISRs can be promoted.

This is identical in spirit to HDFS replication — diversity for durability.

---

## 21. The Kafka API surface

Kafka exposes 5 APIs:

| API | What it does |
|---|---|
| **Producer API** | Send messages to topics. |
| **Consumer API** | Read messages from topics. |
| **Streams API** (Kafka Streams) | Build stream-processing apps in Java. Stateful, exactly-once. |
| **Connect API** | Pre-built connectors from/to databases, S3, Elastic, etc. |
| **Admin API** | Manage topics, brokers, ACLs programmatically. |

---

## 22. Use cases for Kafka

The slide deck mentions broad categories — here are the canonical ones:

1. **Log aggregation** — every microservice → Kafka → centralized log store.
2. **Stream processing** — real-time analytics with Spark Streaming / Flink reading Kafka.
3. **Event sourcing** — store every state change as an event; rebuild state by replay.
4. **Messaging** — replace traditional MQ for inter-service communication.
5. **Metrics + monitoring** — apps publish metrics → Kafka → Grafana / Prometheus.
6. **Activity tracking** — clicks, views, searches → Kafka → ML pipelines (LinkedIn's original use case).
7. **CDC (Change Data Capture)** — DB changes → Debezium → Kafka → downstream systems.
8. **Commit log replication** between databases.

---

## 23. Kafka guarantees (deeply examable)

- **In-partition order** — messages within one partition arrive at consumers in the order they were produced.
- **Cross-partition order** — *not* guaranteed.
- **At-least-once delivery** — default; a message may be consumed more than once if a consumer crashes between processing and committing offset.
- **Exactly-once** — supported (since Kafka 0.11) using idempotent producers + transactions.
- **Durability** — once a message is acknowledged with `acks=all`, it's on disk on every ISR.

---

## 24. The pub/sub model — Kafka in one picture

```
              Producer (writes)
                     │
                     ▼
    ┌────────────────────────────────────┐
    │  Topic ──> Partition 0 ──> Broker1 │  ← replicated
    │       \─> Partition 1 ──> Broker2 │
    │        \> Partition 2 ──> Broker3 │
    └────────────────────────────────────┘
         │            │            │
         ▼            ▼            ▼
    Consumer Group A  Consumer Group B  ...
    (each gets all msgs, but split work internally)
```

Producer doesn't know about consumers. Consumer doesn't know about producers. Kafka in the middle is the **decoupling layer**. That decoupling is *the* reason every modern data stack uses it.

---

## 25. Why Kafka is great for Big Data

- **Scales horizontally** — add brokers, add partitions, throughput grows linearly.
- **Durable** — disk-resident, replicated. Replays at any time.
- **Decouples producers from consumers** — add a new consumer without touching producers.
- **Real-time** — sub-second end-to-end latency.
- **Foundation for streaming analytics** — Spark Streaming / Flink / Kafka Streams.

---

# PART D — CHEAT SHEET

## 26.1 Pig in 10 lines

- Pig = Pig Latin (language) + Pig Engine (runtime).
- Pig Latin = procedural, data-flow language; compiles to MR/Tez/Spark.
- 4 data types: **Atom, Tuple, Bag, Map**.
- 5 must-know operators: **LOAD, FILTER, FOREACH GENERATE, GROUP BY, STORE**.
- Two modes: **local** (testing), **MapReduce** (production).
- Word count = 5 lines (vs Java MR's 50).
- Use for **ETL** and **semi-structured** data.
- Schema is **optional** — schema on read.
- UDFs = User Defined Functions (Java/Python/JS).
- Sweet spot: multi-step pipelines.

## 26.2 Hive in 10 lines

- Hive = SQL-on-Hadoop. Built by Facebook (2008).
- HiveQL ≈ SQL.
- Compiles to MR / Tez / Spark.
- Schema **stored in the Metastore** (MySQL/Postgres).
- **Schema on read** — files in HDFS, schema applied at query time.
- **Managed** vs **External** tables → DROP behavior differs.
- **Partitioning** = HDFS subdirs by column value → fast filtered queries.
- **Bucketing** = hash-based file split for sampling + joins.
- File formats: **TextFile, Parquet, ORC, Avro**.
- Use for **analytics / BI**; not for OLTP.

## 26.3 Pig vs Hive

| | Pig | Hive |
|---|---|---|
| Style | Procedural | Declarative |
| Language | Pig Latin | HiveQL |
| Schema | Optional | Required (Metastore) |
| Audience | Engineers | Analysts |
| Built by | Yahoo | Facebook |
| Best for | ETL pipelines | Ad-hoc analytical queries |

## 26.4 Kafka in 10 lines

- Kafka = distributed pub/sub messaging platform with durable log storage.
- Built at **LinkedIn (2011)**.
- Core entities: **Broker, Topic, Partition, Offset, Producer, Consumer, Consumer Group, Replica**.
- **Topic** = stream of messages, split into **partitions** for parallelism.
- **Order guaranteed inside a partition**, not across partitions.
- **Consumer Group** = consumers cooperating; each partition → exactly one consumer in the group.
- **Replication factor = 3** typical; one replica is **leader**, rest are **followers**.
- **ZooKeeper / KRaft** handles cluster coordination + leader election.
- Replayability = a major superpower (rewind to any offset).
- Default delivery: **at-least-once**; **exactly-once** via idempotent + transactional APIs.

## 26.5 Likely exam Q&A

| Q | A |
|---|---|
| What is Pig? | High-level data-flow scripting platform; you write Pig Latin, it compiles to MapReduce/Spark. |
| Pig data types? | Atom (value), Tuple (row), Bag (table), Map (key-value). |
| Pig vs SQL? | Pig is procedural ("how"), SQL is declarative ("what"). Pig handles multi-step + semi-structured better. |
| What is Hive? | SQL-based data warehouse on Hadoop, compiles HiveQL to MapReduce/Tez/Spark. |
| Hive Metastore? | Central catalog (MySQL/Postgres) holding table schemas, partitions, locations. |
| Managed vs External? | DROP on managed deletes data; on external only deletes metadata. |
| Why partitioning? | Filtered queries skip whole subdirectories — orders of magnitude faster. |
| Why bucketing? | Hash-split partitions to enable sampling and efficient bucketed joins. |
| Pig vs Hive — which for ETL? | Pig (procedural fits multi-step ETL). |
| Pig vs Hive — which for ad-hoc SQL? | Hive. |
| Schema-on-read vs schema-on-write? | Hive/Pig: schema applied when querying (flexible). RDBMS: schema enforced when loading (strict). |
| What is Kafka? | Distributed pub/sub messaging platform — durable log storage + real-time delivery. |
| Topic vs Partition vs Offset? | Topic is a named stream; partition is one ordered append-only log inside it; offset is the position of a message in a partition. |
| What is a Consumer Group? | A set of consumers that cooperatively read a topic — each partition goes to exactly one consumer in the group. |
| How does Kafka achieve fault tolerance? | Each partition is replicated (typically 3×) across brokers; leader handles I/O, followers replicate; ZK/KRaft elects new leader on failure. |
| Kafka delivery semantics? | At-least-once by default; exactly-once with idempotent producers + transactions. |
| Pub/sub vs Request-Response? | Pub/sub decouples producer + consumer (async, fan-out); request-response is synchronous and 1:1. |
| Why Kafka beats RabbitMQ? | Higher throughput (millions msg/sec), disk-persistent, replayable, native multi-consumer. |
| Why every modern data stack uses Kafka? | Decouples N producers from M consumers (N+M connections instead of N×M); durable replay; foundation of streaming analytics. |

## 26.6 The mental picture for Unit 5

```
                    ┌────────────────────────┐
   live events ──▶  │       Kafka            │  ──▶ Spark Streaming
                    │  topics + partitions   │      Flink
                    └─────────┬──────────────┘
                              ▼ (also lands)
                    ┌────────────────────────┐
                    │         HDFS / S3       │
                    └─────────┬──────────────┘
                              ▼
                    ┌────────────────────────┐
                    │    Pig (ETL scripts)    │
                    │    Hive (SQL warehouse) │   ← analysts / BI
                    └─────────┬──────────────┘
                              ▼
                          Reports / Dashboards
```

If you can re-draw this picture and say:
- *"Pig is procedural Hadoop scripting; Hive is SQL-on-Hadoop."*
- *"Kafka is the decoupling pub/sub layer that connects every system to every other system."*

You have Unit 5.

---

*Made for: rajnikant@9series.com — BDA exam prep, PDEU.*
*Sources: 5 PIG and HIVE.pdf (87 slides) and Apache Kafka I.pdf + II.pdf (45 slides), with intuition, comparison tables, and standard textbook coverage layered in. Pig 4-data-types, Hive metastore + partitioning, Kafka topics/partitions/offsets/consumer-groups are the high-frequency exam concepts — drilled in §4, §11, §17–§19.*
