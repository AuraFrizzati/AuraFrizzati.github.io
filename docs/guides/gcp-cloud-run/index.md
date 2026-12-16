# GCP Cloud Run for Data Engineering

Cloud Run provides a fully-managed compute to run containers, simplifying running containerised workloads and abstracting away infrastructure management.



## Architecture Overview

```mermaid
flowchart LR
    A[Cloud Scheduler / PubSub] -->|HTTP POST| B[Cloud Run Service]
    B -->|Read / Write| C[(BigQuery)]
    B -->|Secrets| D[Secret Manager]
```