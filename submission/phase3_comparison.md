# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->45.0<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.007<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->2.5<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->6<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
Ranking: local 0.007 s < Spark 2.5 s < cloud MapReduce 45.0 s. The like-for-like pair is local vs cloud: the same word count on the same 60 documents. Locally it is pure CPU work on ~1 MB in one process. The cloud job spends almost all its time on overhead, not counting: Workflows scheduling, HTTP calls with OIDC tokens, Cloud Run cold starts, about 65 Cloud Storage reads/writes for the shuffle, the barrier waiting for the slowest mapper, and in my submitted --chaos 0.3 run, retries with exponential backoff. Spark does more work (two reduceByKeys and a join) on one machine in 2.5 s, so the computation itself is cheap: the cloud job's time goes to coordination, network and storage I/O.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
4 stages means 3 shuffles: the reduceByKey in term_freq, the reduceByKey in doc_freq, and the join in build_tfidf_rdd. My chaos run had 6 retries for 16 tasks, i.e. 22 attempts of which 6 failed (27%). That matches --chaos 0.3: each attempt fails with probability 0.3, so about 0.3/(1-0.3) = 0.43 retries per task, about 7 expected for 16 tasks.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
Transformations (lazy, they only extend the lineage): parallelize (source), flatMap and reduceByKey in term_freq, map and reduceByKey in doc_freq, map (to tf_by_term), join, and the final map to rows in build_tfidf_rdd. The only action is collect(). Running build_tfidf_rdd returned instantly: no task ran, Spark only recorded the DAG, which toDebugString printed. Calling collect made Spark cut the lineage into stages at the shuffles, schedule the tasks, run them and ship the rows to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
If the worker holding an output partition of the first reduceByKey (term_freq, read by stage 1) died, Spark would follow the lineage back to that shuffle boundary between stage 0 and stage 1. If stage 0's map outputs are still available it only re-runs the lost stage-1 task; if they were lost too, it re-runs only the stage-0 tasks (parallelize + flatMap) that produced them, then that one task. Other partitions and later shuffle outputs are reused, so nothing else is recomputed.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows, the mr-wordcount workflow (workflow.yaml): fan-out, barrier, retries.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The mr-worker Cloud Run function (main.py), one invocation per map or reduce task.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage, the <project>-eurecomgpt bucket: input splits, shuffle files and output partitions.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->partition() in mapreduce.py: zlib.crc32(word) % num_reducers, called by run_map in main.py.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The barrier is the end of the map_phase parallel step: a parallel step completes only when all its branches have finished, so reduce_phase, the next step, cannot start until the last map task returns.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
run_map reads its input split and overwrites its shuffle files (one per reducer, same name every time), and reduce overwrites its output partition, so running a task twice leaves the same files. A retry after a crash is therefore harmless. If run_map appended its pairs instead, a retried map would write its pairs twice, the reducers would read duplicates and the word counts would be inflated, so the result would no longer match the local reference.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
In the execution log some call_map and call_reduce steps show 503 responses followed by new attempts after a backoff, and in Logs Explorer the mr-worker requests with status 503 are the simulated worker crash entries: 6 in total. The job still SUCCEEDED in 45.0 s, slower than the normal run because of the retries, and the result was identical to the local reference (2221 words, identical: True).
<!--/answer-->
