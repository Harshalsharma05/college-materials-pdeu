# Unit 3 — Hadoop Architecture & MapReduce Programming Framework

> **What this unit is.** Unit 1 introduced *what* HDFS and MapReduce are. Unit 3 zooms into *how to actually program in MapReduce* and *how the cluster runs your program*. So we cover:
> 1. Hadoop's full architecture (Hadoop 1 with JobTracker, Hadoop 2+ with YARN).
> 2. The MapReduce programming model in detail — the Java pattern, the data types, the lifecycle.
> 3. Worked code examples (Word Count, Letter Count, top-K, friends, page-rank…).
> 4. Advanced MR pieces — Combiner, Partitioner, Counters, Speculative Execution.
> 5. Why MapReduce was eventually surpassed by Spark.
>
> **If you read Unit 1, you already know the *idea* of MapReduce.** This unit makes you able to *write* a MapReduce program and answer architectural questions about how the cluster executes it.

---

## 0. The mental model (one paragraph)

You have a 10 TB log file. You write **two short functions** — `map` and `reduce`. You hand them to Hadoop. Hadoop:

1. **Splits** the file into ~128 MB pieces.
2. Sends *your map function* to each of the **DataNodes that already hold those pieces** (compute → data, not the other way).
3. Each map task outputs a stream of `<key, value>` pairs.
4. Hadoop **shuffles & sorts** so all values with the same key end up at one reducer.
5. Each reducer runs *your reduce function* on that key's grouped values, writes the answer to HDFS.

Everything else — scheduling, failures, retries, network I/O, sorting, partitioning — Hadoop handles. You write ~30 lines of Java.

That's it. Unit 3 is just unpacking the underlined parts.

---

## 1. Hadoop architecture refresher

Hadoop has **four** core components. You already know HDFS from Unit 1 — here we focus on the processing side.

| Component | Role | Layer |
|---|---|---|
| **HDFS** | Stores data across many machines as replicated blocks | Storage |
| **MapReduce** | Processing model: write Map + Reduce, framework parallelizes | Processing |
| **YARN** | *Yet Another Resource Negotiator* — schedules CPU/RAM across all jobs | Resource management |
| **Hadoop Common** | Shared libraries, utilities, serialization | Glue |

Picture:

```
┌─────────────────────────────────────────────┐
│  Hadoop Common (Java libs, Writables, ...)  │
├──────────────┬───────────────┬──────────────┤
│   HDFS       │  MapReduce    │   YARN       │
│  (storage)   │  (processing) │  (resources) │
└──────────────┴───────────────┴──────────────┘
```

**Master/Slave is everywhere.** HDFS has NameNode (master) + DataNodes (slaves). MapReduce 1 had JobTracker (master) + TaskTrackers (slaves). YARN has ResourceManager (master) + NodeManagers (slaves). Same shape, different layers.

---

## 2. The MapReduce paradigm — first principles

### 2.1 Where the name comes from

`map` and `reduce` are functions from **Lisp** (1958!) and modern functional languages:

- `map(f, [x₁, x₂, x₃])` → `[f(x₁), f(x₂), f(x₃)]` — apply *f* to every element.
- `reduce(g, [y₁, y₂, y₃])` → `g(y₁, g(y₂, y₃))` — fold a list into one value.

Hadoop's MapReduce generalizes this: instead of working on one list, it works on **many key-grouped lists in parallel across a cluster**.

### 2.2 Why this model is parallelizable

The two operations are **embarrassingly parallel**:

- `map` is *stateless per record*. Every input record can be mapped independently, on any machine, in any order.
- `reduce` is *stateless per key group*. Once values are grouped by key, every key's reducer is independent of every other.

Anything that can be expressed as "do something per record, then aggregate per group" fits MapReduce.

### 2.3 The big idea: bring computation to data

Old way: ship 10 TB to a fast computer.
Hadoop way: ship a 10 KB JAR to the 80 machines that already hold those 10 TB.

> **Why this is huge.** A 10 TB transfer takes hours; a 10 KB JAR takes milliseconds. Local processing is *the* secret of Hadoop's performance.

---

## 3. The signature — what Map and Reduce look like

```
Map    : (k₁, v₁)        →  list of (k₂, v₂)
Reduce : (k₂, list(v₂))  →  list of (k₃, v₃)
```

Three things to remember:

1. **A mapper sees one record at a time** and emits zero or more pairs.
2. **All values with the same `k₂` are routed to the same reducer.** This is automatic.
3. **Reducer gets the key plus all its values as a list**, and emits the final result.

Words to internalize: **k₁/v₁ = input pair**, **k₂/v₂ = intermediate pair**, **k₃/v₃ = output pair**.

---

## 4. The 7 phases of a MapReduce job (memorize this order)

```
INPUT → SPLIT → MAP → COMBINE? → SHUFFLE → SORT → REDUCE → OUTPUT
```

| Phase | What happens | Who runs it |
|---|---|---|
| **Input** | A file (or files) on HDFS | — |
| **Split** | Logical division of input into *input splits*, one per Mapper | Framework |
| **Map** | User's Mapper class processes one record at a time, emits `<k₂, v₂>` | Mapper task |
| **Combine** *(optional)* | Local mini-Reducer aggregates the mapper's output before network send | Same node as Mapper |
| **Shuffle** | Mapper outputs travel across network so each key's values go to one Reducer | Framework |
| **Sort** | At each Reducer, incoming pairs are sorted by key (group by key) | Framework |
| **Reduce** | User's Reducer processes `<k₂, list(v₂)>` per key, emits `<k₃, v₃>` | Reducer task |
| **Output** | Result is written to HDFS, one `part-r-NNNNN` file per Reducer | Framework |

> **Quick distinctions students confuse.**
> - **Split ≠ HDFS block.** A split is a *logical* unit of input for one Mapper; an HDFS block is a *physical* 128 MB chunk on disk. They often coincide, but the framework can split a block into multiple splits or merge small files.
> - **Shuffle ≠ Sort.** Shuffle is the *network transfer*; Sort is the *grouping by key* at the reducer side.
> - **Combiner is OPTIONAL.** Reducer is required.

---

## 5. Hadoop 1 architecture (JobTracker / TaskTracker)

Hadoop's *original* execution engine. Still useful to know because most textbooks (and your slides) describe it.

```
 ┌──────────┐
 │Job Client│ — user submits a job
 └────┬─────┘
      │
 ┌────▼─────┐  asks NameNode for block locations
 │JobTracker│ — schedules tasks, tracks all jobs cluster-wide
 │ (Master) │
 └────┬─────┘
      │ assigns Map/Reduce tasks
 ┌────▼─────────┐ ┌─────────────┐ ┌─────────────┐
 │TaskTracker   │ │TaskTracker  │ │TaskTracker  │
 │(co-located w │ │             │ │             │
 │ DataNode)    │ │             │ │             │
 └──────────────┘ └─────────────┘ └─────────────┘
```

### Workflow (6 steps — examable)

1. **Client submits** the job to JobTracker (jar, input/output paths, config).
2. **JobTracker queries the NameNode** to find which DataNodes host the input blocks.
3. **JobTracker creates an execution plan** and submits Map and Reduce **tasks** to TaskTrackers — preferring TaskTrackers that already have the data locally.
4. **TaskTrackers execute** their assigned tasks, periodically reporting **heartbeat + progress** to JobTracker.
5. **JobTracker manages phase transitions** (Map → Shuffle → Reduce). It also reassigns tasks if a TaskTracker fails or runs slowly.
6. **JobTracker marks the job done** when all reducers finish, updates status, returns to Client.

### Why this design got replaced

JobTracker had **two jobs at once** — *cluster resource management* AND *MapReduce job lifecycle*. At >4000 nodes that single JT became:

- A **bottleneck** (every heartbeat from every TaskTracker hits it).
- A **single point of failure**.
- An **artificial restriction** — only MapReduce jobs could run; Spark, Tez, Flink wanted Hadoop's storage but their own scheduler.

So Hadoop 2 split it into YARN.

---

## 6. Hadoop 2+ architecture: YARN

**YARN = Yet Another Resource Negotiator.** Its job is *only* to allocate cluster resources (CPU, RAM) to whoever asks. It doesn't know what MapReduce is.

```
                       ┌────────────────────┐
                       │  ResourceManager   │  (Master, cluster-wide)
                       │                    │
                       │  Scheduler +       │
                       │  ApplicationsMgr   │
                       └─────────┬──────────┘
                                 │
        ┌────────────────────────┼─────────────────────────┐
        │                        │                         │
   ┌────▼─────┐             ┌────▼─────┐              ┌────▼─────┐
   │NodeManager│            │NodeManager│             │NodeManager│  (Slaves, one per node)
   │           │            │           │             │           │
   │ ┌───────┐ │            │ ┌───────┐ │             │ ┌───────┐ │
   │ │Cont.  │ │            │ │ App   │ │             │ │Cont.  │ │   ← Containers (RAM+CPU)
   │ │       │ │            │ │ Master│ │             │ │       │ │
   │ └───────┘ │            │ └───────┘ │             │ └───────┘ │
   └───────────┘            └───────────┘             └───────────┘
```

### YARN components

| Component | Role |
|---|---|
| **ResourceManager (RM)** | The cluster master. Has a **Scheduler** (decides who gets resources) and an **ApplicationsManager** (accepts job submissions, launches the per-job ApplicationMaster). |
| **NodeManager (NM)** | Per-node agent. Reports node health to RM, launches and monitors **Containers**. |
| **ApplicationMaster (AM)** | Per-*job* coordinator. Negotiates Containers from RM, asks NMs to run tasks, retries on failure. *MapReduce, Spark, Tez each have their own AM.* |
| **Container** | A bundle of resources (RAM + CPU) on a node. Inside a Container runs one MR task (or Spark executor, or whatever). |

### YARN job lifecycle

1. Client submits a job to ResourceManager.
2. ResourceManager allocates a Container on some NodeManager and launches the **ApplicationMaster** there.
3. AM asks RM for more Containers (one per Map/Reduce task it wants to run).
4. RM grants Containers; AM tells the relevant NodeManagers to start the tasks.
5. Tasks run in those Containers. AM monitors them, restarts failed ones.
6. AM tells RM when the job is done; RM frees all the Containers.

### Why YARN is better

- **RM only does resource allocation** — much lighter than the old JobTracker.
- **One AM per job**, not one master for the whole cluster — failure of one job doesn't break the cluster.
- **Multi-framework**: Spark, Flink, Tez, MR all share the same cluster.
- **Better scaling** — production clusters >10 000 nodes.

> **Quick mapping (old → new) for exam answers:**
> - JobTracker.scheduling → **ResourceManager.Scheduler**
> - JobTracker.job-mgmt → **ApplicationMaster (per job)**
> - TaskTracker → **NodeManager + Container**

---

## 7. The Java MapReduce API — the Mapper

In real Hadoop, you extend `org.apache.hadoop.mapreduce.Mapper`:

```java
public class Mapper<KEYIN, VALUEIN, KEYOUT, VALUEOUT>
```

A canonical Mapper looks like this (simplified version of what your slides show):

```java
class WordMapper extends Mapper<LongWritable, Text, Text, IntWritable> {

    private final IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(LongWritable key, Text value, Context ctx) {
        // key   = byte offset of the line in the input file
        // value = the line itself
        String line = value.toString();
        for (String w : line.split(" ")) {
            word.set(w);
            ctx.write(word, one);     // emit (word, 1)
        }
    }
}
```

**Why the funny types (`LongWritable`, `Text`, `IntWritable`)?**
Hadoop ships data over the network and to disk constantly. Java's built-in `Long`, `String`, `Integer` are heavy and not optimized for serialization. Hadoop defines its own **Writable** types (implementing `WritableComparable`):

| Java type | Hadoop Writable |
|---|---|
| `int` | `IntWritable` |
| `long` | `LongWritable` |
| `String` | `Text` |
| `float` | `FloatWritable` |
| `double` | `DoubleWritable` |
| `boolean` | `BooleanWritable` |
| no value | `NullWritable` |

You can write your own Writable for custom types — implement `write(DataOutput)` and `readFields(DataInput)`.

> **Key rule.** All key types must be `WritableComparable` (so they can be sorted). Value types only need to be `Writable`.

---

## 8. The Java Reducer

```java
class WordReducer extends Reducer<Text, IntWritable, Text, IntWritable> {

    public void reduce(Text key, Iterable<IntWritable> values, Context ctx) {
        int sum = 0;
        for (IntWritable v : values) {
            sum += v.get();
        }
        ctx.write(key, new IntWritable(sum));     // emit (word, total)
    }
}
```

**Things that bite beginners:**

- `values` is **lazy** — it's an `Iterable`, not a `List`. Iterating it twice doesn't work; if you need to reuse, copy into a local list.
- The `Text` and `IntWritable` objects passed in are **reused** — don't store references and expect them to remain valid across iterations. Copy first.

---

## 9. The Driver / Main — wiring it all together

```java
public class WordCountDriver {
    public static void main(String[] args) throws Exception {
        Configuration conf = new Configuration();
        Job job = Job.getInstance(conf, "word count");

        job.setJarByClass(WordCountDriver.class);
        job.setMapperClass(WordMapper.class);
        job.setCombinerClass(WordReducer.class);   // OPTIONAL — same logic
        job.setReducerClass(WordReducer.class);

        job.setOutputKeyClass(Text.class);
        job.setOutputValueClass(IntWritable.class);

        FileInputFormat.addInputPath(job, new Path(args[0]));
        FileOutputFormat.setOutputPath(job, new Path(args[1]));

        System.exit(job.waitForCompletion(true) ? 0 : 1);
    }
}
```

**Driver checklist (what to set):**

1. The **job** itself (name, jar location).
2. The **Mapper / Reducer / Combiner** classes.
3. The **output key/value types** (and intermediate ones if different).
4. The **input/output paths** in HDFS.
5. The **input/output formats** (defaults: `TextInputFormat`, `TextOutputFormat`).
6. Optional: number of reducers (`job.setNumReduceTasks(n)`).

Run it: `hadoop jar wordcount.jar WordCountDriver /in.txt /out`.

---

## 10. Worked examples — the patterns you must know

These are exam-typical "write the Mapper and Reducer" questions. The **slide-deck pseudocode style** is fine; you don't need to write fully compilable Java unless asked.

### 10.1 Word Count (the canonical example)

**Task.** Count occurrences of each word in a text file. (And display top 5.)

```
Mapper:
    map(key, value):              # value = one line
        for word w in value.split(" "):
            emit(w, 1)

Reducer:
    reduce(word, values):
        sum = 0
        for v in values: sum += v
        emit(word, sum)
```

**Trace (from the code PDF):**

```
Input lines:
    "hello world hello"
    "big data hello"

Mapper output:
    (hello,1) (world,1) (hello,1)
    (big,1) (data,1) (hello,1)

Shuffle/Sort (Hadoop groups same keys):
    hello → [1,1,1]
    world → [1]
    big   → [1]
    data  → [1]

Reducer output:
    hello 3
    world 1
    big   1
    data  1
```

**Top 5 extension.** Add a second job (or do it in the driver after reading the output):

```python
sort output by count descending
print first 5 lines
```

In real Hadoop, "top-K" is two MR jobs: first counts, second sorts. Or one job with **a single reducer** and a custom Comparator.

### 10.2 Letter Count

**Task.** Count occurrences of each letter (a, b, c…) in a text file.

```
Mapper:
    map(key, value):
        for char c in value:
            if c.isLetter():
                emit(c, 1)

Reducer:
    reduce(letter, values):
        sum = 0
        for v in values: sum += v
        emit(letter, sum)
```

**Trace** (input "hello"):

```
Mapper output: (h,1) (e,1) (l,1) (l,1) (o,1)
Shuffle:       h→[1]  e→[1]  l→[1,1]  o→[1]
Reducer:       h 1    e 1    l 2      o 1
```

> **Why this is a smaller version of Word Count.** Same shape — emit `<unit, 1>`, sum per unit. Once you have one, you have a thousand: count-by-anything.

### 10.3 Word-Length Distribution

**Task.** How many words have length 1, 2, 3, …?

```
Mapper:
    map(key, value):
        for word w in value.split(" "):
            emit(len(w), 1)

Reducer:
    reduce(length, values):
        emit(length, sum(values))
```

### 10.4 Filter — count Blue + Green only

**Task.** From a 1 TB color file, output only counts of Blue and Green.

```
Mapper:
    map(key, value):              # value = a line, possibly with one color
        if value in ("Blue", "Green"):
            emit(value, 1)

Reducer:
    reduce(color, values):
        emit(color, sum(values))
```

> **Combiner kicks in here.** A Combiner that runs the same `sum` logic locally compresses `(Blue,1) (Blue,1) (Blue,1)` to `(Blue,3)` *before the network shuffle* — sometimes >10× speedup.

### 10.5 Sum of Squares — odd / even / prime

**Task.** Given a file of integers (one per line), emit `(odd, sum_of_squares)`, `(even, sum_of_squares)`, `(prime, sum_of_squares)`.

```
Mapper:
    map(key, value):
        n = int(value)
        sq = n*n
        if n % 2 == 0:    emit("even",  sq)
        else:             emit("odd",   sq)
        if isPrime(n):    emit("prime", sq)    # primes can also be odd

Reducer:
    reduce(category, values):
        emit(category, sum(values))
```

> **Lesson:** a single record can produce *multiple* emissions to *multiple* keys — the framework doesn't care. This is how a single MR pass can build several aggregations at once.

### 10.6 Inverted Index + PageRank

**Task.** For each word, list all pages containing it, sorted by PageRank.

```
Mapper:
    map(page_id, (page_text, page_rank)):
        for word w in page_text:
            emit(w, (page_id, page_rank))

Reducer:
    reduce(word, page_list):
        sorted_pages = sort(page_list, by page_rank desc)
        emit(word, sorted_pages)
```

This is **literally how a search engine builds its index** — every query in the world starts with an inverted index built like this.

### 10.7 Find Common Friends (Facebook "People you may know")

**Task.** Given each person's friend list, find common friends for each pair of friends.

Input:
```
A → B,C,D
B → A,C,D
C → A,B
D → A,B
```

```
Mapper:
    map(person, friend_list):
        for each f in friend_list:
            pair = sorted([person, f])     # canonical (so (A,B) == (B,A))
            emit(pair, friend_list)        # carry the WHOLE list

Reducer:
    reduce(pair, list_of_lists):           # exactly two lists per pair
        common = intersect(list_of_lists[0], list_of_lists[1])
        emit(pair, common)
```

Output:
```
(A,B) → C,D
(A,C) → B
(A,D) → B
(B,C) → A
(B,D) → A
```

> **Intuition.** The mapper says "friend pair `(A,B)`, here's A's full friend list — and again for B". The reducer sees both lists for the same pair and intersects them.

### 10.8 More patterns to keep in mind

- **Average of a value per group** — emit `(group, value)`; reducer sums values + counts; emits `sum/count`. **Cannot use a Combiner naively** because averaging averages is wrong; emit `(sum, count)` pairs from the Combiner instead.
- **Distinct count** — emit `(group, value)`; reducer puts values in a `Set` and emits `set.size()`.
- **Joins** — emit each row keyed on the join column; reducer sees all rows from both tables for that key.

---

## 11. The Combiner — deeper

Already introduced in Unit 1. Two important refinements:

### 11.1 When the Combiner runs

A Combiner runs at the Mapper's node, **after Map but before Shuffle**. The framework decides *whether and how often* to run it — possibly **zero, one, or many times** per mapper. So your Combiner must be:

- **Commutative**: `combine(a, b) == combine(b, a)`.
- **Associative**: `combine(combine(a,b), c) == combine(a, combine(b,c))`.

`sum`, `min`, `max`, `count` are fine. `average` is not — see §10.8 for the workaround.

### 11.2 Combiner ≠ Reducer (subtle)

Often you can reuse the same class as both Combiner and Reducer (Word Count is the textbook example). But the **types** must be the same as the Reducer's input types:

```
Combiner: (k₂, list(v₂)) → list(k₂, v₂)        ← same in/out!
Reducer:  (k₂, list(v₂)) → list(k₃, v₃)        ← can change types
```

If your Reducer outputs different types than its input (e.g., `(word, count)` → `(word, "rare/common")`), you cannot reuse it as a Combiner.

### 11.3 Why Combiner exists at all

```
Without combiner — mapper emits 1,000,000 (word,1) pairs → all shuffled.
With combiner    — mapper emits ~5,000 (word, count) pairs → 200× less network traffic.
```

Network is the slowest part of any cluster. Combiner is the single biggest knob to tune for performance.

---

## 12. The Partitioner — who decides which Reducer gets which key?

After Map, the framework needs to send each `<k₂, v₂>` to the right Reducer. That's the **Partitioner's** job.

**Default: HashPartitioner.**

```
partition = hash(key) % numReducers
```

So all `(word=hello)` pairs hash to the same number, end up at the same Reducer. **All Reducers process disjoint sets of keys** — that's why Reducers can run in parallel.

You can override the Partitioner, e.g., to send all keys starting with "A–M" to Reducer 0 and "N–Z" to Reducer 1:

```java
public class AlphaPartitioner extends Partitioner<Text, IntWritable> {
    public int getPartition(Text k, IntWritable v, int numReducers) {
        return k.toString().charAt(0) < 'N' ? 0 : 1;
    }
}
```

> **Why you might care.** *Skew*. If a key like `"the"` has 95% of values, that one reducer takes forever. A custom partitioner can spread the load — sometimes by adding a salt to the key (then a second job to re-aggregate).

---

## 13. Input & Output formats

### Input formats — define how your file becomes `<k₁, v₁>` records

| Class | What it produces |
|---|---|
| `TextInputFormat` *(default)* | `key = byte offset of line`, `value = line` |
| `KeyValueTextInputFormat` | Each line split on `\t`; first part = key, rest = value |
| `SequenceFileInputFormat` | Hadoop's binary key/value format (compact + splittable) |
| `NLineInputFormat` | Each split is exactly N lines (good for compute-heavy mappers) |

### Output formats — define how `<k₃, v₃>` is written

| Class | What it produces |
|---|---|
| `TextOutputFormat` *(default)* | One line per pair: `key\tvalue` |
| `SequenceFileOutputFormat` | Binary, splittable |
| `MultipleOutputs` | Different files based on the key/value content |

---

## 14. Hadoop Streaming — write MR in Python (or anything)

Java is verbose. Hadoop Streaming lets your Mapper and Reducer be **any executable that reads stdin and writes stdout**.

```bash
$ hadoop jar hadoop-streaming.jar \
    -input  /in.txt \
    -output /out \
    -mapper  mapper.py \
    -reducer reducer.py \
    -file mapper.py -file reducer.py
```

```python
# mapper.py
import sys
for line in sys.stdin:
    for w in line.split():
        print(f"{w}\t1")
```

```python
# reducer.py
import sys
current, total = None, 0
for line in sys.stdin:
    word, count = line.strip().split("\t")
    count = int(count)
    if word == current:
        total += count
    else:
        if current is not None: print(f"{current}\t{total}")
        current, total = word, count
print(f"{current}\t{total}")
```

**Local simulation** (no Hadoop needed!):

```bash
cat input.txt | python mapper.py | sort | python reducer.py
```

That `sort` is the shuffle. This is *exactly* what Hadoop Streaming does internally — your Python sees the same data the Java framework would. Excellent for debugging.

---

## 15. Failure handling — what Hadoop guarantees

Failures at scale are *expected*, not exceptional. (Recall: 1000 disks, 1% annual failure each → ~10 fail per year.)

| Failure | What Hadoop does |
|---|---|
| **Map task fails** | RM/AM retries on a different NodeManager (up to `mapreduce.map.maxattempts`, default 4). |
| **Reduce task fails** | Same — retried up to 4 times. |
| **NodeManager dies** | RM marks all its in-progress tasks dead and reschedules them. |
| **ApplicationMaster dies** | RM relaunches the AM (preserving the job ID). With AM recovery, completed tasks aren't redone. |
| **ResourceManager dies** | With HA, a Standby RM (using ZooKeeper) takes over. Without HA, the cluster is down. |
| **Slow task** | Speculative execution — see §16. |

> **Why "completed Map tasks must be re-run if their NodeManager dies, even if the Map already finished."**
> Because Mapper output is stored on the *local disk* of the NodeManager — never in HDFS — until a Reducer pulls it. If the node dies, those bytes are gone, so the Map has to run again. Reducer outputs *are* in HDFS, so a completed Reducer doesn't need re-running.

---

## 16. Speculative execution

If one task is much slower than its peers (slow disk, noisy neighbor on the node), Hadoop launches a **duplicate copy** of that task on another node. Whichever finishes first is used; the other is killed.

- Default: enabled.
- Tunable: `mapreduce.map.speculative` and `mapreduce.reduce.speculative`.

> **When to disable.** If your task has *side effects* (writes to a database, calls an external API) you do *not* want it running twice. Disable speculation. Otherwise, leave it on.

---

## 17. Counters — the hidden observability tool

Counters are tiny named integers you can increment from within Mapper/Reducer. They roll up to the JobTracker / ApplicationMaster and show in the job UI.

```java
context.getCounter("PARSE", "BAD_LINES").increment(1);
```

Built-in counter groups include `MAP_INPUT_RECORDS`, `REDUCE_OUTPUT_RECORDS`, `BYTES_READ`, `SPILLED_RECORDS`. Use them to **count parse errors**, **track skip records**, **measure cost** of a job.

> **Important rule.** Counters are *for low-cardinality metrics* — don't create one counter per key. They live in the master's memory.

---

## 18. What MapReduce is NOT good for (and why Spark exists)

MapReduce was revolutionary in 2004 but has real limits:

1. **Iterative algorithms** — every iteration writes to disk between Map and Reduce. ML algorithms (k-means, gradient descent) iterate many times → MR is painfully slow. Spark caches in RAM and is 10–100× faster for these.
2. **Interactive queries** — MR has high startup cost (seconds). Bad for ad-hoc questions. Tools like Impala, Presto, Spark SQL fix this.
3. **Stream processing** — MR is batch-only, can't handle continuous data. Storm, Flink, Spark Streaming fix this.
4. **Many small files** — every file becomes a split → many tiny tasks → JVM startup eats all the time.
5. **DAGs** — anything beyond one Map and one Reduce requires chaining multiple jobs, materializing intermediate output to HDFS each time. Tez and Spark execute the whole DAG without writing intermediate results.

> **One-line summary.** MapReduce is the *Model T* — it proved the concept, but modern frameworks (Spark, Flink, Tez) keep the data in memory and run more flexible computation graphs. You'll meet Spark in Unit 4.

---

## 19. Architecture comparison cheat sheet

| | **Hadoop 1 (MR1)** | **Hadoop 2+ (YARN)** |
|---|---|---|
| Cluster master | JobTracker | ResourceManager |
| Per-node slave | TaskTracker | NodeManager |
| Per-job coordinator | JobTracker (same one!) | ApplicationMaster (one per job) |
| Resource unit | "slot" (rigid: map slot or reduce slot) | Container (RAM + CPU, flexible) |
| Frameworks supported | MapReduce only | MR, Spark, Tez, Flink, ... |
| Scalability | ~4 000 nodes | >10 000 nodes |
| Single point of failure | Yes (JobTracker) | RM has HA via ZooKeeper |

---

## 20. Likely exam questions — one-sentence answers

| Q | A |
|---|---|
| Define MapReduce. | A programming model for parallel processing of large datasets, where users write `Map(k₁,v₁)→list(k₂,v₂)` and `Reduce(k₂,list(v₂))→list(k₃,v₃)` and the framework handles distribution, sorting, and failure. |
| 7 phases of MR? | Input → Split → Map → Combine? → Shuffle → Sort → Reduce → Output. |
| What does the Combiner do? | A local mini-reducer at the Mapper that reduces shuffle traffic; must be commutative + associative. |
| Combiner vs Reducer? | Combiner runs locally before shuffle (optional, may run 0 or many times); Reducer runs after shuffle on grouped values (required). |
| How does Hadoop decide which Reducer gets which key? | Partitioner — by default `hash(key) % numReducers`. |
| What is Shuffle and Sort? | Shuffle = network transfer of mapper output to reducers; Sort = grouping incoming pairs by key at each reducer. |
| Roles in Hadoop 1? | Job Client submits, JobTracker schedules, TaskTrackers execute. |
| Roles in YARN? | ResourceManager allocates, NodeManagers run Containers, ApplicationMaster coordinates a single job. |
| Why was YARN introduced? | To split JobTracker's two jobs (resources + job lifecycle) so the cluster scales beyond ~4 000 nodes and supports non-MR frameworks. |
| What happens if a Mapper fails? | The framework retries it on another node, up to 4 times. |
| What is speculative execution? | Launching a duplicate of a slow task on another node so whichever finishes first wins. |
| Why won't MR rerun finished Reducers on node failure? | Reducer output is in HDFS (replicated, durable); Mapper output is on local disk and must be regenerated. |
| Where is intermediate map output stored? | On the **local disk** of the mapper's node, not HDFS. |
| What's a Container in YARN? | A bundle of RAM + CPU on a node, in which one task runs. |
| What's a Writable? | Hadoop's serialization interface — types like `Text`, `IntWritable` for efficient network/disk I/O. |
| What's `WritableComparable`? | A `Writable` that can also be sorted — required for keys. |
| Why Hadoop Streaming? | To write Mapper/Reducer in any language by reading stdin, writing stdout. |
| Limits of MapReduce? | Bad for iterative jobs, low-latency queries, streams, many small files, complex DAGs. |

---

## 21. Top "write a MapReduce" patterns (cheat sheet)

```
                        Pattern                  Mapper emits             Reducer does
─────────────────────────────────────────────────────────────────────────────────────
Counting                Word Count               (item, 1)                sum
Filtering + counting    Blue/Green only          (item, 1) if match       sum
Distribution / histo.   Word-length              (length(item), 1)        sum
Distinct count          Unique words per group   (group, item)            count(set)
Grouped sum             Spending per user        (user, amount)           sum
Grouped average         Avg amount per user      (user, (amount, 1))      sum/count
Top-K                   Top 10 most frequent     (item, 1)                sum, then sort (2nd job)
Inverted index          Search engine            (word, doc_id)           list(doc_ids)
Set intersection        Common friends           (pair, full_list)        intersect lists
Join                    Orders × Users           (key, (table, row))      group rows by key
```

---

## 22. The mental picture

```
                                  YARN (cluster brain)
           ┌─────────────────────────────────────────────────────┐
           │                                                     │
           │   ┌──────────────┐                                  │
           │   │ResourceMgr   │ ◀── client submits a job         │
           │   └──────┬───────┘                                  │
           │          │ allocates Containers                     │
           │   ┌──────▼───────┐                                  │
           │   │ApplicationMgr│ ◀── one per job                  │
           │   │ (per job)    │                                  │
           │   └──────┬───────┘                                  │
           │          │ asks NodeManagers to run tasks           │
           │   ┌──────▼───────┐  ┌──────────────┐               │
           │   │NodeManager   │  │NodeManager   │   ...         │
           │   │ ┌──────────┐ │  │ ┌──────────┐ │               │
           │   │ │Map Task  │ │  │ │Reduce Tsk│ │               │
           │   │ └──────────┘ │  │ └──────────┘ │               │
           │   └──────────────┘  └──────────────┘               │
           └─────────────────────────────────────────────────────┘
                                ▲
                                │ reads/writes blocks
                                ▼
        ┌──────────────────────────────────────────────────────┐
        │                       HDFS                            │
        │  NameNode (metadata)  ◀────▶  DataNodes (blocks)     │
        └──────────────────────────────────────────────────────┘
```

If you can re-draw this and explain **where your code runs (Container on a NodeManager)**, **where your data lives (HDFS blocks on DataNodes)**, and **why Hadoop tries to put the Container on the same machine as the block** — you have Unit 3.

---

*Made for: rajnikant@9series.com — BDA exam prep, PDEU.*
*Sources: Unit-3.1.pdf (≈108 slides — same deck as Unit-1.2) and mapreduce-codes.pdf (Word Count + Letter Count Java code), with YARN / advanced patterns / failure handling layered in so you can reason about real Hadoop, not just the slide highlights.*
