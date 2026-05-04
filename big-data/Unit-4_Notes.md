# Unit 4 — Apache Spark, Data Formats, Serialization & Persistence

> **What this unit is.** Unit 3 was MapReduce — disk-heavy, batch-only. Unit 4 is **how the industry replaced it**: Apache Spark (in-memory, 10–100× faster), the storage formats that feed Spark (Avro for ingestion, Parquet for analytics), and the *engineering knobs* that make Spark fast (serialization + persistence/caching).
>
> Three big topics:
> 1. **Spark** — what it is, RDD/DataFrame/DAG, transformations vs actions, lazy evaluation, jobs/stages/tasks, cluster anatomy, streaming.
> 2. **Avro vs Parquet** — row-based vs columnar storage formats. The "ingest in Avro, analyze in Parquet" pattern.
> 3. **Serialization & Persistence** — why MapReduce was slow at iterative jobs, and how Spark's cache/persist + storage levels fix it.

---

## 0. The mental picture in one paragraph

You have 1 TB of logs. With MapReduce, every iteration writes intermediate results back to HDFS — for a 30-iteration ML algorithm, that's *60 disk hops*. Disk is ~100× slower than RAM. Spark says: *keep intermediate results in cluster RAM* — so iteration 2 reads from RAM, not disk. Result: same algorithm finishes in minutes instead of hours. To make this work, Spark needs three new ideas:

1. **RDD** — a distributed in-memory dataset that knows how to recompute itself from lineage if a node fails.
2. **Lazy evaluation + DAG** — Spark doesn't run anything until you ask for an answer; it builds a graph of operations and optimizes the whole graph at once.
3. **Storage formats + serialization + persistence** — control over *where* (RAM/disk/off-heap), *how* (compressed, serialized), and *whether* (cache/persist) data is kept between operations.

Everything in this unit is unpacking those three ideas.

---

# PART A — APACHE SPARK

## 1. What is Spark?

> Apache Spark is an **integrated, fast, in-memory, general-purpose engine for large-scale data processing.**

Three claims in that one sentence:

- **In-memory** — it caches working data in RAM, avoiding repeated disk I/O.
- **General-purpose** — not just `map` + `reduce`. It supports **SQL queries, streaming, machine learning, and graph algorithms** in one framework.
- **Large-scale** — runs on clusters of hundreds or thousands of nodes, like Hadoop.

Performance claim: **up to 100× faster than Hadoop in memory; 10× faster even on disk.** The win comes from *not* writing intermediate results to disk between operations.

### 1.1 History

- **2009** — built at **UC Berkeley AMPLab**.
- **2010** — open-sourced.
- **~2014** — became an Apache top-level project, started overtaking MapReduce in industry use.

### 1.2 Spark is **not** a replacement for HDFS

Crucial distinction: **Spark replaces MapReduce, not Hadoop.** Spark has *no storage layer of its own.* It happily sits on top of HDFS, S3, HBase, Cassandra — anything that holds data. What it replaces is the *processing* layer (MapReduce).

```
                  ┌──────────────────────┐
                  │    Apache Spark       │  ← processing (replaces MapReduce)
                  └──────────────────────┘
                              │
                  ┌──────────────────────┐
                  │  HDFS / S3 / HBase   │  ← storage (Spark doesn't replace this)
                  └──────────────────────┘
```

### 1.3 Why Spark exists — the three motivating problems

1. **Iterative algorithms** (k-means, gradient descent, PageRank) — need to re-process the same data many times. MapReduce reads from HDFS every iteration → catastrophic.
2. **Interactive data mining** — analysts want to issue ad-hoc queries on the same dataset. MapReduce has multi-second startup just to *read* the data.
3. **Stream processing** — modern apps (fraud, IoT, real-time dashboards) need answers in seconds, not hours.

In all three cases, **keeping data in RAM gives an order-of-magnitude speedup.**

### 1.4 Spark's framework requirements (the design goals)

- **Scalable** to large clusters (100s–1000s of nodes).
- **Second-scale latencies** (not minutes like MapReduce).
- **Simple programming model** (functional API, ~80 operators).
- **Integrated** with batch + interactive + streaming.
- **Efficient fault tolerance** even for stateful computations.

---

## 2. Spark architecture — the layered stack

```
┌────────────────────────────────────────────────────────┐
│  Spark SQL │ Spark Streaming │ MLlib  │   GraphX       │
│ (Structured│  (Real-Time)    │ (ML)   │  (Graphs)      │
│   Data)    │                 │        │                │
├────────────────────────────────────────────────────────┤
│                  Spark Core (API)                       │
├────────────────────────────────────────────────────────┤
│  Standalone Scheduler  │  YARN  │  Mesos  │ Kubernetes │  ← Cluster Managers
└────────────────────────────────────────────────────────┘
```

- **Spark Core** — the engine. RDDs, scheduling, fault tolerance, memory management.
- **Spark SQL** — query structured/relational data with SQL or DataFrame API.
- **Spark Streaming** — process streams (Kafka, Flume, sockets) as micro-batches.
- **MLlib** — scalable machine-learning library (regression, classification, clustering, recommendation).
- **GraphX** — graph computation (PageRank, connected components, shortest paths).
- **Cluster Managers** — Spark doesn't own machines. It asks **YARN, Mesos**, its own **Standalone Scheduler**, or Kubernetes for them.

> **Why this matters.** A single Spark application can issue an SQL query, train an ML model, and process a Kafka stream — *all using the same engine, sharing the same data in memory.* That's why Spark "won" — one framework instead of five.

---

## 3. RDD — Resilient Distributed Dataset (the core abstraction)

**RDD = a partitioned, immutable, distributed collection of records that knows how to rebuild itself.**

Break that down:

- **Partitioned** — split across many machines for parallel processing.
- **Immutable** — once created, never modified. Operations produce *new* RDDs.
- **Distributed** — chunks live on different cluster nodes' RAM.
- **Resilient** — if a node fails, the RDD can be **recomputed from its lineage** (the recipe of how it was built).

### 3.1 Why RDDs were a breakthrough

Two workloads MapReduce handled badly — and the only two RDDs were designed for:

1. **Iterative algorithms** (ML, graph)
2. **Interactive data mining**

Both needed the same thing: **fast in-memory data sharing across parallel jobs**. MapReduce's only sharing mechanism was HDFS — which means **replication + serialization + disk I/O** for every share. Hadoop apps spent **>90% of their time on HDFS read/write**.

RDDs share data in **distributed memory** instead. Iteration 2 reads from RAM (microseconds) instead of HDFS (milliseconds-to-seconds).

### 3.2 How an RDD can be created (only two ways)

1. **Read from stable storage** — `spark.textFile("hdfs://...")`, `spark.read.parquet(...)`.
2. **Transform an existing RDD** — `oldRDD.filter(...).map(...)`.

That's it. You cannot construct an RDD by mutating one — they're immutable.

### 3.3 RDD operations: Transformations vs Actions

```
Transformations  → produce a new RDD     (map, filter, groupByKey, ...)
Actions          → return a value to driver, or write output  (reduce, count, collect, save)
```

**Transformations are LAZY.** Spark records *what* you want done but doesn't actually do it until an Action is called. Why? So Spark can **optimize the whole graph** before executing.

**Actions trigger execution.** When you call `.count()` or `.collect()`, Spark looks at the chain of transformations, builds a DAG, optimizes it, and finally runs it.

#### Transformations (a non-exhaustive list)

| Operation | What it does |
|---|---|
| `map(f)` | apply *f* to every element |
| `filter(f)` | keep elements where *f* returns true |
| `flatMap(f)` | apply *f*, flatten the results (one input → many outputs) |
| `sample(...)` | random subset |
| `union(other)` | concatenate two RDDs |
| `join(other)` | inner join two RDDs of pairs |
| `groupByKey()` | group all values per key (wide!) |
| `reduceByKey(f)` | combine values per key with *f* |
| `sortByKey()` | sort by key |
| `cogroup(other)` | group both RDDs' values by key |
| `mapValues(f)` | apply *f* only to values, keep keys |
| `cross(other)` | cartesian product |

#### Actions

| Operation | What it does |
|---|---|
| `collect()` | bring entire RDD to driver as a list (use carefully — RDD must fit in driver RAM) |
| `count()` | return number of elements |
| `first()` | first element |
| `take(n)` | first *n* elements |
| `reduce(f)` | aggregate all elements with *f* |
| `foreach(f)` | run *f* on each element (side effects) |
| `save(path)` | write to HDFS / S3 etc. |
| `lookupKey(k)` | for paired RDDs, look up values for key |

### 3.4 Lazy evaluation — *the* mental model

```
val lines = sc.textFile("log")        # transformation — does NOTHING yet
val errors = lines.filter(_.contains("ERROR"))   # still nothing
val msgs = errors.map(_.split('\t')(2))          # still nothing
msgs.count()                          # ACTION — Spark NOW reads the file, filters, maps, counts
```

This is why Spark can be smart: by the time you call `.count()`, Spark sees the whole pipeline and can fuse `filter + map` into one pass over the data.

### 3.5 Narrow vs Wide transformations (this is *the* exam concept)

Each transformation falls into one of two categories based on **how data flows between partitions**:

| | **Narrow** | **Wide** |
|---|---|---|
| Definition | Each input partition contributes to **one** output partition | Each input partition contributes to **many** output partitions |
| Data movement | None (computation stays local) | Shuffle across the network |
| Example | `map`, `filter`, `flatMap`, `mapPartitions` | `groupByKey`, `reduceByKey`, `join`, `sortByKey` |
| Cost | Cheap | Expensive (network + serialization) |
| Stage boundary | Inside a stage | Defines a stage boundary |

> **Intuition.** A narrow transformation is "I can do this on my own data, alone." A wide transformation is "I need everyone else's data first" — which forces a shuffle. **Stages in Spark are demarcated by wide transformations.**

### 3.6 RDD lineage and fault tolerance — *the* magic

Each RDD remembers its parent and the transformation used to derive it. This chain is the **lineage graph**.

```
HDFS file ─filter─▶ filteredRDD ─map─▶ mappedRDD
```

If `mappedRDD` partition 7 is lost (node died), Spark looks at the lineage and says: "I can recompute partition 7 by re-running `filter+map` on the corresponding HDFS block." **No replication needed.**

This is why RDD = **R**esilient: not because of redundant copies, but because of recomputability.

---

## 4. DataFrames — RDDs with structure

A **DataFrame** is an RDD with a **schema** (named, typed columns) — basically a distributed table.

```
+------+-------+-----+--------+
|  ID  | Name  | Age | City   |
+------+-------+-----+--------+
| 101  | Alice |  25 | Mumbai |
| 102  | Bob   |  30 | Delhi  |
+------+-------+-----+--------+
```

**Why DataFrames matter:**

1. **You write higher-level code** — `df.filter(df.Age > 25).groupBy("City").count()` is more readable than RDD ops.
2. **The Catalyst optimizer can see the schema** — it can push filters down, prune columns, reorder joins.
3. **Tungsten encoding** — DataFrames use a binary in-memory format that's 5–10× more compact than Java objects.

In practice, **always prefer DataFrames over raw RDDs** unless you need the low-level control.

---

## 5. Partitions — *how* the data is split

To run in parallel, Spark splits each RDD/DataFrame into **partitions** — one chunk per executor core.

- **A partition = a collection of rows that lives on one machine in our cluster.**
- 1 partition → parallelism of 1 (even if you have 1000 executors).
- 1000 partitions but 1 executor → still parallelism of 1.
- For real parallelism, you want **partitions ≥ number of executor cores.**

**Example calibration (from the slides):**
```
RDD size      = 2 GB
Partitions    = 200
Partition size= 10 MB
Executors     = 4 × 32 GB RAM
Per executor  = 50 partitions
```

### 5.1 Repartition vs Coalesce

| Operation | Use when | Behavior |
|---|---|---|
| `repartition(n)` | Increasing partitions | Full shuffle (expensive but balanced) |
| `coalesce(n)` | Decreasing partitions | No shuffle; merges existing partitions |

Rule of thumb: **coalesce when shrinking** (it's cheap), **repartition when growing or rebalancing**.

---

## 6. Spark cluster anatomy

```
┌─────────────────────────────────────────────┐
│         Driver (your main() runs here)       │
│  - SparkSession                              │
│  - Builds DAG                                │
│  - Splits work, schedules tasks              │
└───────────────┬──────────────────────────────┘
                │
        ┌───────▼────────┐
        │ Cluster Manager│   (YARN / Mesos / Standalone / K8s)
        └───────┬────────┘
                │ allocates resources
   ┌────────────┼────────────────────┐
   │            │                    │
┌──▼────┐    ┌──▼────┐            ┌──▼────┐
│Worker1│    │Worker2│   ...      │WorkerN│
│ Exec  │    │ Exec  │            │ Exec  │
│ T T T │    │ T T T │            │ T T T │
└───────┘    └───────┘            └───────┘
```

### 6.1 The four roles

| Component | Role |
|---|---|
| **Driver** | Runs `main()`, builds DAG, schedules + distributes tasks to executors, collects results. *Heart of the application.* |
| **Cluster Manager** | Owns the physical machines; allocates resources to applications. Spark Standalone, YARN, Mesos, or K8s. |
| **Worker** | A machine in the cluster. |
| **Executor** | A JVM process on a Worker. Runs tasks and stores cached data in its RAM. |
| **Task** | The smallest unit of work; one task processes one partition. |

### 6.2 Spark Session — your entry point

```java
import org.apache.spark.sql.SparkSession;

SparkSession spark = SparkSession.builder()
    .appName("My App")
    .config("spark.some.config.option", "some-value")
    .getOrCreate();
```

Old code may use `SparkContext`; modern code uses `SparkSession` (which contains a context internally).

### 6.3 Lifecycle of a Spark application — 10 steps

1. **User submits** — `spark-submit myApp.py`.
2. **Driver initiates Spark Session** — starts a JVM, creates `SparkSession`, connects to Cluster Manager.
3. **DAG creates logical plan** — Driver analyzes your transformations (`map → filter → reduce`) and builds a Directed Acyclic Graph. **Still no execution.**
4. **Driver requests resources** — "I need executors for this work."
5. **Cluster Manager allocates** — finds free workers, launches executors with the requested RAM/CPU.
6. **Driver connects to workers** — sends them serialized functions + metadata.
7. **Workers execute tasks** — read data from HDFS, process partitions, perform transformations, shuffle if needed.
8. **Workers return results to Driver** — for actions like `count()`, `collect()`, `take()`.
9. **Driver returns result to user** — you see your output.
10. **Application ends** — Driver shuts down, executors are removed, resources released.

---

## 7. Jobs, Stages, Tasks — *the hierarchy*

This is the second most-asked Spark exam concept after narrow vs wide.

```
   Application
      │
      ▼
     Job ◀──────── triggered by every Action
      │
      ▼
   Stage ◀──────── delimited by Wide transformations (shuffle boundaries)
      │
      ▼
    Task  ◀──────── one Task per partition; does the actual work on an Executor
```

| Term | Definition |
|---|---|
| **Application** | Your whole submitted program. One Driver, many Executors. |
| **Job** | One high-level computation triggered by **one Action** (e.g., `count()`). |
| **Stage** | A group of operations that can run **without shuffling**. New stage = new shuffle. |
| **Task** | The smallest unit of execution. One task per partition. |

### 7.1 Stages explained

Spark divides each Job into **Stages** at every wide transformation. Within a stage there are no shuffles — just a chain of narrow transformations that can be **pipelined into one pass**.

> **Recipe analogy.** A stage is a recipe; each task is one chef cooking that recipe on a different burner. With 200 partitions, the stage runs as 200 parallel tasks.

### 7.2 Job scheduling techniques

When multiple users / jobs share a cluster, Spark can schedule three ways:

| Mode | How |
|---|---|
| **FIFO** *(default)* | Jobs run in submission order. Long job blocks small jobs. |
| **Fair** | Cluster resources split fairly among jobs. Each gets a slice. |
| **Dynamic Resource Allocation** | Spark adds/removes executors on the fly based on workload. Saves resources. |

---

## 8. The DAG and visualization

Spark's UI draws every Job as a graph:

- **Blue boxes** = operations (textFile, flatMap, map, reduceByKey, ...).
- **Black dots** = the RDDs created by those operations.
- **Green dot** = a *cached* RDD in memory.
- **Stage boundaries** = wherever a shuffle must happen.

Reading these graphs is how you debug performance.

### Common operations on the DAG

| Transformations (define a new RDD) | Actions (return a result) |
|---|---|
| `map`, `filter`, `flatMap`, `sample` | `collect`, `reduce`, `count` |
| `groupByKey`, `reduceByKey`, `sortByKey` | `save`, `lookupKey`, `take`, `first` |
| `union`, `join`, `cogroup`, `cross` | `foreach` |
| `mapValues` | |

---

## 9. Spark Streaming — discretized streams (DStreams)

Stream-processing systems (Storm, Flink) process data **one record at a time** — fast but state is fragile (if a node dies, that mutable state is lost).

### Spark's trick: micro-batches

> **Discretized Stream Processing** = run a streaming computation as a **series of very small, deterministic batch jobs.**

```
   live stream ──┐
                 ▼
       ┌──┐ ┌──┐ ┌──┐  ← chop into batches of X seconds (often 0.5–1s)
       │  │ │  │ │  │
       └──┘ └──┘ └──┘
         │    │    │
         ▼    ▼    ▼
        Spark batch jobs (RDD operations)
         │    │    │
         ▼    ▼    ▼
      result result result
```

- Batch size as low as **0.5 seconds**, latency ~1 second.
- Each micro-batch is a regular **RDD**, so you reuse the same API.
- Same code can do both batch and streaming — huge productivity win.

### DStream — the streaming abstraction

A **DStream** is a sequence of RDDs, one per micro-batch.

```scala
val tweets = ssc.twitterStream(...)              // DStream[Status]
val hashTags = tweets.flatMap(getTags)           // DStream[String]
val tagCounts = hashTags.countByValue()          // DStream[(String, Long)]
hashTags.saveAsHadoopFiles("hdfs://...")         // output operation
```

### Sliding-window operations

```scala
hashTags.window(Minutes(10), Seconds(1)).countByValue()
```
- **Window length** = 10 minutes (analyze the last 10 minutes of data).
- **Sliding interval** = 1 second (recompute every second).

Used for "trending hashtags last 5 minutes" style applications.

### Why micro-batch beats record-at-a-time

- **Stateful fault tolerance** — each batch is an RDD with lineage. If a node dies, recompute. Plain stream processors must replay event logs and rebuild state — much harder.
- **Code reuse** — same logic for batch + stream.
- **Higher throughput** — batches amortize per-record overhead.

Cost: latency ≥ batch interval (~1 sec, not microseconds). For sub-second latency, use Flink.

---

## 10. Spark vs Hadoop — the comparison table

| Feature | Hadoop (MapReduce) | Spark |
|---|---|---|
| **Purpose** | Resilient cost-effective storage + processing | Fast general-purpose engine for large-scale processing |
| **Core component** | HDFS | Spark Core (in-memory engine) |
| **Storage** | Has its own (HDFS) | None — uses HDFS, S3, HBase, Cassandra |
| **Fault tolerance** | Replication (3× on disk) | RDD lineage (recompute from parent) |
| **Processing** | Batch only | Batch + Stream + ML + Graph + SQL |
| **Sweet spot** | Big batch jobs | Iterative + interactive jobs that fit (mostly) in memory |
| **Speed** | Disk-bound, slow for iterations | 10× faster on disk; 100× faster in memory |
| **Security** | More mature | Less mature |
| **Failure recovery** | Disk after every op = always recoverable | RDD reconstructed from lineage |
| **Analytics tools** | Separate engines | Built-in MLlib + GraphX |
| **Compatibility** | HDFS-centric | Works with HDFS + many other stores |
| **Languages** | Java | Scala (native), Python, R, Java |
| **Origin** | Yahoo | UC Berkeley AMPLab |
| **Distributors** | Cloudera, Horton, MapR | Databricks, AMPLab |

> **One-line summary.** Hadoop is durable, slow, batch. Spark is fast, in-memory, multi-paradigm.

---

## 11. The classic Spark example — Log Mining

```scala
val lines    = spark.textFile("hdfs://...")              // base RDD
val errors   = lines.filter(_.startsWith("ERROR"))       // transformed RDD
val messages = errors.map(_.split('\t')(2))
val cached   = messages.cache()                          // KEEP IN MEMORY

cached.filter(_.contains("foo")).count                   // action 1
cached.filter(_.contains("bar")).count                   // action 2
// scale: 1 TB of logs, 5–7 sec/query (vs 170 sec on disk!)
```

Reading the same data only once and keeping it in RAM is the entire point of Spark.

### Logistic Regression in Spark (vs Hadoop)

```scala
val data = spark.textFile(...).map(readPoint).cache()
var w = Vector.random(D)
for (i <- 1 to ITERATIONS) {
  val gradient = data.map(p =>
    (1 / (1 + exp(-p.y * (w dot p.x))) - 1) * p.y * p.x
  ).reduce(_ + _)
  w -= gradient
}
```

**Performance** (slide chart):
- Hadoop: ~127 s **per iteration**.
- Spark: 174 s for first iteration, then ~6 s per iteration after that.
- Over 30 iterations: Hadoop ≈ 3800 s; Spark ≈ 350 s. **~10× total.**

The Spark first iteration is slow because that's when data is cached; subsequent iterations skip the disk entirely.

---

## 12. Spark applications — real use cases

- **Real-time log monitoring** (Conviva watches HBO/ESPN/ABC streams)
- **Massive NLP**
- **Recommendation systems** (matrix factorization)
- **Predictive analytics** (Quantifind)
- **City traffic prediction** (Mobile Millennium — Bay Area)
- **Twitter spam classification** (Monarch)
- **Hive on Spark** (Shark — 40× faster than plain Hive)

### Why two stacks (streaming + batch) is painful

A pre-Spark company needed:
- A custom streaming system (1000s of metrics, dozens of nodes).
- A separate Hadoop batch system for daily/monthly reports.

Result: **double the engineering, double the bugs, double the headache.** Spark unified these.

---

# PART B — DATA STORAGE FORMATS: AVRO vs PARQUET

## 13. Why storage format matters

The format you save data in dramatically affects:
- **Storage cost** (compression).
- **Query speed** (read pattern).
- **Schema flexibility** (can fields change?).
- **Tool compatibility**.

The two big formats in the Hadoop/Spark world: **Avro** (row-based) and **Parquet** (columnar). They're not competitors — they serve **different stages** of a pipeline.

## 14. What is Avro?

> **Apache Avro** is a **row-based** serialization format. It stores entire records sequentially. Schema is defined in **JSON** but data is stored in a **compact binary** form.

### Features

- **Schema evolution** — schema is embedded with the data; you can add/modify fields without rewriting the dataset. Old readers work with new files; new readers work with old files.
- **Compact binary** — much smaller than JSON/XML, faster network transfer.
- **Self-describing** — reader doesn't need an external schema; the file carries it.
- **Fast writes** — appending a record is just appending bytes.

### Use cases

- **Streaming + messaging** — *de facto* standard for Kafka messages (with Confluent Schema Registry).
- **Data exchange between applications.**
- **Row-oriented workloads** (write-heavy, full-record reads).
- **Log storage / event ingestion.**

### Avro storage layout

For the table:
```
ID | Name | Age | City
101 | Alice | 25 | New York
102 | Bob   | 30 | Chicago
103 | Carol | 28 | Seattle
```

Avro stores:
```
[101, Alice, 25, New York]
[102, Bob,   30, Chicago]
[103, Carol, 28, Seattle]
```

Each record sits together. Great for "give me whole row 102." Bad for "give me just the Age column for all rows."

---

## 15. What is Parquet?

> **Apache Parquet** is a **columnar** storage format optimized for **analytical queries**. It stores data column-by-column, not row-by-row.

### Features

- **Columnar storage** — values for a single column are stored together. A query that needs only "Age" reads *just* the Age column, ignoring everything else (column pruning).
- **Heavy compression** — because adjacent values in a column have the same type and often similar content, Parquet compresses brilliantly with:
  - **Dictionary encoding** — replace repeated strings with small integer IDs.
  - **Run-length encoding** — `[A, A, A, B, B]` → `[(A,3), (B,2)]`.
  - **Bit-packing** — pack many small ints into bytes.
- **Predicate pushdown** — Parquet stores min/max stats per chunk; the reader can skip entire chunks.
- **Optimized for nested data** (deeply hierarchical structs).

### Use cases

- **Data warehousing + analytics** (Redshift, BigQuery, Snowflake).
- **Big-data processing** (Spark, Hive, Presto).
- **Read-heavy / column-selective workloads**.
- **OLAP** (Online Analytical Processing).

### Parquet storage layout

Same table, different layout:
```
ID:   [101, 102, 103]
Name: [Alice, Bob, Carol]
Age:  [25, 30, 28]
City: [New York, Chicago, Seattle]
```

Each column is a contiguous array. Querying just "Age" reads only that array. Brilliant for analytics.

---

## 16. Avro vs Parquet — the comparison table

| Feature | **Avro** | **Parquet** |
|---|---|---|
| **Storage Format** | Row-based | Columnar |
| **Best For** | Streaming, event data, schema evolution | Analytical queries, big-data analytics |
| **Schema Evolution** | Excellent — schema travels with data | Limited — possible but careful |
| **Compression** | Compact binary, but not column-optimized | Heavy (dictionary + RLE + bit-packing) |
| **Read performance** | Slower for analytics (must read whole rows) | Faster (only required columns are read) |
| **Write performance** | Faster (sequential row appends) | Slower (columnar shuffling overhead) |
| **Query efficiency** | Inefficient for analytical queries | Highly efficient |
| **File size** | Generally larger | Smaller |
| **Use cases** | Kafka, log storage, ingestion | Data lakes, warehouses, ETL output |
| **Frameworks** | Kafka, Hadoop, Spark | Spark, Hive, Presto, Snowflake |
| **Nested data** | Supported but needs schema definition | Optimized for nested structs |
| **Interoperability** | Streaming platforms | Big-data analytics |
| **File extension** | `.avro` | `.parquet` |
| **Industry adoption** | Streaming, logging, real-time pipelines | Warehousing, BI, batch analytics |

### When to use which (decision table)

| Scenario | Pick |
|---|---|
| Real-time streaming (Kafka, logs, messaging) | **Avro** |
| Frequent schema changes / evolving schema | **Avro** |
| Row-based storage for fast writes | **Avro** |
| Data exchange between applications | **Avro** |
| Big data analytics + querying | **Parquet** |
| Efficient storage + compression | **Parquet** |
| Read-heavy workloads (data lakes, warehousing) | **Parquet** |
| Columnar querying / filtering | **Parquet** |

---

## 17. The "Avro for ingest, Parquet for analytics" pattern

A canonical big-data ETL pipeline uses **both** formats:

| ETL Stage | Format | Why |
|---|---|---|
| **Ingestion** (streaming + logs) | Avro | Efficient row-by-row writes, schema travels with data |
| **Intermediate processing** | Avro | Schema can evolve as the pipeline transforms data |
| **Final storage** (analytics + BI) | Parquet | Fast columnar queries, smaller files, better compression |

```
    Kafka  ──▶ Avro files in S3 ──▶  Spark transforms  ──▶ Parquet in data lake
   (raw)        (raw zone)              (cleansing)         (curated zone)
```

This is the "**raw / staged / curated**" data-lake pattern that almost every modern company uses.

### Spark code (the practical bit)

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("Example").getOrCreate()

# Read Avro
df = spark.read.format("avro").load("data.avro")

# Write Parquet
df.write.mode("overwrite").parquet("output.parquet")

# Read Parquet
df2 = spark.read.parquet("output.parquet")
```

### Hive / Presto external tables

```sql
CREATE EXTERNAL TABLE avro_table
STORED AS AVRO
LOCATION 's3://my-data-bucket/avro/';

CREATE EXTERNAL TABLE parquet_table
STORED AS PARQUET
LOCATION 's3://my-data-bucket/parquet/';
```

### Cloud-platform usage

| Cloud | Avro (ingestion) | Parquet (analytics) |
|---|---|---|
| **AWS** | Glue ETL | Athena, Redshift Spectrum |
| **GCP** | Dataflow ingestion | BigQuery |
| **Azure** | Data Factory | Synapse Analytics, Databricks |

---

# PART C — SERIALIZATION & SPARK PERSISTENCE

## 18. What is data serialization?

> **Serialization** = converting an object / data structure in memory into a **byte stream** that can be (a) sent over a network, (b) stored on disk, or (c) persisted in a database.
>
> **Deserialization** = the reverse — reconstructing the original object from those bytes.

```
in-memory object  ──serialize──▶  bytes  ──deserialize──▶  in-memory object
```

You need this any time data leaves a single JVM:
- Writing to disk.
- Sending across the network (executor → executor, driver → executor).
- Caching on another machine.

### The cost

Serialization isn't free — it consumes **CPU and bandwidth**, especially at large data sizes. A bad serializer can make your Spark job 5× slower.

---

## 19. Why serialization matters in Big Data Analytics

In big data, you constantly:
- Move data between Spark executors during a shuffle.
- Cache intermediate RDDs on remote nodes.
- Write checkpoints to HDFS.

**Every one of those involves serialize → transfer → deserialize.** A more compact format means smaller files and less network traffic — *much* faster jobs.

That's also why Avro exists — it's a serialization format optimized for big data exchange, beating XML/JSON because:
- **Binary** (smaller).
- **Schema-aware** (no field names repeated in every record).
- **Compact** (variable-length encoding for ints).

### Spark's two serializers (well-known supplementary fact, not from the slides)

| Serializer | Pros | Cons |
|---|---|---|
| **Java serialization** *(default)* | Works for any `Serializable` class. | Slow + bloated. |
| **Kryo** | 10× smaller, ~10× faster. | Need to register custom classes. |

**Almost every production Spark cluster uses Kryo:**

```scala
val conf = new SparkConf().set("spark.serializer",
  "org.apache.spark.serializer.KryoSerializer")
```

---

## 20. Distributed File System interfaces (recap)

A distributed file system exposes its data through standard interfaces:

- **File System API** — `read`, `write`, `mkdir`, `rm`.
- **NFS Protocol** — access remote FS as if local.
- **SMB / CIFS Protocol** — Windows file sharing.
- **Object Storage Interface** — S3, GCS — files become "objects" accessed by HTTP.
- **DFS Protocol** — unified namespace across many file systems.

Spark plugs into all of these via Hadoop's `FileSystem` API.

## 21. Data ingestion — definition

> **Data ingest** = bringing data into a processing or storage system for analysis.
>
> Steps: **acquire → extract → transform → load.**

The "T" is where Spark does its job; ingestion tools (Kafka, Flume, Sqoop) feed it.

---

## 22. Spark Storage Levels & Cache Persistence — *the* exam topic

This is the most frequently examined Spark detail in your mid-sem (Q1 in the paper).

### 22.1 The problem

Recall: an RDD is *lazy* — every action recomputes from the source. If your code does:

```scala
val r = spark.textFile("huge").filter(...).map(...)
r.count()        // reads + filters + maps the entire file
r.first()        // reads + filters + maps the entire file AGAIN
r.collect()      // reads + filters + maps the entire file AGAIN
```

That's three full passes over a TB of data. Wasteful.

### 22.2 The fix: cache or persist

Both `cache()` and `persist()` tell Spark "**keep this RDD in memory after the first computation; reuse for later actions.**"

```scala
val r = spark.textFile("huge").filter(...).map(...).cache()
r.count()        // reads + filters + maps + STORES IN RAM
r.first()        // reads from RAM
r.collect()      // reads from RAM
```

When you persist, **each node stores its partitions in its own RAM**, and reuses them for subsequent actions on that RDD.

**Spark's persisted data is fault-tolerant** — if any partition is lost, Spark recomputes it using the lineage transformations.

### 22.3 cache() vs persist() — *the* distinction

```
cache()    ≡   persist(StorageLevel.MEMORY_ONLY)
persist(L) ≡   persist using user-defined storage level L
```

`cache()` is just shorthand for "memory only." `persist()` lets you choose **where** and **how** the data is stored.

### 22.4 The Storage Levels — what to choose

Storage = three orthogonal questions:

1. **Where?** — RAM (memory), disk, both, or off-heap?
2. **How?** — as Java objects, or serialized bytes (more compact)?
3. **Replication?** — keep one copy or two for safety?

Combining these gives Spark's storage levels:

| Level | RAM | Disk | Serialized | Replicated | Use when |
|---|---|---|---|---|---|
| **MEMORY_ONLY** *(default of `cache()`)* | ✅ | ❌ | ❌ (Java objects) | 1× | RDD fits in RAM, fastest. |
| **MEMORY_ONLY_SER** | ✅ | ❌ | ✅ | 1× | Fits if compressed, you're CPU-tolerant. |
| **MEMORY_AND_DISK** | ✅ + spill | ✅ | ❌ | 1× | Doesn't fully fit; spill the rest to disk. |
| **MEMORY_AND_DISK_SER** | ✅ + spill | ✅ | ✅ | 1× | Same, with smaller in-memory footprint. |
| **DISK_ONLY** | ❌ | ✅ | ✅ | 1× | Too big for RAM at all. |
| **MEMORY_ONLY_2 / MEMORY_AND_DISK_2** | ✅ | (✅) | ❌ | **2×** | Want fault-tolerant cache (avoid recompute on failure). |
| **OFF_HEAP** | (off-heap) | ❌ | ✅ | 1× | Avoid JVM garbage collection pauses. |

### 22.5 Three categories the slides emphasize

| Storage type | What it gives you |
|---|---|
| **Memory storage** | Fastest access — perfect for frequently used datasets. |
| **Disk storage** | Fault-tolerant, suitable for very large datasets that don't fit in RAM. |
| **Off-Heap storage** | Stores data outside the JVM heap, **bypassing the garbage collector** so GC pauses don't slow your job. |

### 22.6 Advantages of caching/persistence

1. **Cost efficient** — Spark computations are expensive; reusing them saves money.
2. **Time efficient** — repeat computations are skipped → faster jobs.
3. **Execution time** — saves wall-clock time per job → cluster fits more jobs per hour.

### 22.7 Syntax (quick reference)

```python
# PySpark
rdd.cache()                              # MEMORY_ONLY shortcut
rdd.persist(StorageLevel.MEMORY_AND_DISK)
rdd.unpersist()                          # remove from cache when done

df.cache()                               # DataFrames support both too
df.persist(StorageLevel.MEMORY_AND_DISK_SER)
```

Internally `cache()` calls `persist()` which calls `sparkSession.sharedState.cacheManager.cacheQuery` — the cacheManager remembers what's cached and reuses it.

### 22.8 Monitoring cache persistence

Two tools:

- **Spark UI** — at `http://<driver>:4040`, the **Storage** tab shows every cached RDD/DataFrame, the storage level used, the size, and the % cached.
- **Metrics tracking** — track **cache hit rates, storage usage, eviction events**. Crucial for tuning.

### 22.9 Best practices for cache persistence

1. **Right data selection** — don't cache everything. Cache only RDDs/DataFrames you'll reuse ≥ 2 times. Caching once-used data wastes RAM.
2. **Periodic cache clearing** — call `unpersist()` when you're done. Otherwise stale data hogs RAM and other jobs evict useful caches.
3. **Eviction monitoring** — when RAM is full, Spark evicts cached data using LRU. Watch the Storage tab to ensure your important caches aren't getting evicted.

### 22.10 The decision tree (my supplementary recommendation)

```
Does the RDD fit in RAM?
├── Yes  → MEMORY_ONLY
│            (or MEMORY_ONLY_SER if RAM is tight)
├── Almost → MEMORY_AND_DISK_SER
└── No   → DISK_ONLY

Need fault-tolerant cache?
└── Append _2 to any level (e.g., MEMORY_AND_DISK_2)

Long GC pauses hurting you?
└── OFF_HEAP
```

---

## 23. AVRO and file-based data structures (recap from §14, deeper)

Apache Avro provides:

- **Compact binary format** for fast serialization.
- **Schema language** (JSON-defined) for data structure description.
- Built specifically for big data + Hadoop.

**Why Avro beats XML/JSON:**

| | XML/JSON | Avro |
|---|---|---|
| Encoding | Text | Binary |
| Size | Large (verbose tags / keys per record) | Small (schema once, data tightly packed) |
| Parsing speed | Slow | Fast |
| Schema | External or implicit | Embedded with data |
| Schema evolution | Manual | Built-in |

> **Why we covered Avro twice.** Avro is both a *file format* (Part B) and a *serialization framework* (Part C). It plays both roles.

---

## 24. Conclusion / Key Takeaways

- **Spark storage levels** and **cache persistence** are essential to optimizing Spark performance.
- Choose the right storage level based on your data size and access pattern.
- Carefully manage caching: don't cache everything, unpersist when done, monitor evictions.

When tuned well, Spark delivers the 10–100× speedups it claims. When tuned badly, you get OOM errors and worse performance than MapReduce. Caching is the single biggest knob.

---

# PART D — CHEAT SHEET (rapid-fire for the exam)

## 25.1 One-line definitions

- **Spark** — fast, general-purpose, in-memory engine for large-scale data processing.
- **RDD** — Resilient Distributed Dataset; immutable, partitioned, lineage-tracked.
- **DataFrame** — RDD with named, typed columns + Catalyst optimizer.
- **Transformation** — produces a new RDD (lazy).
- **Action** — returns a value or saves output (triggers execution).
- **Narrow transformation** — no shuffle (`map`, `filter`).
- **Wide transformation** — shuffle (`groupByKey`, `reduceByKey`, `join`).
- **DAG** — directed acyclic graph of operations Spark builds before executing.
- **Job** — triggered by one Action.
- **Stage** — bounded by wide transformations.
- **Task** — one stage applied to one partition; smallest execution unit.
- **Driver** — runs your `main()`, builds DAG, schedules.
- **Executor** — JVM that runs tasks on a worker.
- **Cluster Manager** — allocates resources (YARN / Mesos / Standalone / K8s).
- **DStream** — sequence of RDDs (one per micro-batch in Spark Streaming).
- **Avro** — row-based, schema-evolving binary format. Best for ingestion/streaming.
- **Parquet** — columnar binary format. Best for analytics/data warehouse.
- **Serialization** — object → byte stream.
- **Cache** — `persist(MEMORY_ONLY)`. Default cache level.
- **Persist** — store an RDD in user-chosen storage level.
- **Storage level** — `MEMORY_ONLY`, `MEMORY_AND_DISK`, `DISK_ONLY`, `OFF_HEAP`, `..._SER`, `..._2`.

## 25.2 Numbers worth knowing

- Spark is **10–100×** faster than MapReduce.
- Hadoop apps spend **>90% of time** on HDFS I/O.
- Streaming batch sizes: as low as **0.5 sec**, latency ~ **1 sec**.
- Default replication for `_2` storage levels: **2** copies.
- Default Spark serializer: **Java**. Production: **Kryo** (~10× faster).
- Default `cache()` level: **MEMORY_ONLY**.

## 25.3 Likely exam Q&A

| Q | A |
|---|---|
| What is Spark? | An integrated, in-memory, general-purpose engine for large-scale data processing. |
| Spark vs Hadoop? | Spark replaces *MapReduce* (not HDFS), keeps data in RAM, supports iterative + streaming + interactive. |
| What is an RDD? | An immutable, partitioned, fault-tolerant distributed collection of records. |
| How does Spark recover from failure? | Recompute lost partitions using the RDD's lineage. |
| Transformations vs actions? | Transformations are lazy and return new RDDs; actions trigger execution and return results. |
| Narrow vs wide transformation? | Narrow stays in one partition (`map`, `filter`); wide shuffles across partitions (`groupByKey`, `reduceByKey`). |
| What is a DAG in Spark? | The directed acyclic graph of operations Spark builds from your transformations before executing. |
| Job vs stage vs task? | Job = one action. Stage = work between two shuffles. Task = stage on one partition. |
| Driver vs executor? | Driver runs `main()` and schedules; executors are JVMs that run tasks on workers. |
| Repartition vs coalesce? | Repartition = full shuffle to grow/balance; coalesce = no shuffle, used to shrink. |
| What is a partition? | A chunk of an RDD/DataFrame that lives on one machine; the unit of parallelism. |
| What is a DStream? | A sequence of RDDs representing a continuous stream of data, one per micro-batch. |
| Avro vs Parquet — which for streaming? | Avro (row-based, schema-evolving). |
| Avro vs Parquet — which for analytics? | Parquet (columnar, compressed, column-pruning). |
| Schema evolution — which is better? | Avro (schema travels with data). |
| Why is Parquet faster for analytics? | Columnar layout + advanced compression (dictionary, RLE, bit-packing) + column pruning. |
| What is serialization? | Converting an in-memory object to a byte stream for transfer/storage. |
| Why serialization matters in Spark? | Every shuffle/cache/network transfer serializes data; bad serialization = slow job. |
| Cache vs persist? | `cache()` ≡ `persist(MEMORY_ONLY)`. `persist(L)` lets you choose any storage level. |
| Default cache level? | MEMORY_ONLY. |
| Why use OFF_HEAP? | To avoid JVM garbage-collection pauses. |
| Why use `_2` levels? | Replicated cache — node failure doesn't force recomputation. |
| When NOT to cache? | When data is used only once. |
| What does `unpersist()` do? | Removes a cached RDD/DataFrame from memory. |

## 25.4 The mental picture

```
         Driver (your code)
            │
            ▼ (lazy: builds DAG)
  ┌──────────────────────┐
  │      DAG of RDDs     │
  └──────────┬───────────┘
             │ Action triggers execution
             ▼
   Cluster Manager allocates Executors
             │
   ┌─────────┴──────────┐
   ▼                    ▼
 Executor          Executor
 ┌──────┐          ┌──────┐
 │Task  │          │Task  │   ← one task per partition
 │Cache │          │Cache │   ← cached RDDs live here in RAM
 └──┬───┘          └──┬───┘
    │                 │
    ▼                 ▼
   HDFS   /   S3   /   Parquet   /   Avro    ← storage
```

Spark = compute layer (RAM-first). Storage = your choice (Avro to ingest, Parquet to analyze, HDFS/S3 to keep). Caching = the knob that decides what stays in RAM between actions.

If you can re-draw this and explain how `cache()` makes a 30-iteration ML job 10× faster, **you have Unit 4**.

---

*Made for: rajnikant@9series.com — BDA exam prep, PDEU.*
*Sources: Unit-4.1.pdf (Spark, 72 slides), Unit-4.2.pdf (Avro vs Parquet, datacamp article), Unit-4.3.pdf (Serialization & Spark Persist, 23 slides), with Kryo serializer and storage-level decision tree added as standard supplementary knowledge so you can reason about real Spark, not just the slide highlights.*
