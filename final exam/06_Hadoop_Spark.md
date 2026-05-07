# Lab 12 — Hadoop & Apache Spark
### Distributed Big Data Processing

---

## Theory

### What is Hadoop?

Apache Hadoop is an open-source framework for **distributed storage and processing** of very large datasets across clusters of machines. It was inspired by Google's GFS (2003) and MapReduce (2004) papers.

**Two core components:**

| Component | Role |
|---|---|
| **HDFS** (Hadoop Distributed File System) | Stores large files by splitting them into blocks (128 MB default) and replicating each block across multiple DataNodes for fault tolerance |
| **MapReduce** | Processing model: transform data (Map), then aggregate (Reduce) |

**Cluster roles:**

```
NameNode (Master)  ←— tracks metadata, block locations
    ├── DataNode 1  [Block A, Block C]
    ├── DataNode 2  [Block A, Block B]   ← replicated
    └── DataNode 3  [Block B, Block C]
```

### What is Apache Spark?

Spark is a **unified analytics engine** that keeps data **in memory** across operations, making it 10–100× faster than Hadoop MapReduce for iterative workloads.

| Dimension | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Speed | Disk-based (slow for iteration) | In-memory (fast) |
| API | Java, verbose | Python, Scala, R, SQL |
| Best for | One-pass ETL on huge data | ML, streaming, SQL, iterative |
| Fault tolerance | Disk checkpointing | RDD lineage (recompute from source) |

### Key Spark Concepts

| Term | Meaning |
|---|---|
| **RDD** | Resilient Distributed Dataset — immutable, partitioned collection across the cluster |
| **DataFrame** | RDD with named columns and a schema (like a distributed Pandas DataFrame) |
| **Transformation** | Lazy operation on RDD/DataFrame (e.g., `filter`, `map`) — NOT executed until an action |
| **Action** | Triggers actual computation (e.g., `count`, `collect`, `show`) |
| **DAG** | Directed Acyclic Graph — Spark builds this from your transformations and only executes on an action |
| **Driver** | Main program coordinating the job |
| **Executor** | Worker process running tasks on cluster nodes |

---

## Hadoop — HDFS Commands

These are shell commands run inside the NameNode container.

### `hdfs dfs -mkdir -p /path`

```bash
hdfs dfs -mkdir -p /user/student/input
```

**What it does:** Creates a directory in HDFS (and parent directories with `-p`).  
**When to use:** Before uploading files — HDFS directories must exist first.

---

### `hdfs dfs -put localfile /hdfs/path`

```bash
hdfs dfs -put /tmp/hello.txt /user/student/input/
```

**What it does:** Uploads a local file to HDFS.  
**When to use:** Moving input data from the local filesystem into the distributed store before running a MapReduce or Spark job.

---

### `hdfs dfs -get /hdfs/path localfile`

```bash
hdfs dfs -get /user/student/output/part-r-00000 /tmp/result.txt
```

**What it does:** Downloads a file from HDFS to the local filesystem.

---

### `hdfs dfs -cat /hdfs/path`

```bash
hdfs dfs -cat /user/student/input/hello.txt
```

**What it does:** Prints the contents of an HDFS file to stdout.  
**When to use:** Quick inspection of HDFS files.

---

### `hdfs dfs -ls /path`

```bash
hdfs dfs -ls /user/student/
```

**What it does:** Lists files and directories at the given HDFS path.

---

### `hdfs dfs -rm -r /path`

```bash
hdfs dfs -rm -r /user/student/output
```

**What it does:** Recursively deletes an HDFS directory.  
**Important:** Hadoop refuses to overwrite an existing output directory — always delete it before re-running a job.

---

### `hdfs fsck /path -files -blocks -locations`

```bash
hdfs fsck /user/student/input/hello.txt -files -blocks -locations
```

**What it does:** Reports how a file is stored — how many blocks, which DataNodes hold each block.  
**When to use:** Verifying replication and block distribution.

---

### `hdfs dfs -du -h /path`

```bash
hdfs dfs -du -h /user/student/
```

**What it does:** Shows disk usage (human-readable with `-h`).

---

## Hadoop — Running MapReduce

### Run Built-in WordCount

```bash
EXAMPLES_JAR=$(find /opt/hadoop -name "hadoop-mapreduce-examples*.jar" | head -1)

hadoop jar $EXAMPLES_JAR wordcount \
  /user/student/input \
  /user/student/output/wordcount
```

**What it does:** Runs the bundled WordCount MapReduce program on the input directory and writes results to the output directory.  
**Output file:** `part-r-00000` (one file per reducer).

---

### Run Hadoop Streaming (Python MapReduce)

```bash
STREAMING_JAR=$(find /opt/hadoop -name "hadoop-streaming*.jar" | head -1)

hadoop jar $STREAMING_JAR \
  -files /jobs/mapper.py,/jobs/reducer.py \
  -mapper  "python3 mapper.py" \
  -reducer "python3 reducer.py" \
  -input   /user/student/input/corpus.txt \
  -output  /user/student/output
```

**What it does:** Runs your Python mapper and reducer as a MapReduce job. Hadoop pipes data through stdin/stdout.  
**Pattern:** Mapper reads lines from stdin, emits `key\tvalue` pairs. Reducer reads sorted `key\tvalue` pairs from stdin, emits `key\ttotal`.

---

### MapReduce Pattern — Word Count

```
Input line: "apache hadoop is great"

MAPPER emits (tab-separated):
  apache  1
  hadoop  1
  is      1
  great   1

SHUFFLE & SORT (automatic, done by Hadoop):
  apache  [1, 1]   ← all "apache" values together
  hadoop  [1]
  ...

REDUCER receives sorted key-value groups, emits:
  apache  2
  hadoop  1
  ...
```

**mapper.py pattern:**
```python
import sys, re
for line in sys.stdin:
    for word in re.findall(r'[a-z]+', line.strip().lower()):
        print(f"{word}\t1")
```

**reducer.py pattern:**
```python
import sys
current_word, count = None, 0
for line in sys.stdin:
    word, n = line.strip().split('\t', 1)
    if word == current_word:
        count += int(n)
    else:
        if current_word: print(f"{current_word}\t{count}")
        current_word, count = word, int(n)
if current_word: print(f"{current_word}\t{count}")
```

---

## Spark — SparkContext and SparkSession

### `SparkSession.builder.appName(...).getOrCreate()`

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("MyApp") \
    .master("spark://spark-master:7077") \
    .getOrCreate()

sc = spark.sparkContext   # Access the underlying SparkContext
```

**What it does:** Creates or retrieves the main entry point to Spark.  
**`appName`:** Name shown in the Spark UI.  
**`master`:** Where to run — use `"local"` for single machine, `"spark://host:port"` for a cluster.  
**`getOrCreate()`:** Returns existing session if one exists, creates if not.

---

## Spark — Creating RDDs

### `sc.parallelize(collection)`

```python
numbers = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
numbers = sc.parallelize([1, 2, 3, 4, 5], numSlices=4)  # 4 partitions
```

**What it does:** Creates an RDD from a Python collection (list, range).  
**When to use:** Converting local Python data into a distributed RDD for parallel processing.

---

### `sc.textFile(path)`

```python
lines = sc.textFile("file:///data/hello.txt")
lines = sc.textFile("hdfs://namenode:9000/user/student/input/")
```

**What it does:** Reads a text file (or directory of files) into an RDD of strings, one element per line.  
**When to use:** Loading text input for MapReduce-style processing.

---

## Spark — RDD Transformations (Lazy)

Transformations do NOT run immediately. Spark builds a DAG and executes when an action is called.

### `.map(function)`

```python
squares = numbers.map(lambda x: x ** 2)
# [1, 4, 9, 16, 25, ...]
pairs = words.map(lambda word: (word, 1))
# [("hadoop", 1), ("spark", 1), ...]
```

**What it does:** Applies a function to every element, producing a new RDD of the same size.  
**When to use:** Transforming each element — squaring, parsing, adding a key to a value.  
**Corresponds to:** The **Map** parallel skeleton.

---

### `.filter(function)`

```python
evens = numbers.filter(lambda x: x % 2 == 0)
long_words = words.filter(lambda w: len(w) > 5)
```

**What it does:** Keeps only elements for which the function returns `True`.  
**When to use:** Removing elements that don't match a condition.

---

### `.flatMap(function)`

```python
words = lines.flatMap(lambda line: line.lower().split())
# lines: ["hello world", "foo bar"] → ["hello", "world", "foo", "bar"]
```

**What it does:** Like `.map()` but the function returns a list — the results are flattened into a single RDD.  
**When to use:** Splitting lines into words (the key step in word count). Anytime one input element should produce multiple outputs.

---

### `.reduceByKey(function)`

```python
word_counts = pairs.reduceByKey(lambda a, b: a + b)
# [("hadoop", 1), ("spark", 1), ("hadoop", 1)] → [("hadoop", 2), ("spark", 1)]
```

**What it does:** Groups elements by key and combines the values for each key using the function. Works on RDDs of `(key, value)` pairs.  
**When to use:** Aggregating per key — word count, sum per category, count per user.  
**Performance:** More efficient than `groupByKey().mapValues(sum)` because it reduces data locally before shuffling across the network.

---

### `.sortBy(function, ascending=True)`

```python
word_counts.sortBy(lambda pair: pair[1], ascending=False)
# Sort by count, highest first
```

**What it does:** Sorts the RDD by the key returned by the function.  
**When to use:** Ordering output — top-N results, ranked lists.

---

### **[BEGINNER EXTRA]** `.distinct()`

```python
unique_words = words.distinct()
```

**What it does:** Removes duplicate elements from the RDD.

---

### **[BEGINNER EXTRA]** `.union(other_rdd)`

```python
combined = rdd1.union(rdd2)
```

**What it does:** Merges two RDDs into one (does not remove duplicates).

---

## Spark — RDD Actions (Trigger Computation)

### `.collect()`

```python
result = squares.collect()
# Returns: [1, 4, 9, 16, 25, ...]  ← Python list on driver
```

**What it does:** Brings all elements from the distributed RDD to the driver (your machine) as a Python list.  
**Warning:** Only use on small datasets. Calling `.collect()` on a 100 GB RDD will crash your driver with an out-of-memory error.

---

### `.count()`

```python
n = lines.count()   # Returns total number of elements as int
```

**What it does:** Returns the total number of elements in the RDD. This is an action — it triggers computation.

---

### `.take(n)`

```python
first_five = words.take(5)
# Returns: ["the", "quick", "brown", "fox", "jumps"]
```

**What it does:** Returns the first `n` elements as a Python list. Faster and safer than `.collect()` for inspection.

---

### `.reduce(function)`

```python
total = numbers.reduce(lambda a, b: a + b)
# Computes: ((1+2)+3)+4)... = 55
```

**What it does:** Reduces the entire RDD to a single value using the binary function. The function must be commutative and associative.  
**When to use:** Computing a global aggregate without keys — total sum, product.

---

### `.cache()` / `.persist()`

```python
word_counts.cache()   # Store in memory after first computation
word_counts.count()   # First action — computes AND caches
word_counts.take(10)  # Second action — reads from cache, instant
```

**What it does:** Marks the RDD to be kept in memory after it is first computed. Without caching, Spark recomputes the entire lineage every time you call an action.  
**When to use:** When you will use the same RDD multiple times (e.g., ML iterative training, multiple queries on the same dataset).

---

## Spark — DataFrames

DataFrames have named columns, a schema, and a SQL-compatible query optimizer (Catalyst) that often makes them faster than raw RDDs.

### `spark.createDataFrame(data, schema)`

```python
data = [("Alice", 29, "Engineering"), ("Bob", 34, "Marketing")]
schema = ["name", "age", "department"]
df = spark.createDataFrame(data, schema)
```

**What it does:** Creates a DataFrame from a Python list of tuples.

---

### `spark.read.csv(path, header=True, inferSchema=True)`

```python
df = spark.read.csv(
    "hdfs://namenode:9000/user/student/data.csv",
    header=True,
    inferSchema=True
)
```

**What it does:** Reads a CSV file into a DataFrame.  
**`header=True`:** Use the first row as column names.  
**`inferSchema=True`:** Automatically detect column types (int, float, string).

---

### `df.show(n=20)`

```python
df.show()         # First 20 rows
df.show(5)        # First 5 rows
df.show(5, truncate=False)  # Full column values (no truncation)
```

**What it does:** Prints the first `n` rows to stdout in a table format. This is an action.

---

### `df.printSchema()`

```python
df.printSchema()
# root
#  |-- name: string (nullable = true)
#  |-- age: integer (nullable = true)
```

**What it does:** Prints the column names and their data types.

---

### `df.select("col1", "col2")` / `df.select(col("name"))`

```python
from pyspark.sql.functions import col

df.select("name", "department").show()
df.select(col("age") * 2).show()   # Computed column
```

**What it does:** Returns a new DataFrame with only the specified columns (or computed expressions).

---

### `df.filter(condition)` / `df.where(condition)`

```python
from pyspark.sql.functions import col

df.filter(col("age") > 30).show()
df.filter("age > 30").show()   # SQL-style string also works
```

**What it does:** Keeps only rows matching the condition.

---

### `df.groupBy("col").agg(...)`

```python
from pyspark.sql.functions import count, avg

df.groupBy("department").agg(
    count("*").alias("headcount"),
    avg("age").alias("avg_age")
).show()
```

**What it does:** Groups rows by one or more columns and computes aggregate functions.  
**Common aggregations:** `count("*")`, `avg("col")`, `sum("col")`, `max("col")`, `min("col")`.

---

### `df.createOrReplaceTempView("name")` + `spark.sql(...)`

```python
df.createOrReplaceTempView("employees")

spark.sql("""
    SELECT department, AVG(age) AS avg_age
    FROM employees
    GROUP BY department
    ORDER BY avg_age DESC
""").show()
```

**What it does:** Registers the DataFrame as a temporary SQL table, then runs standard SQL on it.  
**When to use:** When SQL is more readable than chained transformations, or when re-using existing SQL knowledge.

---

### `df.withColumn("new_col", expression)`

```python
from pyspark.sql.functions import col

df = df.withColumn("study_x_attendance",
                   col("study_hours") * col("attendance"))
```

**What it does:** Adds a new column (or replaces an existing one) with the given expression.  
**When to use:** Feature engineering — creating derived features from existing columns.

---

### `df.randomSplit([0.8, 0.2], seed=42)`

```python
train_df, test_df = df.randomSplit([0.8, 0.2], seed=42)
```

**What it does:** Randomly splits a DataFrame into multiple DataFrames by approximate proportions.  
**When to use:** Creating train/test splits for machine learning.

---

## Spark MLlib

MLlib provides scalable ML algorithms that run across the cluster.

### `VectorAssembler`

```python
from pyspark.ml.feature import VectorAssembler

assembler = VectorAssembler(
    inputCols=["study_hours", "attendance", "prev_score"],
    outputCol="raw_features"
)
```

**What it does:** Combines multiple numeric columns into a single vector column that ML algorithms require.  
**When to use:** Always — ML algorithms in Spark expect features as a single vector, not separate columns.

---

### `StandardScaler`

```python
from pyspark.ml.feature import StandardScaler

scaler = StandardScaler(
    inputCol="raw_features",
    outputCol="features",
    withMean=True,   # Subtract mean (zero-center)
    withStd=True     # Divide by std dev (unit variance)
)
```

**What it does:** Normalizes features to zero mean and unit variance. Each feature column is scaled independently.  
**When to use:** Before logistic regression, SVM, or any distance-based algorithm. Without scaling, features with large ranges dominate.

---

### `LogisticRegression`

```python
from pyspark.ml.classification import LogisticRegression

lr = LogisticRegression(
    featuresCol="features",   # Input column (vector)
    labelCol="passed",        # Target column (0 or 1)
    maxIter=100,              # Max training iterations
    regParam=0.01             # L2 regularization strength
)
```

**What it does:** Defines a logistic regression classifier (for binary classification).  
**`regParam`:** Regularization — higher values prevent overfitting but may underfit.

---

### `Pipeline`

```python
from pyspark.ml import Pipeline

pipeline = Pipeline(stages=[assembler, scaler, lr])
model = pipeline.fit(train_df)    # Train all stages sequentially
predictions = model.transform(test_df)  # Apply all stages to test data
```

**What it does:** Chains multiple stages (Transformers + Estimators) into one reusable object. `.fit()` trains all Estimator stages. `.transform()` applies the trained pipeline to new data.  
**When to use:** Always in ML — keeps preprocessing and modeling together, prevents data leakage, makes `spark-submit` cleaner.

---

### `BinaryClassificationEvaluator`

```python
from pyspark.ml.evaluation import BinaryClassificationEvaluator

evaluator = BinaryClassificationEvaluator(
    labelCol="passed",
    rawPredictionCol="rawPrediction",
    metricName="areaUnderROC"
)
auc = evaluator.evaluate(predictions)
```

**What it does:** Evaluates a binary classifier's predictions using AUC-ROC (area under the ROC curve).  
**AUC-ROC:** 0.5 = random guessing, 1.0 = perfect classifier. Above 0.9 = excellent.

---

### `MulticlassClassificationEvaluator`

```python
from pyspark.ml.evaluation import MulticlassClassificationEvaluator

acc_eval = MulticlassClassificationEvaluator(
    labelCol="passed",
    predictionCol="prediction",
    metricName="accuracy"
)
accuracy = acc_eval.evaluate(predictions)
```

**What it does:** Evaluates classifier accuracy, F1 score, etc.  
**Common `metricName` values:** `"accuracy"`, `"f1"`, `"weightedPrecision"`, `"weightedRecall"`.

---

## Running Spark Jobs

### Interactive Shell

```bash
pyspark --master spark://spark-master:7077
```

Launches an interactive Python shell with `sc` (SparkContext) and `spark` (SparkSession) pre-defined.

---

### `spark-submit`

```bash
spark-submit \
  --master spark://spark-master:7077 \
  --executor-memory 512m \
  --executor-cores 1 \
  --total-executor-cores 2 \
  /jobs/spark_ml.py
```

**What it does:** Submits a Python script as a Spark job to the cluster.  
**Key options:**
- `--master` — where to run
- `--executor-memory` — RAM per executor
- `--executor-cores` — CPU cores per executor
- `--total-executor-cores` — total cores across all executors

---

## Quick Reference

### HDFS Commands

| Command | Purpose |
|---|---|
| `hdfs dfs -mkdir -p /path` | Create directory |
| `hdfs dfs -put localfile /hdfs/path` | Upload file |
| `hdfs dfs -get /hdfs/path localfile` | Download file |
| `hdfs dfs -cat /path` | Print file contents |
| `hdfs dfs -ls /path` | List directory |
| `hdfs dfs -rm -r /path` | Delete recursively |
| `hdfs fsck /path -blocks` | Check block info |

### Spark Operations

| Operation | Type | Purpose |
|---|---|---|
| `sc.parallelize(list)` | Create RDD | From local collection |
| `sc.textFile(path)` | Create RDD | From file |
| `.map(f)` | Transform | Apply f to every element |
| `.filter(f)` | Transform | Keep elements where f is True |
| `.flatMap(f)` | Transform | Map then flatten |
| `.reduceByKey(f)` | Transform | Aggregate per key |
| `.sortBy(f)` | Transform | Sort by key |
| `.collect()` | Action | Bring all to driver |
| `.count()` | Action | Count elements |
| `.take(n)` | Action | First n elements |
| `.reduce(f)` | Action | Single value aggregate |
| `.cache()` | Persist | Store in memory |
| `df.show()` | Action | Print DataFrame |
| `df.filter(cond)` | Transform | Filter rows |
| `df.groupBy().agg()` | Transform | Group + aggregate |
| `df.withColumn(name, expr)` | Transform | Add/replace column |
| `spark.sql("SELECT ...")` | Action | Run SQL |
| `VectorAssembler` | Feature | Combine columns to vector |
| `StandardScaler` | Feature | Normalize features |
| `LogisticRegression` | Model | Binary classifier |
| `Pipeline.fit(data)` | Train | Train all stages |
| `model.transform(data)` | Predict | Apply trained pipeline |
