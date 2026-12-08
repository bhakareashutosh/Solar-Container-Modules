# Module 3: Private Registry Deployment & Image Vulnerability Scanning

This directory contains the task verification script for **Module 3: Private Registry Deployment & Image Vulnerability Scanning**. You can find all problem statements in [`Module3 Tasks.md`](./Module3%20Tasks.md).

## Getting Started

### Prerequisites

- Linux host with Docker Engine v24.0+, `curl`, `jq`, and Trivy CLI (or Docker Scout)
- Images `payment-gateway-api:baseline` and `payment-gateway-api:optimized` built in Module 1

### Downloading the Script

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module3/SOLAR-DOCKER-LAB-MODULE3
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE3
```

## Usage

List all tasks in Module 3:

```bash
SOLAR-DOCKER-LAB-MODULE3 list
```

Grade a specific task (`task1` through `task5`):

```bash
SOLAR-DOCKER-LAB-MODULE3 grade task1
SOLAR-DOCKER-LAB-MODULE3 grade task3
SOLAR-DOCKER-LAB-MODULE3 grade task4
```

> **Important:** Grade `task1` through `task4` while `enterprise-registry` is running, **before** removing `enterprise-registry` and `registry_storage` in `task5`.
