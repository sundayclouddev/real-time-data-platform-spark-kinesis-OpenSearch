# real-time-data-platform-spark-kinesis-OpenSearch

##  Overview
A scalable real-time data streaming platform built using Apache Spark, Amazon Kinesis, and OpenSearch. 
This project Architecture demonstrates how to ingest, process, and analyze high-velocity streaming data with low latency, enabling real-time insights and search capabilities. 
It includes end-to-end pipeline design, stream processing logic, and indexing for fast querying and visualization, making it ideal for use cases like log analytics, 
event monitoring, and real-time dashboards.


---

##  Architecture

Streaming Source → Kinesis → Spark (EMR) → Kinesis Firehose → OpenSearch → Visualization

---

## Tech Stack

- Streaming: Amazon Kinesis
- Processing: Apache Spark (PySpark on EMR)
- Storage & Delivery: Kinesis Firehose
- Analytics: OpenSearch
- Visualization: Kibana
- Language: Python

---

## Data Flow

1. Streaming data is ingested into Kinesis Data Streams
2. Spark Streaming processes data on EMR
3. Transformed data is pushed to Firehose
4. Firehose delivers data into OpenSearch
5. Data is visualized in real-time dashboards

---

## Key Features

- Real-time data processing pipeline
- Distributed data transformations using Spark
- Scalable ingestion and processing
- Fault-tolerant streaming architecture
- Near real-time analytics

---

## Improvements (Future Work)

- Add monitoring with CloudWatch
- Implement schema validation
- Add data quality checks
- Integrate alerting system

---

## What I Learned

- Designing streaming architectures
- Handling real-time data with Spark
- Scaling distributed systems on AWS
