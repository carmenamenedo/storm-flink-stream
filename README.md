# ⚡ Real-Time Stream Processing with Apache Storm & Flink

Distributed stream processing project exploring **Apache Storm and Apache Flink**, focusing on real-time data processing, cluster architecture, windowing, checkpointing and fault tolerance.

Developed as part of my MSc in Big Data & Artificial Intelligence.

## 📌 Project Overview

This project compares two distributed stream processing frameworks through practical laboratory exercises.

The main objective is to understand how streaming applications are deployed, executed, monitored and recovered after failures.

The work includes:

- Deploying distributed streaming clusters with Docker Compose
- Running and monitoring a WordCount topology in Apache Storm
- Understanding workers, executors and tasks
- Processing continuous data streams with Flink SQL
- Performing time-windowed aggregations
- Configuring checkpoints
- Testing recovery after a TaskManager failure

## 🛠️ Technologies & Tools

- Apache Storm
- Apache Flink
- Flink SQL
- Docker
- Docker Compose
- Java
- Distributed Stream Processing
- Linux

## 🌪️ Part 1 — Apache Storm

### Cluster Deployment

The Storm environment was deployed using Docker Compose.

The cluster included:

- ZooKeeper
- Nimbus
- 2 Supervisors
- Storm UI

The initial configuration showed **2 supervisors and 4 available worker slots**.

### WordCount Topology

A WordCount topology was compiled and deployed to the cluster.

The execution was monitored through Storm UI.

**Observed results:**

| Metric | Value |
|---|---:|
| Workers | 2 |
| Executors | 7 |
| Tasks | 7 |
| Status | ACTIVE |

### Stream Grouping

The exercises explored how Storm distributes tuples between processing components.

The analysis compared the behavior of field-based grouping with shuffle grouping and its implications for word counting.

### Topology Rebalancing

The WordCount topology was rebalanced to study how Storm manages executor parallelism and task allocation.

## 🌊 Part 2 — Apache Flink

### Cluster Deployment

The Flink environment was deployed with Docker Compose.

**Observed configuration:**

- 2 TaskManagers
- 4 total task slots
- 2 slots per TaskManager

### Continuous Stream Processing

A continuously generated stream of click events was processed using Flink SQL.

The experiment demonstrated how unbounded data sources produce events continuously rather than terminating after a fixed number of records.

### Time Windows

Tumbling windows were used to aggregate click events over fixed time intervals.

The exercises explored:

- Event-time processing
- Tumbling windows
- Watermarks
- Window completion
- Aggregations by URL

### Checkpointing

A continuous streaming job was configured with periodic checkpoints.

The experiment recorded:

- **16 completed checkpoints**
- No failed checkpoints at the observed moment
- Latest checkpoint size: **9.02 KB**
- Latest checkpoint duration: **49 ms**

### Fault Tolerance & Recovery

A TaskManager container was deliberately stopped to observe the behavior of the running streaming job.

**Observed result:**

The job recovered and returned to `RUNNING` state.

Flink reported a restoration from **checkpoint ID 96**.

This experiment demonstrated Flink's ability to recover stateful streaming applications after a component failure.

## 🔄 Apache Storm vs Apache Flink

| Feature | Apache Storm | Apache Flink |
|---|---|---|
| Processing model | Stream processing | Stream processing |
| Main coordination component | Nimbus | JobManager |
| Execution components | Supervisors / Workers | TaskManagers |
| Time windows | Application logic | Declarative Flink SQL windows |
| State recovery in this lab | Local counters may be lost | Checkpoint-based restoration |

The comparison highlights the importance of state management and fault tolerance in distributed streaming applications.

## 📂 Project Structure

```text
storm-flink-stream-processing/
├── README.md
└── storm_flink_lab_report.pdf
```

The PDF contains the laboratory report, explanations, execution screenshots and observed results.

## 🎯 Learning Objectives

Through this project I practiced:

- Distributed stream processing
- Cluster deployment with Docker Compose
- Apache Storm architecture
- Storm topologies and stream grouping
- Apache Flink architecture
- Flink SQL
- Event-time processing
- Tumbling windows and watermarks
- Stateful stream processing
- Checkpointing
- Fault tolerance and recovery
- Monitoring distributed applications

## 🧠 Key Takeaway

This project demonstrates that distributed streaming systems must not only process continuous data efficiently but also manage state and recover from failures.

The most relevant experiment was the recovery of a Flink job after stopping a TaskManager, restoring its state from a completed checkpoint and returning to `RUNNING`.

## 👩‍💻 Author

Developed as part of my MSc in Big Data & Artificial Intelligence.
