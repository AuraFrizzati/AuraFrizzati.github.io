# Container & Code Setup

Below is a minimal setup for running a Python ingestion endpoint on Cloud Run.

=== "Dockerfile"

    ```dockerfile
    FROM python:3.12-slim

    WORKDIR /app
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt

    COPY main.py .
    CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
    ```

=== "Terraform (HCL)"

    ```hcl
    resource "google_cloud_run_v2_service" "ingestion_worker" {
      name     = "bq-ingestion-worker"
      location = "europe-west1"

      template {
        containers {
          image = "europe-west1-docker.pkg.dev/my-project/de-images/worker:latest"
        }
      }
    }
    ```