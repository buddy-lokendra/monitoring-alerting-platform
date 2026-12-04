# Monitoring & Alerting Platform

A monitoring stack built with Prometheus, Grafana, Node Exporter and AlertManager,
deployed using Docker Compose on an AWS EC2 instance. It collects server metrics,
shows them on a dashboard, and sends an email when CPU usage goes too high.

## Architecture
Node Exporter → Prometheus → AlertManager → Email
                     ↓
                  Grafana

## Tools Used
AWS EC2 (Amazon Linux), Docker, Docker Compose, Prometheus, Grafana,
Node Exporter, AlertManager

## Setup
1. Launch an EC2 instance and install Docker and Docker Compose
2. Clone this repo
3. Copy `alertmanager/alertmanager.yml.example` to `alertmanager/alertmanager.yml`
   and add your Gmail and App Password
4. Run `docker compose up -d`
5. Open Prometheus (9090), Grafana (3000), AlertManager (9093)
6. In Grafana, add Prometheus as a data source (`http://prometheus:9090`)
   and import dashboard ID 1860

## Alert Rule
HighCPU: fires when CPU usage is above 80% for 2 minutes.

## Testing the Alert
Generated CPU load with `stress-ng --cpu 2 --timeout 900s`.
The alert moved Pending → Firing and an email was received.

## Screenshots
![Targets](screenshots/01-prometheus-targets.png)
![Dashboard](screenshots/02-grafana-dashboard.png)
![Alert Firing](screenshots/03-alert-firing.png)
![Alert Email](screenshots/04-alert-email.png)

## Notes
Secrets are not stored in Git. `alertmanager.yml` is in `.gitignore`.
