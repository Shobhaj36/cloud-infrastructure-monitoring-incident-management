# Cloud Infrastructure Monitoring & Incident Management System

A Docker-based cloud infrastructure monitoring platform for tracking resource utilization, visualizing system performance, and managing infrastructure incidents.

## Features

- CPU, memory, and disk monitoring
- Network traffic monitoring
- Infrastructure health indicators
- Incident creation and management
- Prometheus metrics collection
- Grafana monitoring dashboards
- Docker containerization
- Automated testing

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Flask | Backend Framework |
| SQLite | Database |
| Prometheus | Metrics Collection |
| Grafana | Data Visualization |
| Docker | Containerization |
| Docker Compose | Service Management |
| Pytest | Testing |

## System Architecture

Infrastructure Resources
        |
        v
     Flask API
     /      \
  SQLite   Prometheus
               |
               v
            Grafana
               |
               v
      Monitoring Dashboard

## Project Structure

cloud_monitoring_upgraded/
|
|-- app.py
|-- monitoring.py
|-- requirements.txt
|-- Dockerfile
|-- docker-compose.yml
|-- prometheus.yml
|-- grafana/
|   |-- dashboards/
|   |-- provisioning/
|-- tests/
|-- README.md

## Installation and Execution

### 1. Install Dependencies

pip install -r requirements.txt

### 2. Build Docker Containers

docker compose build

### 3. Start the Application

docker compose up -d

### 4. Check Container Status

docker compose ps

## Application URLs

| Service | URL |
|---|---|
| Flask Dashboard | http://localhost:5000/dashboard |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |

## Grafana Login

Username: admin
Password: admin

(Default credentials, if unchanged.)

## Testing

Run automated tests:

python -m pytest -v

Test Result: 18 tests passed.

## Future Enhancements

- AWS, Azure, and GCP integration
- Email and SMS notifications
- Advanced incident analytics
- Kubernetes monitoring
- Automated incident resolution

## Conclusion

This project provides centralized infrastructure monitoring and incident management by integrating Flask, SQLite, Prometheus, Grafana, and Docker.

**Project Domain:** Cloud Computing | DevOps | Infrastructure Monitoring
