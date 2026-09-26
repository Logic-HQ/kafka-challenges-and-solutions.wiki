# Debezium Replica Fallback Blueprint

Here is your guide to completing the final two production pillars: setting up CI/CD pipelines for Schema Registry migrations and configuring MySQL Read-Replica fallback routing for high-availability database setups.

------------------------------

## 1. CI/CD Script for Automated Avro Schema Registration

To prevent your Go applications from experiencing runtime failures due to mismatched schema definitions, you should register and validate your schemas via your deployment pipeline before your Go application boots up.
You can achieve this using the GitHub Actions / GitLab CI bash script below. It uses curl to talk directly to the Confluent Schema Registry API to check for compatibility and automatically push updates.

[deploy-schema.sh](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/deploy-schema.sh)

------------------------------

## 2. MySQL Read-Replica Fallback Strategy for Debezium

When operating at scale, setting up a MySQL Read-Replica fallback ensures your streaming pipeline survives even if your primary database goes down.

```
       ┌──────────────────────┐
       │ Primary MySQL (Read) │
       └──────────────────────┘
                  │ (GTID replication)
                  ▼
       ┌──────────────────────┐
       │ Replica MySQL (Read) │
       └──────────────────────┘
                  ▲
                  │ Tailing Binlog (Asynchronous)
       ┌──────────────────────┐
       │   Debezium Connect   │
       └──────────────────────┘
```

## Why Point Debezium to the Replica?

   1. Zero Production Performance Impact: Tailing the binlog transfers the serialization and network load away from your primary write-intensive database.
   2. High Availability: If the primary database fails, the replica stays online, allowing Debezium to continue streaming events to Kafka without interruption.

## Mandatory Prerequisites for Read-Replica Failovers

To make failover between primary and replica nodes seamless for Debezium, you must configure Global Transaction Identifiers (GTIDs) in your mysql.cnf.
Because standard replication relies on file names and byte offsets (which differ between nodes), GTIDs provide a unique, cluster-wide identifier for every transaction. This allows Debezium to shift from a primary node to a replica node and accurately determine where to resume parsing.

## The Debezium Replica Fallback Blueprint

When configuring your Debezium connector, use these production parameters to enable safe, continuous multi-host tracking:

FILE:
[multi-host-conf.json](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/multi-host-conf.json)


## Executing Disaster Recovery Failover

If the replica node (mysql-read-replica.internal.net) crashes:

   1. Your cloud infrastructure or internal load balancer (e.g., HAProxy or AWS Route53) routes database requests to a backup read replica.
   2. If you are not using a dynamic DNS load balancer, update the running Debezium configuration by sending a PUT request to update the database.hostname field:
   
   curl -X PUT -H "Content-Type: application/json" \
     --data '{"database.hostname": "mysql-read-replica-backup.internal.net"}' \
     http://localhost:8083/connectors/mysql-replica-ha-connector/config
   
   3. Because GTIDs are globally unique, Debezium will automatically connect to the new host, match its recorded GTID log progress, and resume streaming events with zero message loss and zero duplicates.

