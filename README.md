# Campus Network Monitoring System (Campus NMS)

A Docker-based network monitoring system designed to monitor device availability, collect network performance metrics, visualize monitoring data, and detect network failures using SNMP, Prometheus, Grafana, and OpenNMS.

## Overview

Campus NMS demonstrates how network administrators can monitor network devices, identify connectivity failures, observe interface-level metrics, and track device recovery through an integrated monitoring environment.

The project simulates network failure by stopping and restarting an SNMP agent and observes the resulting changes across the monitoring tools.

## Technologies Used

- **SNMP:** Network device monitoring and information collection.
- **SNMP Exporter:** Exposes SNMP data in Prometheus-compatible format.
- **Prometheus:** Metrics collection, time-series storage, and alert evaluation.
- **Grafana:** Network metrics visualization and dashboards.
- **OpenNMS:** Network discovery, availability monitoring, and fault alarms.
- **Docker & Docker Compose:** Containerization and service orchestration.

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


## Access the Services

| Service | Local URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Prometheus Targets | http://localhost:9090/targets |
| Prometheus Alerts | http://localhost:9090/alerts |
| Grafana | http://localhost:3000 |
| OpenNMS | http://localhost:8980/opennms |

## Running the Project

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd campus-nms-main
```

Start the services:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

Stop the services:

```bash
docker compose down
```

> Note: The current setup uses Docker Compose and the project's configured monitoring services. Ensure the required configuration files and environment settings are present before starting.

## Project Demonstration

Video Demonstration:

The demonstration covers:
- Monitoring during normal operation.
- Prometheus target status and alert evaluation.
- Grafana network metrics and dashboards.
- OpenNMS monitoring and alarms.
- Device failure simulation and recovery.



## Conclusion

Campus NMS demonstrates an integrated approach to network monitoring by combining SNMP-based data collection, Prometheus metrics and alert evaluation, Grafana visualization, and OpenNMS network management.

The project provides a practical demonstration of network availability monitoring, fault detection, and recovery in a containerized environment.


Project: Campus Network Monitoring System  
Domain: Network Management and Monitoring  
Deployment: Docker-based monitoring environment
