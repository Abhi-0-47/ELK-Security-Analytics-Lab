# 🛡️ Enterprise Security Analytics Lab (ELK Stack)

## 🎯 Project Overview
This project demonstrates a containerized **Security Operations Center (SOC)** pipeline. It is designed to ingest raw system telemetry, process it through custom Logstash filters, and provide real-time security visualizations for threat hunting and system health monitoring.

## 🏗️ Architecture & Technologies
This lab is built using the **ELK Stack** orchestrated with **Docker Compose** for rapid, repeatable deployment:
* **Elasticsearch:** Distributed search engine for security event indexing.
* **Logstash:** Processing engine using custom **Grok filters** to normalize logs.
* **Kibana:** Visualization dashboard for monitoring and threat analysis.
* **Auditbeat:** Implements **File Integrity Monitoring (FIM)** for critical system directories (`/etc`, `/bin`, `/usr/bin`).
* **Metricbeat:** Monitors container resource usage and system performance.

## 🛡️ Key Security Use Cases
1.  **Authentication Auditing:** Real-time tracking of successful and failed SSH login attempts.
2.  **File Integrity Monitoring:** Alerts on unauthorized modifications to sensitive system configuration files.
3.  **Resource Anomaly Detection:** Monitoring CPU/RAM spikes that may indicate DoS attacks or malicious processes.

## 🚀 How to Deploy
1.  Ensure **Docker** and **Docker Compose** are installed.
2.  Clone this repository:
    ```bash
    git clone [https://github.com/Abhi-0-47/ELK-Security-Analytics-Lab.git](https://github.com/Abhi-0-47/ELK-Security-Analytics-Lab.git)
    ```
3.  Navigate to the directory and start the stack:
    ```bash
    docker-compose up -d
    ```
4.  Access the Kibana dashboard at `http://localhost:5601`.

## 📁 Repository Structure
* `docker-compose.yml`: Infrastructure-as-Code for the entire stack.
* `/configs/logstash.conf`: Security processing logic and Grok patterns.
* `/configs/auditbeat.yml`: FIM and security module configurations.
* `/configs/metricbeat.yml`: Performance monitoring settings.
