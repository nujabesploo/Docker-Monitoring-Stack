# Docker Monitoring Stack

## Overview

Deployed a containerized monitoring stack using Docker Compose, NGINX, Prometheus, and Grafana. This project demonstrates observability fundamentals, container orchestration, service validation, and infrastructure monitoring workflows.

## Architecture

```text
Docker Compose
   ├── NGINX Web Service
   ├── Prometheus Monitoring
   └── Grafana Dashboard
```

## Technologies

- Docker
- Docker Compose
- NGINX
- Prometheus
- Grafana
- VS Code

## Implementation

- Created a multi-service Docker Compose stack
- Deployed NGINX as a monitored web service
- Deployed Prometheus for metrics visibility
- Deployed Grafana for dashboards
- Validated service availability
- Documented infrastructure with screenshots

## Commands Used

```bash
docker compose up -d
docker ps
curl -I http://localhost:8082
docker compose down
```

## Screenshots

### Docker Compose Configuration
![Compose File](screenshots/compose-file.png)

### Prometheus Configuration
![Prometheus Config](screenshots/prometheus-config.png)

### Stack Deployment
![Compose Up](screenshots/compose-up.png)

### Running Containers
![Docker PS](screenshots/docker-ps.png)

### NGINX Validation
![NGINX Validation](screenshots/nginx-validation.png)

### Prometheus Dashboard
![Prometheus](screenshots/prometheus-dashboard.png)

### Grafana Login
![Grafana Login](screenshots/grafana-login.png)

### Grafana Dashboard
![Grafana Dashboard](screenshots/grafana-dashboard.png)

### Project Structure
![Project Structure](screenshots/project-structure.png)

## Key Outcomes

- Deployed a multi-container monitoring stack
- Practiced observability fundamentals
- Validated containerized services
- Used Docker Compose for infrastructure orchestration
- Documented monitoring workflow professionally