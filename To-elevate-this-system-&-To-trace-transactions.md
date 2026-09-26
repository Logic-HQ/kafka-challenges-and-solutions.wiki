To elevate this system to a true production-grade platform, we will implement Confluent Schema Registry integration with Avro serialization for strict schema verification, and add OpenTelemetry (OTel) tracing.
Using Avro prevents breaking downstream systems because any event with unapproved columns or data types is caught directly at the database engine or the Debezium level. OpenTelemetry links your Go application's local MySQL transaction with the background Debezium capture and the ultimate Go consumer process using a shared context trace ID.

------------------------------

## 1. Updated docker-compose.yml Architecture
We need to add two more system layers to your multi-container environment: the Confluent Schema Registry and an OpenTelemetry Collector (paired with a Jaeger visual backend UI).
Replace your docker-compose.yml file with this configuration:

FILE:
[docker-compose-otel.yml](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/docker-compose-otel.yml)

------------------------------

## 2. Updating Debezium to Emit Verified Avro
When configuring Debezium via curl, you must tell it to stop emitting JSON string blocks and instead use the Confluent Avro Converter. It will auto-register your Outbox fields inside the Schema Registry.
Submit this configuration instead to activate the Avro-enabled engine:

FILE:
[debezium-connector.sh](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/debezium-connector.sh)

------------------------------

## 3. OpenTelemetry and Avro-Safe Go Consumer
This modified consumer performs two advanced tasks:

   1. It reads the unique Confluent Avro Wire Format Header (the first 5 bytes of a Kafka message representing the Confluent magic byte and Schema ID) and cleanly deserializes the data using high-speed Avro binding.
   2. It extracts W3C Trace Context headers from the Kafka message headers, allowing you to link your application spans together inside Jaeger.

Update your main.go file with this pattern:

FILE:
[consumer_avro_otel.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/kafka/outbox_events/consumer_avro_otel.go)

------------------------------

## How to trace transactions in production

   1. How the Trace ID bridges the divide: When you save your transactional outbox records inside Go using db.BeginTx(), you should record your active trace identifier into a column named trace_parent inside your outbox_events table (e.g. 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01).
   2. Debezium Forwards Spans: Since Debezium reads the entire database row including your custom trace_parent column, it packages this metadata header directly into your Kafka record attributes.
   3. Inspect inside Jaeger: Open up http://localhost:16686 to access the visual tracing interface. You can track exactly how long it took from the moment your MySQL transaction committed to the millisecond your consumer cluster parsed and validated the payload!

------------------------------


To guarantee that your production system remains resilient over time, we will tackle two essential aspects of maintaining long-term stability: Safe Avro Schema Evolution and a Highly Available (HA) Debezium Failover Setup.

------------------------------

## 1. Handling Safe Avro Schema Evolution
When your Go microservices evolve, you will inevitably need to modify your database tables (e.g., adding or removing fields from the outbox_events table). If done improperly, this will instantly break downstream consumers.
Confluent Schema Registry defaults to a BACKWARD compatibility mode, but for decoupled asynchronous systems using the Outbox pattern, FULL compatibility is the industry standard.

## The Compatibility Strategies

| Strategy | Rule | Downstream Go Impact |
|---|---|---|
| BACKWARD | Consumers with the new schema can read data written with the old schema. | You must update your Go consumers first before updating the database schema/Debezium. |
| FORWARD | Consumers with the old schema can read data written with the new schema. | You must update Debezium/Database first before updating your Go consumers. |
| FULL | Rules of both BACKWARD and FORWARD are met simultaneously. | You can deploy Go consumers or Database updates in any order without service interruption. |


## Implementing a Smooth Schema Update (e.g., Adding a tenant_id field)

To safely add a new field to your system under FULL compatibility, follow these three rules:

   1. Always Provide Defaults: New fields must have a default value defined in the Avro schema, or they must be nullable.
   2. Never Rename Existing Fields: Instead, add a new field and deprecate the old one.

## Step A: Update the Schema Registry Policy to FULL

Execute this command against your local Schema Registry endpoint to enforce full compatibility constraints on your topic:

```bash
curl -X PUT -H "Content-Type: application/json" \
  --data '{"compatibility": "FULL"}' \
  http://localhost:8081/config/mysql_cluster.bank_services.outbox_events-value
```

## Step B: Write the Evolved Schema in Go

In your Go consumer, update your embedded schema text literal to include the new field. Crucially, include "default": "" so that if the consumer reads an old message lacking this field, it won't crash:

 evolvedAvroSchemaLiteral 

[consumer_avro_otel.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/kafka/outbox_events/consumer_avro_otel.go)

------------------------------

## 2. Debezium Active Failover Architecture

Because Debezium functions as a continuous log-tailing stream processor, running multiple instances of the same connector pointing to a single MySQL instance can lead to duplicate events or race conditions.
To achieve high availability safely, Debezium relies on Kafka Connect Distributed Mode.

```
                           ┌──────────────────────────────────┐
                           │      Kafka Connect Cluster       │
                           │                                  │
┌──────────┐   Binlog      │  ┌──────────────┐                │     Structured Avro
│ MySQL DB │ ─────────────>│  │Debezium Task │ (Active Node)  │───────────────────> ┌───────────┐
└──────────┘               │  └──────────────┘                │                     │Kafka Topic│
                           │         │ (Automatic Failover)   │                     └───────────┘
                           │         ▼                        │
                           │  ┌──────────────┐                │
                           │  │Debezium Task │ (Standby Node) │
                           │  └──────────────┘                │
                           └──────────────────────────────────┘

```

## How Distributed Failover Operates

   1. You run a cluster of Kafka Connect containers (e.g., 3 instances).
   2. When you submit your configuration JSON via the REST API, Kafka Connect elects a single active worker node to spin up the Debezium task and tail the MySQL binlog.
   3. The remaining two worker nodes remain idle as standby nodes for that specific task.
   4. The Offsets Topic Safeguard: Debezium constantly records its exact position in the MySQL binlog (the current binlog filename and byte offset position) inside a dedicated internal Kafka topic (my_connect_offsets).
   5. Failover Execution: If the node running the active Debezium task crashes, the underlying Kafka coordinator immediately detects the loss of heartbeat. It seamlessly migrates the Debezium connector task to a standby node. This new node reads the latest offset position from the Kafka topic and safely resumes tailing the MySQL binlog right where the failed node left off.

## Realizing a Multi-Node HA Deployment via Docker Compose

To test this distributed, self-healing capability locally, expand your architecture by running two separate Kafka Connect worker nodes sharing the exact same cluster properties.
Append this setup to your docker-compose.yml:

FILE:
[docker-compose-distributed-workers.yml](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/docker-compose-distributed-workers.yml)

With this architecture in place, you can simulate a production infrastructure failure by forcing a hard shutdown on one of the nodes:


[simulate-infrastructure-failure.sh](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/simulate-infrastructure-failure.sh)

If you watch the log streams on debezium-node-2, you will see it automatically perform a cluster rebalance, claim ownership of the tracking configuration, parse the recorded offset topic, and seamlessly take over reading your MySQL binlog with zero data loss or manual intervention.