# Development and Architecture Guidelines - CloudWatch Prometheus Exporter

This file is the reference guide and development guideline for the CloudWatch-Prometheus scraping setup. It defines the project structure, architectural decisions, and configuration standards.

---

## 📖 Project Overview

This repository provides a containerized solution to export AWS CloudWatch metrics into a Prometheus instance. It utilizes:
- **Yet-Another-CloudWatch-Exporter (YACE)**: To scrape metrics from AWS CloudWatch.
- **Prometheus (Agent Mode)**: To act as a remote-write agent, collecting metrics from YACE and pushing them to a central Prometheus/Thanos/Cortex server.
- **Docker Compose**: For container orchestration.

---

## 📂 Project Structure

```
/home/al3xmm14/Documents/projects/cloudwatchPrometheus/
├── config.yml                # YACE configuration (AWS discovery, metrics)
├── docker-compose.yml        # Orchestration of YACE and Prometheus agent
├── GEMINI.md                 # This project guide
├── prometheus.yml            # Prometheus agent configuration (remote_write)
└── .git/...                  # Version control
```

---

## 📐 Architecture

1.  **Data Flow**:
    AWS CloudWatch -> [YACE (Scraper)] -> Prometheus (Agent) -> Central Server.
2.  **YACE (`config.yml`)**: Configured to discover and scrape specific AWS namespaces and metrics.
3.  **Prometheus (`prometheus.yml`)**: Configured in agent mode with `remote_write` to push metrics to a centralized monitoring backend.

---

## ✍️ Code and Configuration Conventions

### 1. Language Standard
To maintain codebase consistency, all configurations, documentation, and comments must be written in **English**.

### 2. Configuration Files
- Always document the purpose of new configuration fields in `prometheus.yml` or `config.yml` using English comments.
- Keep `docker-compose.yml` updated with clear service descriptions.

---

## 🛠️ Deployment and Maintenance

### 1. Running the Services
The stack is managed via Docker Compose:

```bash
# Start the services in detached mode
docker-compose up -d

# Check the logs for troubleshooting
docker-compose logs -f
```

### 2. Configuration Changes
- **YACE**: Modify `config.yml` to adjust discovered AWS resources or metrics.
- **Prometheus**: Modify `prometheus.yml` to update remote-write endpoints or authentication.
- After modifying configurations, restart the containers to apply changes:
  ```bash
  docker-compose restart
  ```

---

## 🚀 Git Workflow

To ensure stability and maintain a clean history, follow these rules:

1. **DIRECT COMMIT PROHIBITED**: Strictly forbidden to commit directly to `master`.

2. **Branching**:
   - Create a feature branch: `git checkout -b feature/your-feature-name`.
   - Before committing/pushing, synchronize: `git pull origin master`.

3. **Commit Format**:
   - Follow the `TYPE(Description)` format (e.g., `ADD(config)`, `UPDATE(YACE discovery)`).
   - Each file modification must be a separate commit.
