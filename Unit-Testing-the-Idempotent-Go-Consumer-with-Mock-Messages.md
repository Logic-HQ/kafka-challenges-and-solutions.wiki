## Part 1: Unit Testing the Idempotent Go Consumer with Mock Messages

To ensure your consumer remains stable across future development changes, you should write isolated unit tests that mock both Kafka events and the Redis layer.
The strategy below runs unit tests without spinning up a full Docker stack by using Go interfaces and ://github.com.

## 1. Define the Idempotency Store Interface
Refactor your business logic slightly by wrapping your Redis commands inside an explicit Go interface. This allows you to swap real Redis connections out for mocks during testing:

FILE:
[mocks-testing.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/local-environment/mocks-testing.go)

## 2. Writing the Consumer Test Code (main_test.go)
Create a mock struct that matches this interface to test how your consumer handles normal execution flows versus duplicate message events:

FILE:
[main_test.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/local-environment/main_test.go)

------------------------------

## Part 2: Production Kafka Broker Tuning Parameters

When running an Outbox CDC engine, default Kafka configurations can risk data loss or partition bottlenecks under heavy write traffic. Use these production-tuned broker settings for your architecture:

## Topic-Level Configurations

# Apply these to your 'account-events' topic
kafka-topics --bootstrap-server localhost:9092 --alter --topic account-events --config min.insync.replicas=2

| Parameter Property | Recommended Setting | Production Reasoning Architecture |
|---|---|---|
| min.insync.replicas | 2 | Complements Debezium's producer.acks=all. Guarantees that at least two cluster broker nodes commit the data to disk before acknowledging the write to Debezium. |
| cleanup.policy | delete | For event streams using transactional outbox patterns, clean deletions maintain lean disk storage. Use compact only if tracking state mutations over long-term windows. |
| retention.ms | 604800000 (7 Days) | Retaining messages for 7 days ensures your Go downstream consumer apps have an extended disaster recovery window to replay data from offsets if an outage occurs. |
| max.message.bytes | 1048576 (1MB) | Keeps individual events performant. Because the outbox pattern isolates payloads to metadata rows and avoids huge binary blobs, a 1MB limit safeguards against consumer network strain. |

## Producer-Side Tuning (Debezium Settings)

Ensure these parameters are active in your main Debezium JSON configuration:

* "producer.compression.type": "lz4": Drastically minimizes network traffic bottlenecks by compressing structural payloads before they leave the connector.
* "producer.max.in.flight.requests.per.connection": "1": Prevents message reordering risks. If a network retry occurs, this restriction ensures that subsequent events wait for the current inflight message to settle, preserving strict sequential ordering.
