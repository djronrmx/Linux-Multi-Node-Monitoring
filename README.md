# Multi-Node Linux Infrastructure Monitoring
A professional monitoring solution using **Prometheus** and **Grafana**.

## Architecture
- **Monitoring Server (Node 1):** Prometheus & Grafana.
- **Target Server (Node 2):** Node Exporter.

## How to run
1. Run Node Exporter on all nodes.
2. Start Prometheus with the attached config.
3. Access Grafana on port 3000.
