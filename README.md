Prometheus and Grafana Monitoring on AWS EC2

Project Overview

This project demonstrates the installation and configuration of Prometheus and Grafana on a Linux EC2 instance. Prometheus collects system metrics through Node Exporter, while Grafana visualizes the collected metrics through monitoring dashboards.

Technologies Used

- AWS EC2
- Amazon Linux 2023
- Prometheus
- Grafana
- Node Exporter
- PromQL
- AWS Systems Manager

Architecture

1. AWS EC2 runs Prometheus, Grafana, and Node Exporter.
2. Node Exporter exposes Linux system metrics on port 9100.
3. Prometheus collects metrics from Node Exporter.
4. Grafana connects to Prometheus as its data source.
5. Grafana dashboards visualize CPU, memory, and server availability metrics.

Installation and Configuration

1. AWS EC2

- Launched a Linux EC2 instance in the Sydney region ("ap-southeast-2").
- Used AWS Systems Manager Session Manager to access the instance.
- Verified that the EC2 instance was running and the managed node was online.

2. Prometheus

- Installed and started Prometheus.
- Configured Prometheus to collect metrics from Node Exporter.
- Verified the Prometheus monitoring targets.

3. Node Exporter

- Installed and started Node Exporter.
- Configured Prometheus to scrape Node Exporter metrics.
- Verified that the Node Exporter target was healthy.

4. Grafana

- Installed and started Grafana.
- Configured Prometheus as the Grafana data source.
- Successfully tested the Prometheus API connection.

Monitoring Dashboards

The following dashboards were created:

CPU Usage

Displays CPU utilization using Prometheus metrics.

Memory Usage

Displays memory utilization using available and total memory metrics.

Server Availability

Displays monitoring target availability using the Prometheus "up" metric.

Prometheus Verification

Verified the following active targets:

Target| Endpoint| Status
Node Exporter| localhost:9100| UP
Prometheus| localhost:9090| UP

Both targets returned healthy status with no scrape errors.

Screenshots

All project screenshots are available in the "screenshots/" directory.

1. EC2 instance running
2. Systems Manager terminal
3. Managed node ping status
4. Grafana CPU and Memory dashboards
5. Server Availability dashboard
6. Prometheus data source connection successful
7. Prometheus monitoring targets showing UP

Conclusion

Successfully installed and configured Prometheus, Node Exporter, and Grafana on AWS EC2. Connected Prometheus to Grafana, created monitoring dashboards, and verified that both monitoring targets were healthy.

This project demonstrates basic infrastructure monitoring and metrics visualization using open-source monitoring tools.
