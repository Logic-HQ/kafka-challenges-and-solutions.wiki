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


---------------------------




## "Production-Oriented" (DO NOT RUN on Production as this is examole!) Consumer Pattern: Dead Letter Queue (DLQ) & Metrics
To move this system into production, we must protect the system against poison pills (messages that fail serialization or business logic repeatedly) without halting your main event-processing loop.
Here is an architectural upgrade adding an automatic Dead Letter Queue (DLQ) pattern for isolated error handling and Prometheus metrics to track consumer performance.
------------------------------
## 1. Updated Idempotent Go Consumer with DLQ
This implementation exposes native Prometheus counters and dynamically publishes unprocessable messages to a separate DLQ topic (account-events-dlq) so your consumer group can continue processing subsequent real-time messages.
Save this script as your primary main.go file:


FILE:
[consumer_dlq_m.go](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/kafka/outbox_events/consumer_dlq_m.go)


------------------------------
## 2. Expanded Multi-Container docker-compose.yml
This setup adds a dedicated Prometheus scraper instance to gather real-time consumer telemetry data.
Replace your existing docker-compose.yml with this complete configuration:

[docker-compose.yml](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/docker-compose.yml)


------------------------------
## 3. The prometheus.yml Configuration Target
Create a file named prometheus.yml in the root folder to instruct Prometheus to scrape telemetry data from your Go app container every 5 seconds:

```yml
global:
  scrape_interval: 5s
scrape_configs:
  - job_name: 'go-consumer-metrics'
    static_configs:
      - targets: ['go-app:8080']
```

------------------------------
## How to Verify and Monitor the Infrastructure

   1. Boot the complete environment:
   
   docker-compose up -d
   
   2. Simulate a regular successful write:
   
   ```sql
   INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload) VALUES ('evt_clean_1', 'account', 'acc_1', 'MoneyWithdrawn', '{"amount": 50.00}');
   ```
   
   3. Simulate a malformed poison pill payload (invalid JSON format):
   
   ```sql
   INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, payload) VALUES ('evt_poison_2', 'account', 'acc_2', 'MoneyWithdrawn', '{"amount": invalid_json_here}');
   ```
FILE:
[simulate-tests.sql](https://github.com/Logic-HQ/kafka-challenges-and-solutions/blob/main/exactly-once-pipeline/cdc-environment-expanded/sql-prompts/simulate-tests.sql)


   4. Access the Scraper Interface:
   Open http://localhost:9090 in your web browser. You can execute expressions like consumer_events_processed_total or consumer_events_failed_total to watch telemetry metrics adjust in real-time as jobs execute.




