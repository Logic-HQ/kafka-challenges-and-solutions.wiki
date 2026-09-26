# Docker Compose environment [Exactly-Once](https://github.com/Logic-HQ/kafka-challenges-and-solutions/wiki/Achieving-EOS-Exactly%E2%80%90Once-Semantics) Semantics for Golang application


Here is a complete, production-replicating Docker Compose environment that spins up your Go application code alongside MySQL, Kafka, Zookeeper, Redis, and Debezium.
It also includes the precise MySQL configuration (my.cnf) flags required to make the MySQL binlog compatible with Debezium's log-tailing architecture.

## 1. Environment Architecture Directory
Create a clean directory structure on your machine:

```
├── cdc-environment/
│   ├── docker-compose.yml
│   ├── mysql.cnf
│   └── main.go
```

------------------------------
## 2. The mysql.cnf Configuration File
MySQL does not turn on the specific binary logging settings Debezium needs by default. Create mysql.cnf and paste these exact configurations:

FILE:
[mysql.cnf](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment/mysql.cnf)

------------------------------
## 3. The docker-compose.yml File
This orchestrates all infrastructure components. Save the following code into your directory:

FILE:
[docker-compose.yml](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment/docker-compose.yml)

------------------------------
## 4. Running and Instantiating the Pipeline
Follow these structural deployment steps to boot up your system and configure your pipelines:
## Step A: Spin Up Infrastructure
Launch your Docker environment by executing the following terminal command from your directory:

docker-compose up -d

## Step B: Establish Outbox Schema
Log into your freshly instantiated MySQL container and set up the outbox data structure:

docker exec -it cdc-environment-mysql-primary-1 mysql -u root -proot_secure_password bank_services

Inside the MySQL CLI prompt, execute:

SQL SCRIPT:
FILE: 
[outbox_events_create.sql](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment/sql-prompts/outbox_events_create.sql)


## Step C: Activate Debezium via REST API
Register the connector blueprint inside the running Debezium cluster via curl:

FILE:
[register-connector.sh](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment/register-connector.sh)

## Step D: Verify End-to-End Exactly-Once Data Ingestion
Simulate a native dual-write event execution by adding a row to your outbox table:

INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload) VALUES ('evt_abc123_xyz', 'account', 'acc_8899', 'MoneyWithdrawn', '{"amount": 250.00}');

Now, monitor your container log pipelines using:

docker-compose logs -f go-app

You will notice the Debezium engine parsing the binlog modification, structuring the raw payload data, routing it asynchronously over the account-events topic, and your Go consumer container logging safe, idempotent message consumption!



