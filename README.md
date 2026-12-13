# Campus Network Monitoring System (Campus NMS)

A Docker-based network monitoring system designed to monitor device availability, collect network performance metrics, visualize monitoring data, and detect network failures using SNMP, Prometheus, Grafana, and OpenNMS.

## Overview

Campus NMS demonstrates how network administrators can monitor network devices, identify connectivity failures, observe interface-level metrics, and track device recovery through an integrated monitoring environment.

The project simulates network failure by stopping and restarting an SNMP agent and observes the resulting changes across the monitoring tools.

## Video Demonstration: 
https://drive.google.com/file/d/1ttWWbXGM9hf-l3z1b4R9EmQjSUaKC4TS/view?usp=sharing

## Technologies Used

- **SNMP:** Network device monitoring and information collection.
- **SNMP Exporter:** Exposes SNMP data in Prometheus-compatible format.
- **Prometheus:** Metrics collection, time-series storage, and alert evaluation.
- **Grafana:** Network metrics visualization and dashboards.
- **OpenNMS:** Network discovery, availability monitoring, and fault alarms.
- **Docker & Docker Compose:** Containerization and service orchestration.
  
## Project Structure

- `snmp-agent/` – Contains the SNMP agent Dockerfile and configuration.
- `docker-compose.yml` – Defines the main monitoring services.
- `docker-compose.opennms.yml` – Configures OpenNMS services.
- `prometheus.yml` – Contains Prometheus scraping and monitoring configuration.
- `README.md` – Project overview and documentation.
  
## System Architecture

```text
      SNMP Agent
           |
           v
     SNMP Exporter
           |
           v
      Prometheus
       /       \
      v         v
   Grafana    Alert Rules

      OpenNMS
           |
           v
   Network Monitoring
   and Fault Alarms
```

## Key Features

- SNMP-based network device monitoring.
- Real-time metric collection through Prometheus.
- Network interface and traffic monitoring.
- Grafana dashboards for visualizing network performance.
- Automated device-down alert evaluation.
- Network failure and recovery simulation.
- OpenNMS-based device monitoring and fault alarms.
- Docker-based deployment of monitoring services.

## Failure and Recovery Demonstration

The system's monitoring capability is demonstrated through an actual SNMP agent stop-and-start test.


## Conclusion

Campus NMS demonstrates an integrated approach to network monitoring by combining SNMP-based data collection, Prometheus metrics and alert evaluation, Grafana visualization, and OpenNMS network management.

The project provides a practical demonstration of network availability monitoring, fault detection, and recovery in a containerized environment.


Project: Campus Network Monitoring System  
Domain: Network Management and Monitoring  
Deployment: Docker-based monitoring environment
