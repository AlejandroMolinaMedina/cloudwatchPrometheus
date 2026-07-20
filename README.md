# CloudWatch Prometheus Exporter

This repository provides a containerized solution to export AWS CloudWatch metrics into a Prometheus instance, designed for efficient metric scraping and centralized monitoring.

## 🚀 Overview

The system architecture bridges AWS infrastructure monitoring with centralized Prometheus/Thanos/Cortex backends. It utilizes:

- **[Yet-Another-CloudWatch-Exporter (YACE)](https://github.com/ivx/yet-another-cloudwatch-exporter)**: An advanced CloudWatch exporter to discover and scrape AWS metrics.
- **Prometheus (Agent Mode)**: Runs in agent mode to collect YACE metrics and securely push them to a remote-write endpoint.
- **Docker Compose**: Orchestrates the scraping stack, making it easy to deploy and manage.

## 🏗️ Architecture

```text
AWS CloudWatch -> [YACE (Scraper)] -> Prometheus (Agent) -> Central Monitoring Server
```

## 🛠️ Getting Started

### Prerequisites

- Docker and Docker Compose installed.
- Valid AWS credentials configured for YACE.

### Deployment

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd cloudwatchPrometheus
    ```

2.  **Configure**:
    - Edit `config.yml` to define the AWS resources and metrics you wish to scrape.
    - Edit `prometheus.yml` to set your central `remote_write` endpoint and authentication.

3.  **Run**:
    ```bash
    docker-compose up -d
    ```

## 📚 Documentation

For more detailed architectural decisions, development guidelines, and maintenance instructions, please refer to the `GEMINI.md` file in this repository.
