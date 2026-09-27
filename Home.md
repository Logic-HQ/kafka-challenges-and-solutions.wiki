Click on any section below to expand the available blueprints and deep dives.


<details open>
<summary><h2>1. Dual-Write Challenge</h2></summary>
<br>

Dual-Write is High-Priority and most common challenge developers faced.

To solve the Dual-Write Problem where an application must update a MySQL database and publish an event to Kafka atomically, we have two primary architectural paths.


<details>
<summary><h2>Options: Outbox Pattern & Two-Phase Commit details</h2></summary>

Option A: The Transactional Outbox Pattern + CDC (Debezium)
Instead of your application trying to write to both places, it writes only to MySQL. The event is stored in a dedicated outbox table within the same database transaction as your business data. A Change Data Capture (CDC) engine then streams it to Kafka.


```
[Go App] ──(Single DB Tx)──> [ MySQL (Business Table + Outbox Table) ]
                                             │
                                     (Binary Log Stream)
                                             ▼
                                     [ Debezium / Kafka Connect ]
                                             │
                                             ▼
                                      [ Kafka Topic ]
``` 

- How it works: Your Go code opens a standard MySQL transaction (db.BeginTx()), updates your data table (e.g., orders), inserts a record into an outbox table, and commits. Because it’s a single database transaction, either both happen or neither does. Debezium reads MySQL’s binary log (binlog) asynchronously and guarantees at-least-once delivery to Kafka.

<br>

- Achieving EOS: Because Debezium guarantees at-least-once delivery, you configure Kafka producers with idempotence=true and design your downstream Go consumers to be idempotent (using the Outbox event ID to deduplicate messages).
- Pros: Minimal performance impact on the Go application; highly resilient; standard enterprise pattern.
- Cons: Requires additional infrastructure components (Kafka Connect / Debezium).


Option B: Kafka Native Transactions (Two-Phase Commit)
Your Go application orchestrates a distributed transaction between MySQL and Kafka directly, acting as a transaction coordinator.

```
                   ┌─── (1. Begin Tx) ───> [ MySQL DB ]
                   ├─── (2. Begin Tx) ───> [ Kafka Broker ]
[ Go Application ] ┼─── (3. Write Data) ──> [ MySQL & Kafka ]
                   └─── (4. Two-Phase Commit / Abort)
``` 
- How it works: Using a Kafka library that supports transactions (like confluent-kafka-go), the application initializes a Kafka transaction. It then starts a MySQL transaction. The app writes to MySQL and writes to Kafka. If both succeed, it commits the MySQL transaction, and then commits the Kafka transaction.
- Achieving EOS: Kafka brokers manage the transactional state markers (control batches) on the topic. Downstream consumers must be configured with isolation.level=read_committed so they ignore aborted transactions.

- **Pros:** No extra infrastructure (no Kafka Connect needed); everything is controlled directly in your Go code.

- **Cons:** Extremely complex to handle edge-case failures. If the Go app crashes after committing MySQL but before committing Kafka, your system enters an inconsistent state that requires manual or custom reconciliation code.

### Comparison Matrix

| Dimension	| Option A: Transactional Outbox (CDC)	| Option B: Kafka Native Transactions |
| :--- | :--- | :--- |
| Complexity in Go	| 🟢 Low (Standard DB transactions)	| 🔴 High (Orchestrating distributed state) |
| Infrastructure footprint	| 🟡 Medium (Requires Debezium/Connect)	| 🟢 Low (Just Go and Kafka) |
| Failure Recovery	| 🟢 Automatic (Handled by MySQL binlog)	| 🔴 Manual/Complex (Requires compensation logic) |
| Real-world Adoption	| 🏆 Industry Standard for Microservices	| Rare (Mostly used within Kafka Streams/Java) |

------
</details>

> ### [Dual Write Problem in Event‐Driven Architecture and How to Solve It](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Dual-Write-Problem-in-Event%E2%80%90Driven-Architecture-and-How-to-Solve-It)
> Master data consistency between relational databases and event streams without breaking microservice boundaries.

> ### [Achieving EOS Exactly‐Once Semantics](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Achieving-EOS-Exactly%E2%80%90Once-Semantics)
> A deep dive into transactional producers, consumer coordinate configurations, and processing guarantees.


## Data Integration & Patterns (CDC)


| Pattern / Tool | Resource Link | Focus Area |
| :--- | :--- | :--- |
| **Outbox Pattern** | [Transactional Outbox Pattern](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Transactional-Outbox-Pattern) | Relational Storage Integration |
| **Debezium CDC** | [Debezium CDC platform](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Debezium-CDC-platform) | Low-latency event streaming |
| **Resilience** | [Debezium Replica Fallback Blueprint](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Debezium-Replica-Fallback-Blueprint) | High Availability & Recovery |
| **Theory** | [ACID explanation](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/ACID-explanation) | Distributed Transaction Systems |



<b>Testing & Local Infrastructure Setup</b>

* **[Docker Compose environment EOP fpr Go app](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Docker-Compose-environment-EOP-fpr-Go-app)** — Spinning up multi-node local environments safely.
* **[Unit Testing the Idempotent Go Consumer with Mock Messages](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Unit-Testing-the-Idempotent-Go-Consumer-with-Mock-Messages)** — Writing isolated tests for exactly-once handlers.


<b>Observability & Operations</b>

* **[Consumer Lag Tracking & Local Deployment Validation](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Consumer-Lag-Tracking-&-Local-Deployment-Validation)** — Monitoring consumer performance and tuning offsets.
* **[To elevate this system & To trace transactions](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/To-elevate-this-system-&-To-trace-transactions)m)** — Implementing distributed tracing headers across streams.

<br>

---
</details>
