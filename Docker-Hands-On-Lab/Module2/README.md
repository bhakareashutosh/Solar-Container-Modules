# Module 2: Multi-Container Orchestration with Docker Compose

This directory contains the task verification script for **Module 2: Multi-Container Orchestration with Docker Compose**. You can find all problem statements in [`Module2 Tasks.md`](./Module2%20Tasks.md).

## Getting Started

### Prerequisites

- Linux host with Docker Engine v24.0+ and Docker Compose v2.20+

### Downloading the Script

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module2/SOLAR-DOCKER-LAB-MODULE2
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE2
```

## Usage

List all tasks in Module 2:

```bash
SOLAR-DOCKER-LAB-MODULE2 list
```

Grade a specific task (`task1` through `task5`):

```bash
SOLAR-DOCKER-LAB-MODULE2 grade task1
SOLAR-DOCKER-LAB-MODULE2 grade task3
SOLAR-DOCKER-LAB-MODULE2 grade task4
```

> **Important:** Grade `task3` and `task4` while the stack is running (after `docker compose up -d`), **before** purging the stack and volumes with `docker compose down -v` in `task5`.
