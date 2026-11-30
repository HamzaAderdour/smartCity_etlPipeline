# Smart City IoT Streaming Pipeline Prototype

## Overview

This Leyton internship project explores how to collect and analyze city sensor telemetry, including temperature, humidity, and air quality by district. The repository contains a Python architecture scaffold and dependency declarations. The producer, consumer, orchestration, storage, and API modules are placeholders.

## Architecture

The diagram shows the intended data flow. The prototype separates ingestion, scheduled processing, search storage, and serving.

```mermaid
flowchart LR
    Sources["Weather and air-quality APIs<br/>Simulated sensors"] --> Producers["Python producers"]
    Producers --> Kafka["Kafka raw sensor topic"]
    Kafka --> Processing["Kafka consumers and ETL jobs"]
    Airflow["Airflow schedules"] --> Processing
    Processing --> Celery["Celery workers<br/>Clean, aggregate, detect anomalies"]
    Kafka --> Raw["Raw data indexing"]
    Raw --> Elastic["Elasticsearch"]
    Celery --> Elastic
    Elastic --> API["FastAPI<br/>Current readings and historical queries"]
```

The design calls for periodic API ingestion alongside simulated readings. Scheduled jobs would clean and aggregate telemetry, flag anomalies, and write raw and derived records to separate Elasticsearch indexes. FastAPI would expose current readings, aggregations, and historical queries. A dashboard was envisioned as a separate client.

## Tech Stack

| Technology | Intended role |
| --- | --- |
| Python and Kafka | Retrieve, publish, and consume telemetry |
| Apache Airflow | Schedule ingestion and historical analysis |
| Celery | Run cleaning, aggregation, and anomaly detection tasks |
| Elasticsearch | Index raw measurements and derived records |
| FastAPI and Uvicorn | Serve telemetry and analytics to downstream clients |

## Setup & Execution

Clone the repository to inspect the module layout and dependency declarations.

```bash
git clone https://github.com/HamzaAderdour/smartCity_etlPipeline.git
cd smartCity_etlPipeline
```

- [Ingestion](data-ingestion/kafka) contains the planned producer, consumer, and topic definitions.
- [Processing](etl-pipeline) organizes the intended Airflow DAGs, Celery tasks, and transformations.
- [Storage](data-storage) holds the planned schemas and Elasticsearch mappings.
- [API](api/fastapi) contains the planned routes, response models, and services.
- [Dependencies](requirements.txt) lists the libraries selected for the design.

End-to-end execution requires implementing these modules, defining and validating the telemetry schemas, provisioning Kafka, Elasticsearch, Airflow, and a Celery broker, and supplying API credentials through local configuration. The repository provides no Compose file or runnable API entry point. Installing the dependencies alone does not start the pipeline.
