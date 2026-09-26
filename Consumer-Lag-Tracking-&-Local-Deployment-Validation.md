## Consumer Lag Tracking & Local Deployment Validation
To finalize your production implementation, we will deploy the final pieces of infrastructure: Kafka Lag Exporter to expose real-time consumer lag metrics to Prometheus, and a step-by-step validation guide to test the entire pipeline on your local machine.

------------------------------

## 1. Tracking Performance Lag with Kafka Lag Exporter

Consumer lag (the distance between the latest message written to a Kafka topic and the last message read by your consumer group) is the most critical metric for evaluating the health of an asynchronous system.
We can track this by adding Kafka Lag Exporter to the environment. It acts as a lightweight standalone exporter that securely exposes group metrics directly to your existing Prometheus instance.

## Step A: Create application.conf

In the folder named kafka-lag-exporter and add a configuration file named application.conf:


## Step B: Update docker-compose.yml

Add the Kafka Lag Exporter service definition block to your existing compose profile:


## Critical Prometheus Metrics to Monitor

Once running, you can create alerts or view dashboards for these three key Prometheus metrics at http://localhost:9090:

* kafka_consumergroup_lag: Total message lag per partition/topic for your Go consumer group (payment-processing-group).
* kafka_consumergroup_lag_seconds: Estimated time in seconds it will take for your Go consumer to catch up based on its current processing velocity.

------------------------------

## 2. Comprehensive Local Validation Playbook

Follow this clean, sequential validation guide on your local machine to verify that your Exactly-Once Semantics (EOS) and Change Data Capture pipeline are fully operational:

[Local Machine Setup Execution Sequence]

```
  1. Infrastructure Boot     2. Schema Ingestion        3. Debezium Binding       4. End-to-End Test
 ┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
 │  docker-compose up   │──>│  Apply SQL Outbox    │──>│ Register Connector   │──>│ Push Atomic Writes   │
 └──────────────────────┘   └──────────────────────┘   └──────────────────────┘   └──────────────────────┘
```

## Step 1: Initialize the Multi-Container Stack
Run the following command from your project root to download dependencies and boot your local environment:

docker-compose up -d --build

## Step 2: Establish the Outbox SQL Engine Schema
Connect to your local MySQL engine instance and create the table:


## Step 3: Register the Avro-Enabled Debezium Connection Blueprint
Submit your core connector JSON parameters directly into the Kafka Connect distributed cluster:


## Step 4: Verify End-to-End Exactly-Once Data Ingestion
Simulate a native dual-write event execution by adding a row to your outbox table:


## Step 5: Validate Log Capture Outputs
To confirm that your Go app successfully deserializes the Avro event, processes it exactly once, and tracks context tracing headers, inspect the live container log output stream:

docker-compose logs -f go-app

Expected log output confirmation:

[Trace Linked Ingestion] Verified Transaction Processing Event ID: tx_998877_xyz. Aggregate ref: acc_5511


