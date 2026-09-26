# Debezium

Debezium is an open-source, log-based Change Data Capture (CDC) platform that captures row-level changes (inserts, updates, deletes) in your database as they happen and streams them into event brokers like Apache Kafka.

When building applications using Go and MySQL, Debezium solves the Dual-Write Problem and establishes a foundation for [Exactly-Once Semantics (EOS)](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Achieving-EOS-Exactly%E2%80%90Once-Semantics) by fundamentally changing how data leaves your application.


## How Debezium Works with MySQL
Instead of your Go application writing to two places, it only writes to MySQL. 

```
[Go Application]
       │ (Single local transaction)
       ▼
 ┌──────────┐
 │ MySQL DB │ ──(Appends to)──> [ Binlog ]
 └──────────┘                      │
                                   ▼
                            ┌──────────────┐
                            │ Debezium CDC │
                            └──────────────┘
                                   │ (Streams event)
                                   ▼
                            ┌──────────────┐
                            │ Apache Kafka │
                            └──────────────┘

```

   1. Log Tailing: Every committed write in MySQL is written to its replication log (binlog) for crash recovery.
   2. Non-Invasive Capture: [Debezium](https://debezium.io/) acts as a replica, reading the raw MySQL binlog asynchronously. 
   It does not poll your SQL tables, ensuring zero query overhead. 
   3. Structured Ingestion: Debezium transforms these raw bytes into structured JSON or Avro events (detailing the exact "before" and "after" state of the row) and publishes them to dedicated Kafka topics.

------------------------------

## Solving the Dual-Write Problem using the Transactional Outbox Pattern

To cleanly solve the dual-write flaw using your Go and MySQL stack, you should combine Debezium with the Transactional Outbox Pattern.

## Step 1: Create an Outbox Table

In your MySQL database, create an explicit table designated for events:

```sql
CREATE TABLE outbox_events (
    id VARCHAR(36) PRIMARY KEY,
    aggregate_type VARCHAR(255) NOT NULL,
    aggregate_id VARCHAR(255) NOT NULL,
    event_type VARCHAR(255) NOT NULL,
    payload JSON NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Step 2: Write Atomic Go Code

In your Go application, use a native MySQL local transaction to write your business data and your outbox event at the same exact time. Because it is a single database transaction, it either completely succeeds or rolls back safely as one unit:

```go
tx, err := db.BeginTx(ctx, nil)if err != nil {
    return err
}defer tx.Rollback() // Safe rollback if anything fails execution
// 1. Update your business table
_, err = tx.ExecContext(ctx, "UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, accountID)if err != nil {
    return err
}
// 2. Insert corresponding event into the outbox table in the SAME transaction
_, err = tx.ExecContext(ctx, "INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload) VALUES (?, ?, ?, ?, ?)", 
    eventID, "Account", accountID, "MoneyWithdrawn", jsonPayload)if err != nil {
    return err
}
// Both happen, or neither doreturn tx.Commit() 
```

## Step 3: Debezium Captures and Forwards

Configure Debezium specifically to look only at your outbox_events table using the [Debezium Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html). Debezium reads the binlog record of that insert and securely publishes it to Kafka.

------------------------------

Here is the complete configuration for your Debezium MySQL Connector utilizing the Outbox Router, alongside a production-ready idempotent Go consumer using the standard kafka-go library.
------------------------------
## 1. Debezium MySQL Connector JSON
This configuration monitors your outbox_events table and routes messages to a clean Kafka topic (account-events) instead of exposing raw internal database schemas.

CODE
[debezium_connector.json](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/kafka/outbox_events/account_events/debezium_connector.json)

---
Note on SMT execution: With this configuration, an event written with aggregate_type = "account" is dynamically published directly to a topic named account-events. The transaction ID is placed as the message key for Kafka partitioning, and the event_type is injected into the Kafka message headers.
------------------------------
## 2. Idempotent Go Consumer Design
This consumer pattern uses a Redis distributed cache as an idempotency guard. It utilizes an atomic SET NX command (Set if Not Exists) to ensure that even if Debezium or Kafka delivers a duplicate event, it is processed exactly once.

CODE
[consumer.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/kafka/outbox_events/consumer.go)

## Key Architectural Protections in this Design

   1. Explicit Fetching vs. Reading: Instead of using .ReadMessage() (which auto-commits), we use .FetchMessage() and manually call .CommitMessages(). This guarantees that if your Go consumer crashes midway through processing, the event is re-delivered on restart.
   2. Redis Fail-Open Protection: If your business action fails, the Redis key is deleted (c.redisClient.Del). This allows the event to be safely retried upon the next consumer poll loop.
   3. Key Expiration: The 7-day expiration ensures Redis doesn't face infinite memory leaks while safely covering typical disaster-recovery window frames.
