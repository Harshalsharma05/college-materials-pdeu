# Unit 1 — Big Data Foundations: From "Why" to "How"

> **How to read this file.** Don't memorize. Each concept has three parts: (1) **why it exists** (what pain it removes), (2) **the intuition** (a picture or analogy), (3) **the mechanical detail** (what to say in the exam). If you understand 1 + 2, you can derive 3 yourself. Skim once end-to-end, then come back and lock in the cheat sheet at the bottom.

---

## 0. The big picture in one paragraph

Computers used to be fed data slowly, by people typing into forms — kilobytes a day. Now sensors, phones, websites, satellites, and 8 billion humans all dump data simultaneously — terabytes per second. Old databases (Oracle, MySQL, Postgres) were built for the old world: one big server, structured rows, careful slow writes. They literally cannot keep up — not "are slow", *cannot*. So we needed a new philosophy:

1. **Don't put all data on one machine** → split it across thousands (HDFS).
2. **Don't move data to the program** → move the program to the data (MapReduce).
3. **Assume hardware will fail** → make software resilient (replication + heartbeats).

That's all of Unit 1. Everything below is just unpacking those three ideas.

---

## 1. What is Big Data?

### 1.1 The problem (why the term exists)

A traditional database can comfortably handle a few hundred GB on one server. Once you go past that — or once data arrives faster than the disk can swallow it — every assumption (indexes fit in RAM, joins are cheap, schema is fixed) breaks. **"Big Data" is the name we give data that broke the old assumptions.**

### 1.2 Three definitions to know

- **Gartner (the famous one):** *"Big data is high-volume, high-velocity, and high-variety information assets that demand cost-effective, innovative forms of information processing for enhanced insight and decision making."*
- **Wikipedia / textbook:** Datasets so large and complex that traditional tools cannot manage them.
- **Practical:** Data that is too **big**, moves too **fast**, or doesn't fit the **structure** of your database.

> **Intuition.** If you can `SELECT * FROM table WHERE …` on a single MySQL server and get an answer in under a minute, it's not Big Data. The moment you have to think about *splitting the work*, it is.

### 1.3 Stat that frames the problem

> All data created from the dawn of humanity until **2003 ≈ 5 billion GB**. By **2011** we created that much **every 2 days**. By **2013** we created that much **every 10 minutes**. The line has only steepened since.

90%+ of this data is **unstructured** (videos, tweets, logs, images) — exactly what relational databases are worst at.

### 1.4 The Life Cycle of Big Data (memorize the order)

`Generate → Gather → Store → Organize → Analyze → Visualize`

- **Generate** — sensors, clicks, transactions create raw data.
- **Gather** — collect/ingest into a system (Kafka, Flume, Sqoop).
- **Store** — keep it reliably (HDFS, S3).
- **Organize** — structure it for queries (partitions, schemas, Parquet).
- **Analyze** — run computations (MapReduce, Spark, SQL on Hadoop).
- **Visualize** — turn results into something a human can act on (Tableau, dashboards).

> Every Big Data tool you'll meet sits at one of these six stops. When you see a new tool, ask "which stage?" and you'll instantly know what it does.

---

## 2. The Vs of Big Data — the *defining* properties

This is the most-asked exam question. Originally **3 Vs** (Gartner), then **4** (adding Veracity), now often **5 Vs** (adding Value). Some books push it to 7 (Validity, Volatility). Know all of them, but understand the first 4 deeply.

### 2.1 Volume — *Data at Rest*

**The "how much" V.** The amount of data is doubling every **12–18 months**. Numbers worth knowing because exam questions love unit conversions:

| Unit | Size | Intuition (if 1 GB = 1 hour of work) |
|---|---|---|
| 1 KB | Kilobyte | — |
| 1 MB | Megabyte | — |
| 1 GB | Gigabyte | 1 hour |
| 1 TB | 1024 GB | 1024 hrs ≈ **102 days** |
| 1 PB | 1024 TB | ≈ **286 years > 1 lifetime** |
| 1 EB | 1024 PB ≈ 1 million TB | ≈ **293,000 years** |
| 1 ZB | 1024 EB | — |
| 1 YB | 1024 ZB | — |

> **Why this matters.** Petabyte-scale data is *fundamentally different* from terabyte-scale, not just bigger. You can't fit it on one disk, you can't even fit its *index* on one disk. That's why we need a distributed file system.

**Examples of volume sources:** 12+ TB of tweets/day, 25+ TB of Google logs/day, 4.6 billion camera phones, 30 billion RFID tags, 76M+ smart meters.

### 2.2 Velocity — *Data in Motion*

**The "how fast" V.** Old data was a *drop of water*; Big Data is a *flowing river*. Two things matter:

1. Data is generated continuously and at speed.
2. **Processing must be faster than generation** — otherwise the queue grows forever and decisions arrive too late.

> **Intuition.** A late decision is a missed opportunity. If a fraud-detection system flags a stolen card 5 minutes after the purchase, the thief is already gone. Velocity is why we have *streaming* (Kafka, Spark Streaming, Flink) — you analyze data as it flies past, often without ever storing it in a traditional database.

**Velocity examples:**
- **E-promotions** — push a coupon based on your *current* GPS location and recent purchases.
- **Healthcare monitoring** — sensors on the body must alarm immediately on abnormal readings.
- **Fraud prevention** — block the transaction *while* it is happening.
- **Marketing in-flight** — adjust an ad campaign based on engagement in the last 30 minutes.

### 2.3 Variety — *Data in Many Forms*

**The "what shape" V.** Old data was rows in a table. Now data comes as:

- **Relational** — tables, transactions, legacy DBs.
- **Text** — web pages, documents.
- **Semi-structured** — XML, JSON.
- **Graph** — social networks, RDF/Semantic Web.
- **Streaming** — you can scan once, no second look.
- **Multimedia** — audio, video, images.
- **Geo** — GPS coordinates, maps.

Three sources by communication type:

1. **Human-to-human** — chats, social posts.
2. **Human-to-machine** — clicks, search queries, payments.
3. **Machine-to-machine** — sensor readings, server logs, RFID.

> **Why this is hard.** A single application (say, Uber) generates GPS, payment records, ratings, photos, support chats — all in different formats, all needing to be joined to answer "is this driver fraudulent?". Variety is what forces us to use **schema-on-read** systems (HDFS, NoSQL) instead of **schema-on-write** ones (relational).

### 2.4 Veracity — *Data in Doubt*

**The "is it true?" V.** Big data is messy. Sources of poor quality:

- **Technical errors** — malfunctioning sensors, dropped network packets.
- **Human errors** — typos, abbreviations ("u" → you, "thr" → there, "teh" → the), spelling mistakes in tweets.
- **Authority** — `whitehouse.gov` is more reliable than a random Wikipedia edit.
- **Urgency tradeoff** — sometimes you transmit the *best available* data right now; reconciling it with the corrected version later is messy.
- **Malicious intent** — disinformation, fake reviews, security attacks.

> **Counterintuition: volume rescues veracity.** A single tweet might be unreliable, but if you analyze a million tweets the noise averages out and the signal emerges. **More data + simpler model often beats less data + complex model.**

### 2.5 Value — *the V that justifies the project*

If processing 100 PB of clicks doesn't help you sell more, you wasted money. Value is the *output*, not a property of the data. Modern frameworks add this V to remind you: **getting insight is the only point.**

### 2.6 Bonus Vs (only if asked)

- **Validity** — is the data correct *for the intended use*?
- **Volatility** — how long is the data useful (a stock price is valuable for seconds; medical records for decades)?
- **Variability** — does the meaning change over time/context (the word "Apple" in 1990 vs 2010)?

### 2.7 Mental model: 4 Vs in one line

| V | Tagline | Worry |
|---|---|---|
| Volume | Data at Rest | Will it fit anywhere? |
| Velocity | Data in Motion | Can I keep up? |
| Variety | Data in Many Forms | Can I parse all of it? |
| Veracity | Data in Doubt | Can I trust it? |

---

## 3. Types of Data Analytics

There are **four** types, organized along a *time arrow* (past → future) and a *complexity ladder* (easier → harder).

| Type | Question it answers | When | Example |
|---|---|---|---|
| **Descriptive** | "What happened?" | Past | Monthly sales report, dashboards. (Business intelligence + data mining.) |
| **Diagnostic** | "Why did it happen?" | Past | Drilling down to find that sales dropped because a competitor opened nearby. |
| **Predictive** | "What will happen?" | Future | Forecasting next quarter's revenue using regression / ML. |
| **Prescriptive** | "How do we make it happen?" / "What should we do?" | Future + action | Recommending price changes that maximize profit; route optimization. |

> **Intuition for the ladder.** Descriptive is just counting. Diagnostic adds causality. Predictive adds models. Prescriptive adds decision logic. Each step is harder, more valuable, and requires more data.

**Driver chart (very common exam diagram):** as **complexity** rises, **business value** rises. *Business Intelligence* (low complexity, ad-hoc queries on small structured data) is the cheap floor; *Predictive Analytics + Data Mining* (real-time, all sources, very large) is the expensive ceiling. Companies that don't climb the ladder fall behind.

---

## 4. Big Data Technology Categories

### 4.1 Historical timeline (to remember the *why*)

```
1968 → Hierarchical DB
1970 → Relational DB         ─┐
1983 → OLAP / Data Warehouse  │  Data at rest, retrospective analysis
1990 → Continued OLAP growth  │
2000 → Streaming begins      ─┤  Data in motion
2010 → RTAP (Real-Time        │  Real-time analytical processing
        Analytic Processing) ─┘
```

**Three abbreviations you must know:**

- **OLTP** — *Online Transaction Processing*. Lots of small fast writes/reads. Banks, e-commerce. Backed by traditional **DBMS**.
- **OLAP** — *Online Analytical Processing*. Big aggregate queries on historical data. Backed by **data warehouses**.
- **RTAP** — *Real-Time Analytic Processing*. Analyze events as they happen. Backed by Big Data architectures (Spark Streaming, Kafka, Flink).

### 4.2 Operational vs Analytical Big Data systems

Two complementary classes — they are **deployed together**, not as substitutes.

|  | **Operational** | **Analytical** |
|---|---|---|
| **Latency** | 1 ms – 100 ms | 1 min – 100 min |
| **Concurrency** | 1,000 – 100,000 users | 1 – 10 |
| **Access** | Reads + Writes | Reads only |
| **Queries** | Selective (one row) | Unselective (many rows) |
| **Scope** | Operational (today) | Retrospective (history) |
| **End user** | Customer / app | Data scientist |
| **Tech** | NoSQL (MongoDB, Cassandra) | MapReduce, MPP databases |

> **Intuition.** When you tap "Buy" on Amazon, that's *operational* — needs millisecond response, one user, one row. When Amazon's analyst asks "what was every shoe purchase last quarter, by region?", that's *analytical* — minutes are fine, scans billions of rows, one user.

### 4.3 The "Big Data: The Moving Parts" stack

Three concentric stages turn raw bytes into business outcomes:

1. **Fast Data** — ingestion + storage layer (Hadoop, Vertica, MapReduce, Esper, kdb, Greenplum, Netezza, Teradata, ETL).
2. **Big Analytics** — processing layer (Hive, SciPy, Mahout, MATLAB, R, SPSS, AMPL, SAS).
3. **Deep Insight** — outcomes (unsupervised learning, sentiment analysis, predictive modeling, network analysis, simulation, BI).

→ feeding **Business Objectives** (services, R&D, decisions, supply chain).

You don't need to memorize each name; just know the **layers and what they do.**

### 4.4 The model of generating/consuming data has changed

- **Old model** — a few companies (newspapers, TV) generate, everyone else consumes.
- **New model** — *everyone* generates AND *everyone* consumes (social media, IoT, smartphones).

This shift is *the* reason Big Data exists.

---

## 5. Big Data Challenges

### 5.1 Size matters

Storing and processing PB scales is fundamentally different from GB scales (revisit the table in §2.1). When the unit changes, the architecture must too.

### 5.2 Vertical vs Horizontal Scaling

| | **Vertical (Scale Up)** | **Horizontal (Scale Out)** |
|---|---|---|
| **What** | Buy a bigger machine — more CPU, RAM, disk on one box. | Buy more machines — add cheap nodes to a cluster. |
| **Limit** | Hardware ceiling. The biggest server money can buy. | Practically unlimited; just add nodes. |
| **Cost curve** | Exponential — top-of-line servers cost 10× a normal one for 2× perf. | Linear — each commodity box costs roughly the same. |
| **Failure** | One machine fails → everything stops. | One node fails → others carry on. |
| **Used by** | Traditional RDBMS. | Hadoop, Cassandra, modern Big Data. |

> **The mental shift Hadoop made:** instead of buying *one $1M server*, buy *1000 × $1K commodity boxes*. Same money, more power, and failure is no longer catastrophic.

### 5.3 Storing huge files is hard — three requirements

1. **Efficient access** — finding any byte quickly across PBs.
2. **Effective space utilization** — don't waste disk, but leave headroom.
3. **Redundancy / failsafe** — disks die.

> **Failure math (classic exam question).** Probability one disk fails per year ≈ 1%. In a datacenter with **10³ = 1000 disks**, the probability that *at least one* fails is approximately `1 − (0.99)^1000 ≈ 99.996%`. So **at scale, failure is the rule, not the exception.**

### 5.4 The "What we need" checklist

To survive at scale, the system must:

- **Handle failure.** One computer fails ≈ once per 1000 days. **1000 computers fail ≈ once per day** — so failure handling must be automatic.
- **Process petabytes in parallel.** One HDD reads at ~100 MB/s. **1000 HDDs read at 100 GB/s** — only by parallelism do PBs become tractable.
- **Scale easily.** Adding a node should give a roughly proportional boost; removing one shouldn't break anything.

### 5.5 Distributed processing is non-trivial

When you split work across many workers, you face:

- How do you **assign tasks** efficiently?
- What happens when a **task fails** mid-flight?
- How do workers **exchange results**?
- How do you **synchronize** them?

Answering these is exactly what Hadoop/MapReduce and friends were built to do — so you don't have to.

---

## 6. The Philosophy: Divide and Conquer

```
              [Work]
                │
       ┌────────┼────────┐
       ▼        ▼        ▼
      W₁       W₂       W₃     ← Divide
       │        │        │
   [worker] [worker] [worker]  ← Process locally
       │        │        │
      r₁       r₂       r₃
       └────────┼────────┘
                ▼
            [Result]            ← Combine
```

Two simple steps:

1. **Divide** the big job into independent pieces.
2. **Combine** the partial results into a final answer.

This is the *only idea* behind MapReduce. Map = divide and process; Reduce = combine.

> **Intuition.** Counting votes in an election. Each polling booth (worker) counts its own ballots independently. Then a central office (reducer) sums up the totals. You don't ship every ballot to one room — you ship *summaries*.

---

## 7. Hadoop: One Popular Solution

### 7.1 What Hadoop is (the textbook line)

> A framework that allows **distributed processing of large datasets** across **clusters of computers** using **simple programming models**. Designed to **scale up from a single server to thousands of machines**, each offering local computation and storage. Designed to **detect and handle failures at the application layer**, delivering a highly-available service on top of a cluster of computers, each of which may be prone to failure.

Three takeaways: (a) distributed; (b) scales horizontally; (c) failure is handled in software, not hardware.

### 7.2 The four core components

| Component | Role |
|---|---|
| **HDFS** (Hadoop Distributed File System) | Storage layer — stores files across many machines. |
| **MapReduce** | Processing layer — runs jobs in parallel on the stored data. |
| **YARN** (Yet Another Resource Negotiator) | Resource manager — decides who runs what, where. |
| **Hadoop Common** | Shared utilities and Java libraries that the others depend on. |

### 7.3 The Hadoop Stack (a layered picture)

```
┌──────┬─────┬──────┬──────────┐
│HBase │ Pig │ Hive │ Cascading│  ← higher-level languages / DBs
│(NoSQL)│(DataFlow)│(SQL)│(Java)│
├──────┴─────┴──────┴──────────┤
│        MapReduce            │  ← Computation
├─────────────────────────────┤
│           HDFS              │  ← Storage
└─────────────────────────────┘
```

### 7.4 The full Hadoop ecosystem (4 layers)

```
Data Management:   Oozie  Chukwa  Flume  Zookeeper
Data Access:       Hive  Pig  Mahout  Avro  Sqoop
Data Processing:   MapReduce      YARN
Data Storage:      HDFS           HBase
```

A few one-liners (you'll learn details later):

- **HDFS** — distributed file system.
- **YARN** — resource scheduler.
- **MapReduce** — programming-based data processing.
- **Pig, Hive** — query-based processing (Pig = data-flow scripts; Hive = SQL).
- **HBase** — NoSQL columnar database on HDFS.
- **Mahout, Spark MLLib** — ML libraries.
- **Solr, Lucene** — search & index.
- **Zookeeper** — cluster coordination service.
- **Oozie** — workflow / job scheduling.
- **Flume / Sqoop / Chukwa** — ingest data into Hadoop.
- **Avro** — data serialization.

### 7.5 Brief history

- **2002** — Doug Cutting & Mike Cafarella start **Apache Nutch**, an open-source web crawler aiming for 1B pages. Hardware estimate: ~$500K + ~$30K/month.
- **2003** — Google publishes the **GFS** (Google File System) paper.
- **2004** — Google publishes the **MapReduce** paper.
- **2006** — Cutting joins **Yahoo!** and brings Nutch with him.
- **2007** — Yahoo runs Hadoop on a 1000-node cluster.
- **2008** — Hadoop becomes a top-level Apache project; ASF tests on a 4000-node cluster.
- **2009** — Hadoop sorts **1 PB in <17 hours**.

> **Why care about history.** Hadoop = open-source GFS + open-source MapReduce. If you ever forget what HDFS is, remember "open-source Google File System."

### 7.6 Hadoop: Myth vs Truth

| Myth | Truth |
|---|---|
| HDFS is a database. | HDFS is a **distributed file system**, not a database. |
| Hadoop replaces the data warehouse. | It **complements** it — different jobs, different tools. |
| Hadoop is a single product. | It's an **ecosystem**; HDFS + MapReduce are the core. |
| Hadoop only handles unstructured / web data. | It enables **many** kinds of analytics, structured included. |

### 7.7 What programmers no longer need to worry about

Once you're inside Hadoop, you don't think about:

- Where any file actually sits.
- How to recover from failures or lost data.
- How to split the computation across nodes.
- How to write programs that scale.

The framework hides it. You just supply a Map function and a Reduce function — same code on 1 node or 10,000.

### 7.8 The 5 Motivation Problems → HDFS answers (very examable)

| Problem | HDFS Answer |
|---|---|
| 1. Data too big for one machine. | **Store on multiple machines.** |
| 2. High-end machines are expensive. | **Run on commodity hardware.** |
| 3. Commodity hardware fails. | **Software is intelligent enough to handle failure.** |
| 4. What if a storing machine fails? | **Replicate the data.** |
| 5. How do distributed machines stay coordinated? | **Master–Slave architecture.** |

### 7.9 Real-world example — *The New York Times*

- **Goal:** Put the entire archive (11 million articles back to 1851) online.
- **Task:** Convert **4 TB of TIFF images → PDF**.
- **Solution:** Amazon **EC2 + S3** with Hadoop-style processing.
- **Time:** **< 24 hours.**
- **Cost:** **$240.**

Compare to renting/owning a server farm for weeks at thousands of dollars. *That* is the economic case for Big Data tools.

---

## 8. HDFS — the Storage Engine

### 8.1 What HDFS is

A file system **specifically designed to store huge datasets on commodity hardware**, with reliable streaming reads. It's the **open-source clone of Google's GFS**. Key trait: **WORM** — *Write Once, Read Many* — files are not edited in place; you append or replace.

### 8.2 Architecture: Master–Slave

```
                ┌──────────────┐
                │ Active       │   (Master)
                │ NameNode     │
                └──────┬───────┘
        ┌──────────────┼──────────────┐
   Secondary NN   Standby NN    (Both helpers, see §8.5)

   ┌─────────┐  ┌─────────┐  ┌─────────┐
   │DataNode │  │DataNode │  │DataNode │ … (Slaves)
   └─────────┘  └─────────┘  └─────────┘
```

The cluster is organized as **Racks** (a physical group of nodes) connected via a **Switch** to other racks; the whole thing is the **Cluster**.

### 8.3 NameNode — the *master / brain*

- Manages the **file-system namespace** (the directory tree, file names, permissions).
- Stores **metadata only** — never the actual file contents.
- Maintains the **mapping**: file → blocks → DataNodes.
- Gives clients block locations on request.
- Issues commands to DataNodes via heartbeat replies.

**Two critical files on the NameNode's local disk:**

| File | Purpose |
|---|---|
| **FsImage** | Snapshot of the entire namespace (everything since the beginning). |
| **EditLog** | Append-only log of recent changes since the last FsImage. |

> **Intuition.** FsImage is your full backup; EditLog is the diff since the backup. To recover, replay EditLog over FsImage. This separation is exactly how databases handle crash recovery — write-ahead logs.

### 8.4 DataNode — the *slave / workhorse*

- Stores the **actual file blocks** on its local disk.
- Serves **read/write** requests from clients.
- Performs **block creation, deletion, replication** on NameNode's command.
- A cluster has **1 to 500+** DataNodes — more nodes = more capacity.

**Two regular reports a DataNode sends to the NameNode:**

- **Heartbeat** — "I'm alive." (every few seconds, default 3s)
- **Block report** — "Here is the list of blocks I currently host." (periodically)

If the NameNode misses heartbeats for ~10 minutes, it marks that DataNode dead and re-replicates its blocks elsewhere.

### 8.5 Secondary NameNode and Standby NameNode (don't confuse!)

| Node | What it does | Is it a backup? |
|---|---|---|
| **Secondary NameNode** | Periodically merges EditLog into FsImage so the EditLog doesn't grow forever. Sends the merged FsImage back. **Housekeeping**, not failover. | **No.** |
| **Standby NameNode** | A real hot copy. Takes over if the active NameNode dies. (Hadoop 2+ HA.) | **Yes.** |

> **Common exam trap.** If asked "is the Secondary NameNode a backup of the NameNode?" — *no*, it's a checkpoint helper. The Standby NameNode is the backup.

### 8.6 The Block abstraction — *why blocks, not files?*

HDFS chops every file into fixed-size **blocks** (default **128 MB**, sometimes **64 MB** in old clusters; can be **256 MB**). A 1 GB file becomes ~8 blocks of 128 MB.

Why blocks?

1. **A file can be larger than any single disk** — by splitting into blocks, you can store a 100 TB file on 1 TB disks.
2. **Fixed-size units are easy to manage and replicate.**
3. **Fine-grained load balancing** — different blocks of the same file can be served by different DataNodes in parallel.
4. **Optimized transfer** — large blocks amortize the seek cost over more bytes.
5. **Fits big files into small disks; less wasted space.**

> **Intuition.** Splitting a movie into 30-minute episodes lets multiple friends each watch a different episode at the same time — and if one DVD breaks, you only lose 30 minutes, not the whole movie.

### 8.7 Replication — *3 copies by default*

Every block is replicated to **3 DataNodes** (configurable). Default placement when writing a block:

1. **First replica** → on the same node as the writer/client (or a random node in client's rack if client isn't a DataNode). Cheapest write.
2. **Second replica** → on a *different rack*. Survives a whole-rack failure.
3. **Third replica** → on the *same remote rack* as the second, but a *different node*. Avoids inter-rack traffic for the third copy.

**Rule of thumb:** at most 2 replicas on the same rack. Extras go on random nodes.

> **Why this strategy?** It's a sweet spot between **reliability** (no two copies on one rack so fire/switch failure doesn't kill all replicas) and **bandwidth** (only one inter-rack hop during write).

**Replication-strategy tradeoff table:**

| Strategy | Reliability | Write Bandwidth | Read Bandwidth |
|---|---|---|---|
| All replicas on one node | Bad ☹ | Great ☺ | Great ☺ |
| All replicas on different racks | Great ☺ | Bad ☹ | Bad ☹ |
| **HDFS default (1 local, 2 on remote rack different nodes)** | Great ☺ | OK | OK |

### 8.8 Rack Awareness & Network Topology

Bandwidth between nodes is the critical resource. HDFS sees the network as a **tree** and defines **distance = sum of distances to the closest common ancestor**.

```
                  Cluster
                ┌────┴────┐
            DC1            DC2
          ┌──┴──┐         ┌──┴──┐
        R1     R2        R3    R4
       /│      │\        /│    │\
     n1 n2   n3 n4    n5 n6  n7 n8
```

Distance examples:

- Same node → **0**
- Same rack, different node → **2**
- Same data center, different rack → **4**
- Different data centers → **6**

Closer = more bandwidth = preferred. NameNode uses this to pick the closest replica when a client reads.

### 8.9 The Read flow (commit this to memory)

```
 ┌───────┐  1. Open       ┌──────────┐
 │Client │ ──────────────▶│ NameNode │
 │       │  2. Block locs ◀──────────│
 │       │
 │       │  3. Read       ┌──────────┐
 │       │ ──────────────▶│ DataNode1│
 │       │  4. Read (next)┌──────────┐
 │       │ ──────────────▶│ DataNode2│
 │       │  5. Close
 └───────┘
```

1. Client asks NameNode where the file lives.
2. NameNode returns block locations (sorted by distance).
3. Client reads blocks **directly from DataNodes** — *not* through the NameNode.
4. If a DataNode fails mid-read, client transparently switches to another replica.

**Why does the client read directly from DataNodes?**

- Prevents the NameNode from becoming a **bottleneck**.
- Lets HDFS scale to thousands of concurrent clients.
- Spreads traffic across the cluster.

### 8.10 The Write flow (pipelined)

```
 Client → DN₁ → DN₂ → DN₃
        (replica 1)(replica 2)(replica 3)
```

1. Client asks NameNode "I want to create file X."
2. NameNode replies "write to this list of DataNodes."
3. Client streams the block as a **pipeline**: client → DN₁ → DN₂ → DN₃, each forwarding portions to the next while writing locally. Acknowledgments flow back the other way.
4. If a DataNode in the pipeline fails, the NameNode notices via heartbeats and arranges re-replication.

The client doesn't ship 3 copies separately — that would triple the network use. The pipeline makes write traffic **1×, not 3×**, on the client's link.

### 8.11 NameNode functions (summary)

- **Replication management** — re-replicate when a DN fails / disk fails / replica corrupts.
- **Data integrity** — every block has a **checksum** (stored in a hidden file). On read, the client verifies; on mismatch, fetches from another replica.
- **Rebalancing** — the *balancer tool* moves blocks between DataNodes when free space is uneven (new node added, decommission, files deleted).

Note: NameNode does **not** call DataNodes directly. It piggybacks instructions on the *replies to heartbeats*. Instructions include:

- replicate this block to other nodes,
- delete a local replica,
- re-register or shut down,
- send an immediate block report.

### 8.12 Failures HDFS must handle

1. **DataNode failure** → detected by missing heartbeat → blocks re-replicated.
2. **NameNode failure** → potential **single point of failure**; mitigated by:
   - keeping a **backup of FsImage + EditLog** on a second location (e.g., NFS),
   - running a **Secondary NameNode** for periodic checkpoints,
   - running a **Standby NameNode** (true HA).
3. **Network partition** → a subset of DNs lose contact → treated like DN failure for those nodes.

### 8.13 Re-replication triggers

A block falls below the desired replication factor when:

- A DataNode is down.
- A replica gets **corrupted** (bad checksum).
- A disk on a DataNode fails.
- The replication factor **was increased**.

In any of these cases, the NameNode silently re-replicates to restore the count.

### 8.14 Safemode

When the NameNode boots, it enters **Safemode**:

- No replication or block changes are allowed.
- It just receives Heartbeats and Block reports.
- Once enough blocks (a configured percentage) report in at the right replication, it **exits Safemode** and the cluster becomes writable.

> **Intuition.** It's the cluster's "let me figure out who I have and what they hold before I let anyone touch anything" phase.

### 8.15 Cluster rebalancing

If one DN's free space drops below threshold, the **balancer** moves blocks from full DNs to emptier ones. Rebalancing for *load* (hot files getting more replicas) is described in HDFS docs but not yet fully automatic.

### 8.16 HDFS Summary in 5 words

**Fault-tolerant. Scalable. Reliable. Block-distributed. Parallel.**

---

## 9. Distributed File Systems — generalized

(HDFS is *one* DFS. Here are the generic ideas.)

### 9.1 What any DFS must do

- **Replication** — multiple copies for availability.
- **Distribution** — chunks spread for scalability.
- **Access** — many users, many nodes, but feels like one machine.
- **Management** — coordinate metadata: permissions, ownership, placement.

### 9.2 Common DFS interfaces

- **File System API** — programmatic (open, read, write).
- **NFS** — Network File System, a Sun protocol from 1984.
- **CIFS / SMB** — Windows file sharing.
- **DFS** — Microsoft Distributed File System protocol.
- **Object Storage** — Amazon **S3**, Google Cloud Storage. Files are objects, accessed by HTTP.

### 9.3 DFS Data Flow (the canonical 7 steps)

**Write side:**

1. **Write Request** — client asks "store this file."
2. **Data Placement** — system picks DataNodes / chunks.
3. **Data Transmission** — bytes stream over the network.
4. **Data Storage** — written to disk + replicated.

**Read side:**

5. **Read Request** — client asks "give me file X."
6. **Data Retrieval** — fetched from the closest replica.
7. **Data Reconstruction** — chunks reassembled into the original file.

### 9.4 The Namespace

A **hierarchical tree** (just like Unix `/home/user/file`). The NameNode stores the namespace metadata: names, permissions, block locations.

### 9.5 The HDFS Client

A library / CLI that lets your program talk to HDFS just like a normal file API. `hadoop fs -ls /`, `hadoop fs -put localfile /hdfs/path`, etc.

---

## 10. MapReduce — the Processing Engine

### 10.1 What MapReduce is

A **programming model** for processing huge datasets *in parallel* across a distributed cluster. You write **two functions**, `Map` and `Reduce` — the framework does *everything* else (splitting, scheduling, sorting, fault recovery).

### 10.2 The intuition: the Coin Counting Machine

Imagine emptying a piggy bank into a deposit slip:

- **Step 1 (Map)** — pour coins into a sorting machine that **categorizes** each coin by face value (1¢ pile, 5¢ pile, 10¢ pile…).
- **Step 2 (Reduce)** — at each pile, **count** the coins to get the total per denomination.

That's MapReduce. **Map** = categorize one record at a time. **Reduce** = aggregate within each category, in parallel.

### 10.3 The Library and Librarians analogy

- **HDFS = a vast library** with thousands of shelves (nodes). Books (data blocks) are duplicated across shelves so losing one shelf doesn't lose information.
- **MapReduce = the librarians.** Each librarian takes one section, **reads and processes** it independently (Map), then collaborates with other librarians to **consolidate** (Reduce).

### 10.4 The big idea: *bring computation to data*

Old way: ship data to a fast computer, process it there.
Hadoop way: send the *small* program (a few KB of code) to the *big* data (PBs already sitting on DataNodes), so each DataNode processes its own local blocks.

> **Why this is a huge win.** Moving 1 PB of data over a network would take days. Moving a 10 KB jar takes milliseconds. Local processing is the secret of Big Data performance.

### 10.5 The Programming Model — `Map` and `Reduce`

```
Map   : (k₁, v₁) → list(k₂, v₂)
Reduce: (k₂, list(v₂)) → list(v₃)
```

- Map sees one record at a time, emits zero-or-more `<key, value>` pairs.
- Framework groups all values with the **same key** to the **same Reducer**.
- Reduce gets a key + the list of all values for that key, emits the final result.

Everything else (parallelism, sorting, distributing, failure recovery) — framework's job.

### 10.6 The 7 phases of a MapReduce job

```
Input → Split → Map → (Combine?) → Shuffle → Sort → Reduce → Output
```

| Phase | What happens |
|---|---|
| **Input** | A file on HDFS. |
| **Split** | Input is divided into *input splits*, one per Map task. |
| **Map** | Each Map task processes its split, emits `<k₂, v₂>` pairs. |
| **Combine** *(optional)* | A *local* mini-reducer at each mapper aggregates before network send. |
| **Shuffle** | Output is sent across the network so values for the same key land at the same Reducer. |
| **Sort** | At each Reducer, incoming pairs are sorted by key. |
| **Reduce** | Reducer processes each `<k₂, list(v₂)>` and emits final `<k₃, v₃>`. |
| **Output** | Written back to HDFS (one part-file per Reducer). |

### 10.7 The canonical example — Word Count

```
Input        : "Deer Beer River
                Car Car River
                Deer Car Beer"

Splits       : ["Deer Beer River"], ["Car Car River"], ["Deer Car Beer"]

Map (one mapper per split, emits <word, 1>):
   ["Deer Beer River"] →  (Deer,1) (Beer,1) (River,1)
   ["Car Car River"]   →  (Car,1)  (Car,1)  (River,1)
   ["Deer Car Beer"]   →  (Deer,1) (Car,1)  (Beer,1)

Shuffle/Sort (group values by key, route to reducers):
   Beer  → (Beer,1)(Beer,1)
   Car   → (Car,1)(Car,1)(Car,1)
   Deer  → (Deer,1)(Deer,1)
   River → (River,1)(River,1)

Reduce (sum the counts):
   (Beer,2) (Car,3) (Deer,2) (River,2)
```

Pseudocode:

```python
def Map(key, value):           # key=line number, value=line
    for w in value.split():
        emit(w, 1)

def Reduce(key, values):       # key=word, values=list of 1s
    total = 0
    for v in values:
        total += int(v)
    emit(key, total)
```

### 10.8 The Combiner — *local-reducer for efficiency*

A **Combiner** runs at the mapper *before* the shuffle, summarizing the mapper's local output. Often the **Combiner is identical to the Reducer**.

Why use a Combiner?

- **Reduces memory/disk pressure** at the mapper.
- **Reduces network traffic** in the shuffle (e.g., `Car,1 / Car,1` → `Car,2`).

Example: in a mapper that produced `(Car,1) (Car,1) (River,1)`, a Combiner can emit `(Car,2) (River,1)` — half the bytes to ship.

> **Question that confuses people:** "If the Combiner runs the Reduce logic, why do we still need the Reducer?" Because the Combiner only sees the local mapper's output. The Reducer aggregates **across all mappers**.

### 10.9 MapReduce Architecture (classic Hadoop 1, JobTracker era)

```
 ┌──────────┐
 │ Job      │
 │ Client   │ submits a job
 └────┬─────┘
      │
 ┌────▼─────┐  talks to NameNode for data locations
 │JobTracker│  schedules + coordinates
 └────┬─────┘
      │ assigns map/reduce tasks
 ┌────▼─────┐ ┌──────────┐ ┌──────────┐
 │TaskTracker│ │TaskTracker│ │TaskTracker│
 │ (DataNode)│ │ (DataNode)│ │ (DataNode)│
 └───────────┘ └───────────┘ └───────────┘
```

- **Job Client** — submits the job to the JobTracker.
- **JobTracker** — *master*; schedules tasks, manages phases, tracks progress.
- **TaskTracker** — *slave* (one per DataNode); runs map/reduce tasks on its node and reports back.

**6-step workflow:**

1. Client submits the job to JobTracker.
2. JobTracker queries NameNode to find the data.
3. JobTracker creates an execution plan and assigns tasks to TaskTrackers.
4. TaskTrackers run map/reduce tasks and report status.
5. JobTracker coordinates phase transitions (Map → Shuffle → Reduce).
6. JobTracker reports the final job status.

> **Note:** Modern Hadoop (2+) replaced JobTracker/TaskTracker with **YARN** (ResourceManager + NodeManager + ApplicationMaster). The *idea* is the same — separate "scheduling" from "task execution" — but YARN supports more frameworks (Spark, Flink, Tez), not just MapReduce.

### 10.10 Practical MapReduce problems (worked examples)

#### Example 1 — Selecting Colors

Input: 1 TB file containing color names (Blue, Green, Yellow, …).
Goal: count occurrences of **Blue** and **Green**.

```
Mapper:    grep "Blue|Green"     →  emits each Blue/Green it sees
Combiner:  sort | uniq -c        →  local count per mapper
Reducer:   awk '{arr[$1]+=$2}    →  global sum
            END{print arr[Blue], arr[Green]}'
```

#### Example 2 — Word Length Distribution

Goal: how many words have length 1, 2, 3, … in the corpus?

```python
def Map(key, value):           # key=doc name, value=line
    for w in value.split():
        emit(len(w), w)        # length is the key

def Reduce(key, values):       # key=length, values=list of words
    emit(key, len(values))     # how many words of that length
```

#### Example 3 — Indexing & PageRank

Goal: for each word, return the list of pages containing it, **sorted by PageRank**.

```python
def Map(page_id, (page_text, page_rank)):
    for w in page_text.split():
        emit(w, (page_id, page_rank))

def Reduce(word, page_list):
    sorted_pages = sort(page_list, key=lambda p: -p.page_rank)
    emit(word, sorted_pages)
```

#### Example 4 — Common Friends (Facebook)

Goal: for every pair of friends `(A,B)`, find their common friends.

```
Input:  A → B,C,D
        B → A,C,D
        C → A,B
        D → A,B
```

```python
def Map(person, friend_list):
    for f in friend_list:
        pair = sorted([person, f])           # canonical pair
        emit(pair, friend_list)              # each friend pair carries one full list

def Reduce(pair, lists):                     # exactly two lists per pair
    common = intersect(lists[0], lists[1])
    emit(pair, common)
```

Result for the above input: `(A,B)→{C,D}`, `(A,C)→{B}`, `(A,D)→{B}`, `(B,C)→{A}`, `(B,D)→{A}`. This is exactly how social networks compute "people you may know."

### 10.11 What Hadoop is **NOT** good for

- **Interactive file access** — HDFS is built for *streaming reads*, not low-latency lookups.
- **Many small files** — HDFS hates small files (NameNode metadata bloats; better one 10 GB file than 10,000 × 1 MB files).
- **Every kind of computation** — MapReduce is awkward for iterative workloads (ML training, graphs); that's why **Spark** exists.

### 10.12 Mimicking the Hadoop flow on Linux

Useful for intuition: a MapReduce job is just a Unix pipeline.

```bash
cat input.txt | mapper.py | sort | reducer.py
```

- `mapper.py` reads each line and prints `<key>\t<value>` pairs.
- `sort` plays the role of shuffle/sort.
- `reducer.py` reads sorted pairs and aggregates by key.

That's literally how *Hadoop Streaming* works — your code can be in **Python, Ruby, anything that reads stdin and writes stdout**.

---

## 11. Use Cases — for one-mark exam questions

- **Oil & Gas** — sensors on rigs, predictive maintenance, optimized drilling.
- **Uber** — surge pricing influenced by phone-battery level (low battery users pay more — controversial but real).
- **Banking & Finance** — fraud detection in real time.
- **Healthcare** — sensor monitoring, abnormal-reading alerts.
- **Retail** — recommendation engines, personalized promotions.
- **NYT** — 4 TB TIFF→PDF on EC2/S3 in under 24 hrs for $240.
- **Companies using Hadoop** — Yahoo, Facebook, LinkedIn, eBay, Microsoft Powerset, Last.fm, Quantcast, Netseer, Twitter, Spotify, Cornell, Adknowledge.

---

## 12. Summary cheat sheet (rapid-fire)

### 12.1 One-line definitions

- **Big Data** — high V/V/V information assets demanding new processing methods (Gartner).
- **HDFS** — Hadoop's distributed, fault-tolerant, WORM file system. Open-source GFS clone.
- **MapReduce** — programming model: Map(k,v) → list(k₂,v₂); Reduce(k₂, list(v₂)) → list(v₃).
- **NameNode** — master, stores metadata only.
- **DataNode** — slave, stores actual data blocks.
- **Block** — fixed-size chunk (64/128/256 MB) of a file in HDFS.
- **Replication factor** — number of copies of each block, default 3.
- **Heartbeat** — DN→NN signal "I'm alive."
- **Block report** — DN→NN list of blocks held.
- **Combiner** — local reducer at each mapper to cut shuffle traffic.
- **YARN** — Yet Another Resource Negotiator; resource management layer.
- **Rack awareness** — knowing which node is on which rack so replicas span racks.
- **Safemode** — startup-only read-only state of the NameNode.
- **WORM** — Write Once, Read Many.

### 12.2 Numbers

- Block size: **128 MB** (default, modern); 64 MB (legacy).
- Replication factor: **3** (default).
- Heartbeat default: **3 s**.
- DataNode declared dead after: **~10 minutes** of missed heartbeats.
- 1 PB ≈ **286 years of work** if 1 GB = 1 hour.
- 1 disk failure rate ≈ **1% / year** → in 1000 disks, ≥1 failure / year ≈ **99.996%**.

### 12.3 The Vs (memorize the table)

| V | Meaning | Tagline |
|---|---|---|
| Volume | Quantity | Data at Rest |
| Velocity | Speed | Data in Motion |
| Variety | Types | Data in Many Forms |
| Veracity | Quality | Data in Doubt |
| Value | Insight | Data with Purpose |

### 12.4 Types of Analytics

| Type | Question | Example |
|---|---|---|
| Descriptive | What happened? | Monthly sales report |
| Diagnostic | Why did it happen? | Root cause analysis |
| Predictive | What will happen? | Sales forecast |
| Prescriptive | What to do? | Price optimization |

### 12.5 OLTP vs OLAP vs RTAP

- **OLTP** → small fast txns (1968–1970, DBMSs).
- **OLAP** → analytical queries on history (1983, warehouses).
- **RTAP** → real-time event analytics (2010, Big Data architectures).

### 12.6 Hadoop core 4 + ecosystem

Core: **HDFS, MapReduce, YARN, Hadoop Common.**

Ecosystem (one-liners):

- **Pig** — data-flow scripting.
- **Hive** — SQL on Hadoop.
- **HBase** — NoSQL columnar DB on HDFS.
- **Mahout / Spark MLLib** — ML libs.
- **Zookeeper** — coordination.
- **Oozie** — workflow scheduling.
- **Sqoop / Flume / Chukwa** — data ingestion.
- **Avro** — serialization.

### 12.7 HDFS write/read in one line each

- **Read:** Client → NN (locations) → DN(s) (data, direct).
- **Write:** Client → NN (placement) → pipelined DN₁ → DN₂ → DN₃ (data).

### 12.8 5 Motivation Problems → HDFS answer

1. Too big → store on multiple machines.
2. Servers expensive → commodity hardware.
3. Hardware fails → software handles failure.
4. Machine dies → replicate data.
5. Coordination → master–slave architecture.

### 12.9 Likely exam questions (and how to answer in one sentence)

- *Define Big Data.* — Gartner's 3-Vs definition.
- *Differentiate Operational vs Analytical big data.* — Latency / concurrency / access / queries / users / tech (table in §4.2).
- *What is HDFS?* — Open-source GFS-style distributed file system optimized for WORM access on commodity hardware.
- *Explain HDFS architecture.* — Master/slave: NameNode (metadata) + DataNodes (blocks) + Secondary/Standby NameNode for fault tolerance.
- *Why is Secondary NameNode not a backup?* — It only checkpoints FsImage+EditLog; it doesn't take over on failure.
- *Why default block size is 128 MB?* — Large enough to amortize seek time over data transfer; small enough to allow parallel processing of typical files.
- *Why replication factor 3?* — Survives one rack failure (replicas 2 & 3 elsewhere) and one node failure within that rack while keeping write bandwidth tractable.
- *What is rack awareness?* — Strategy that uses cluster topology so replicas span racks for reliability while keeping intra-rack reads fast.
- *Explain MapReduce with example.* — Word count: Map emits (word,1); Reduce sums per word.
- *Role of Combiner.* — Local mini-reducer at the mapper to cut shuffle network traffic.
- *Difference between HDFS and MapReduce.* — HDFS is the **storage** layer; MapReduce is the **processing** layer that runs on top.
- *Hadoop limitations.* — Bad for low-latency access, lots of small files, iterative workloads.

---

## 13. The mental picture you should leave with

```
  ┌────────────────────────────────────────────┐
  │                Big Data is HARD            │
  │ (Volume, Velocity, Variety, Veracity)      │
  └──────────────────────┬─────────────────────┘
                         │
                         ▼
  ┌────────────────────────────────────────────┐
  │  Single big machine?  → Limited, expensive  │
  │  Many small machines? → Cheap, scalable     │
  │            … but failures!                  │
  └──────────────────────┬─────────────────────┘
                         │
                         ▼
  ┌────────────────────────────────────────────┐
  │            HADOOP                           │
  │  ┌────────────┐    ┌──────────────────┐    │
  │  │   HDFS     │    │   MapReduce      │    │
  │  │ Storage    │    │ Processing       │    │
  │  │ (NN+DNs,   │    │ (Map → Shuffle   │    │
  │  │ blocks,    │    │  → Reduce; bring │    │
  │  │ 3 replicas)│    │  code to data)   │    │
  │  └────────────┘    └──────────────────┘    │
  │           ↑                ↑                │
  │           └────── YARN ────┘                │
  │              (resource manager)             │
  └────────────────────────────────────────────┘
```

If you can re-draw this picture and explain each box for 30 seconds, **you have Unit 1**. Everything else (Pig, Hive, Spark, Kafka — Units 3–5) is just a more convenient way of using these same two ideas: **distributed storage + distributed processing**.

---

*Made for: rajnikant@9series.com — BDA exam prep, PDEU.*
*Source: Unit-1.1 and 2.1.pdf (~100 slides) + Unit-1.2.pdf (~108 slides), with intuition and supplementary background woven in so you can reason from first principles instead of memorizing.*
