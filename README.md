# Centralized Logging System

<p align="center">
  <strong>A Docker-Based Centralized Logging Platform</strong>
</p>

<p align="center">
  Built with Grafana Loki, Grafana Alloy, Grafana, and Docker Compose.
</p>

---

## Overview

This project implements a centralized logging system using Docker containers.

The main goal is to collect logs from multiple Docker containers, send them to a centralized logging backend, and provide a unified interface for searching, monitoring, and analyzing logs.

The system uses **Grafana Alloy** to discover Docker containers and collect their logs, **Grafana Loki** to store and query log data, and **Grafana** to visualize and explore logs.

## Architecture

```text
              Application Services
       ┌──────────┬──────────┬──────────┐
       │  Flask   │ Node.js  │  Nginx   │
       │  :5000   │  :3001   │  :8888   │
       └──────────┴──────────┴──────────┘
                       |
                       v
              ┌─────────────────┐
              │  Docker Socket  │
              │ Container Logs  │
              └─────────────────┘
                       |
                       v
              ┌─────────────────┐
              │  Grafana Alloy  │
              │ Log Collection  │
              └─────────────────┘
                       |
                       v
              ┌─────────────────┐
              │   Grafana Loki  │
              │ Log Aggregation │
              │    :3100        │
              └─────────────────┘
                       |
                       v
              ┌─────────────────┐
              │     Grafana     │
              │ Log Exploration │
              │    :3000        │
              └─────────────────┘
```

## Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Docker | - | Containerization |
| Docker Compose | - | Service orchestration |
| Grafana Loki | 3.7.0 | Log storage and querying |
| Grafana Alloy | 1.10.2 | Log collection |
| Grafana | 12.3.0 | Log visualization |
| Python Flask | - | Application service |
| Node.js | - | Application service |
| Nginx | - | Web server |

## Project Structure

```text
certral-log-project/
│
├── apps/
│   ├── flask/
│   ├── node/
│   └── nginx/
│
├── compose.yaml
├── compose.apps.yaml
├── config.alloy
└── README.md
```

## How It Works

1. Docker runs multiple application containers.
2. Grafana Alloy discovers running Docker containers through the Docker socket.
3. Alloy collects container logs.
4. Alloy forwards logs to Grafana Loki.
5. Loki stores and indexes the log streams.
6. Grafana connects to Loki as a data source.
7. Users can search, filter, and analyze logs using LogQL.

## Prerequisites

Make sure the following tools are installed:

- Docker Desktop or Docker Engine
- Docker Compose
- Git

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Alireza-Nematpanah/certral-log-project.git

cd certral-log-project
```

### 2. Start the Logging Infrastructure

```bash
docker compose up -d
```

This starts:

- Grafana Loki
- Grafana Alloy
- Grafana

### 3. Start Application Services

```bash
docker compose -f compose.yaml -f compose.apps.yaml up -d --build
```

This command combines both Compose files and builds the application containers.

### 4. Check Running Containers

```bash
docker compose ps
```

### 5. View Container Logs

```bash
docker compose logs -f
```

## Service Access

After starting the containers, services can be accessed through the following addresses:

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 |
| Loki | http://localhost:3100 |
| Alloy | http://localhost:12345 |
| Flask | http://localhost:5000 |
| Node.js | http://localhost:3001 |
| Nginx | http://localhost:8888 |

## Log Querying with LogQL

Grafana Loki uses LogQL to query and filter log streams.

### View Docker Logs

```logql
{job="docker"}
```

### Search for Error Messages

```logql
{job="docker"} |= "error"
```

### Search for Warning Messages

```logql
{job="docker"} |= "warning"
```

## Data Persistence

Docker named volumes are configured to preserve application data:

- `loki-data`: Loki data.
- `alloy-data`: Alloy data.
- `grafana-data`: Grafana data.

These volumes help preserve data across container restarts and recreation.

## Useful Docker Commands

Check running services:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs -f
```

Stop services:

```bash
docker compose down
```

Stop and remove services from both Compose files:

```bash
docker compose -f compose.yaml -f compose.apps.yaml down
```

## Key Features

- Centralized Docker container logging.
- Automatic Docker container discovery.
- Log collection using Grafana Alloy.
- Log aggregation and storage with Grafana Loki.
- Log exploration and visualization with Grafana.
- Log querying using LogQL.
- Docker Compose-based deployment.
- Persistent storage using Docker volumes.

## Learning Objectives

This project provides practical experience with:

- Docker and containerization.
- Docker Compose.
- Linux and container infrastructure.
- Centralized logging architecture.
- Grafana Alloy and Loki integration.
- Log aggregation and analysis.
- Observability fundamentals.

## Future Improvements

- Add Prometheus for metrics monitoring.
- Create custom Grafana dashboards.
- Implement log-based alerting.
- Add more application services.
- Improve log filtering and labeling.

## Author

**Alireza Nematpanah**

GitHub: [Alireza-Nematpanah](https://github.com/Alireza-Nematpanah)

## License

This project is developed for educational and learning purposes.
