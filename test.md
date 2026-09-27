# Kafka Challenges & Their Solutions

Click on any section below to expand the available blueprints and deep dives.


<details>
<summary><h2>1. Dual-Write Challenge</h2></summary>
<br>

Dual-Write is High-Priority and most common challenge developers faced.

To solve the Dual-Write Problem where an application must update a MySQL database and publish an event to Kafka atomically, we have two primary architectural paths.


> ### [Dual Write Problem in Event‐Driven Architecture and How to Solve It](https://github.com)
> Master data consistency between relational databases and event streams without breaking microservice boundaries.

> ### [Achieving EOS Exactly‐Once Semantics](https://github.com)
> A deep dive into transactional producers, consumer coordinate configurations, and processing guarantees.


## Data Integration & Patterns (CDC)


| Pattern / Tool | Resource Link | Focus Area |
| :--- | :--- | :--- |
| **Outbox Pattern** | [Transactional Outbox Pattern](https://github.com) | Relational Storage Integration |
| **Debezium CDC** | [Debezium CDC platform](https://github.com) | Low-latency event streaming |
| **Resilience** | [Debezium Replica Fallback Blueprint](https://github.com) | High Availability & Recovery |
| **Theory** | [ACID explanation](https://github.com) | Distributed Transaction Systems |



<b>Testing & Local Infrastructure Setup</b>

* **[Docker Compose environment EOP fpr Go app](https://github.com)** — Spinning up multi-node local environments safely.
* **[Unit Testing the Idempotent Go Consumer with Mock Messages](https://github.com)** — Writing isolated tests for exactly-once handlers.


<b>Observability & Operations</b>

* **[Consumer Lag Tracking & Local Deployment Validation](https://github.com)** — Monitoring consumer performance and tuning offsets.
* **[To elevate this system & To trace transactions](https://github.com)** — Implementing distributed tracing headers across streams.

<br>

---
</details>



