# Dual-Write


A dual-write means an application must write data to two separate, independent systems as part of a single business operation—most commonly, saving state to a relational database and publishing an event to a message broker in this examples it is Apache Kafka. 

## Why is Dual-Write a Problem?
The core issue is a lack of atomicity (an all-or-nothing guarantee) across the two distinct systems. Because a standard database transaction cannot span across an external network call to a Kafka cluster, you cannot safely wrap both actions in a single [ACID](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/ACID-explanation) transaction.

This exposes your app to dangerous partial failures:
* Database write succeeds, Kafka publish fails: Your local database updates, but downstream microservices never get the event (e.g., an order is saved, but billing or shipping is never triggered).
* Kafka publish succeeds, Database write fails: An event is broadcasted to the world, but the core transaction is rolled back or never saved locally


## Common Solutions
To avoid this data inconsistency, developers use architectural patterns that decouple the two writes:

* Transactional Outbox Pattern: Instead of writing to Kafka directly, you write the business data and the event into an "outbox" table inside the same database transaction. A separate background worker or Change Data Capture (CDC) tool reads that table and safely publishes the events to Kafka asynchronously.
* Event Sourcing: The database itself stores an immutable log of events as the single source of truth, from which Kafka projections are derived.



A deep dive into the dual write problem in event-driven micro-services — why writing to a database and publishing an event without silent fails, and how to fix it with the [Outbox Pattern](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Transactional-Outbox-Pattern), Change Data Capture, and Event Sourcing.