# GCP Cloud Run for Data Engineering

Cloud Run lets you execute stateless containers on demand without managing Kubernetes clusters. For data engineers, it is ideal for lightweight ingestion webhooks, dbt Core jobs, and event-driven transformations.

## Architecture Overview

```mermaid
flowchart LR
    A[Cloud Scheduler / PubSub] -->|HTTP POST| B[Cloud Run Service]
    B -->|Read / Write| C[(BigQuery)]
    B -->|Secrets| D[Secret Manager]
```