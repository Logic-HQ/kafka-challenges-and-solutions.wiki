## Achieving Exactly-Once Semantics (EOS)
It at-least-once delivery from the database to Kafka because it saves its read position (offsets). 
If it crashes, it picks up right where it left off, which can result in duplicate messages during rare edge-case restarts. 
To turn this into Exactly-Once Semantics down the line, apply these two practices:

| Action Layer | Mechanism | Implementation |
|---|---|---|
| Kafka Layer | Idempotent Producers | Enable enable.idempotence=true in Kafka Connect to prevent Debezium from writing duplicate messages to Kafka brokers due to network retries. |
| Consumer Layer (Go) | Idempotent Consumers | Ensure your downstream Go consumer microservices look at the id field from the outbox schema. Before executing work, consumers must check a distributed cache/DB (like Redis) to see if that unique id has already been processed. |


