# Debezium

Debezium is an open-source, log-based Change Data Capture (CDC) platform that captures row-level changes (inserts, updates, deletes) in your database as they happen and streams them into event brokers like Apache Kafka.

When building applications using Go and MySQL, Debezium solves the Dual-Write Problem and establishes a foundation for Exactly-Once Semantics (EOS) by fundamentally changing how data leaves your application.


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

## Achieving Exactly-Once Semantics (EOS)
Debezium guarantees at-least-once delivery from the database to Kafka because it saves its read position (offsets). If it crashes, it picks up right where it left off, which can result in duplicate messages during rare edge-case restarts. [3, 6] 
To turn this into Exactly-Once Semantics down the line, apply these two practices: [8] 


| Action Layer | Mechanism | Implementation |
|---|---|---|
| Kafka Layer | Idempotent Producers | Enable enable.idempotence=true in Kafka Connect to prevent Debezium from writing duplicate messages to Kafka brokers due to network retries. |
| Consumer Layer (Go) | Idempotent Consumers | Ensure your downstream Go consumer microservices look at the id field from the outbox schema. Before executing work, consumers must check a distributed cache/DB (like Redis) to see if that unique id has already been processed. |

