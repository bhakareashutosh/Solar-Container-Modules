# Module 4: Containerizing Legacy Monolithic Applications

This directory contains the task verification script for **Module 4: Containerizing Legacy Monolithic Applications**. You can find all problem statements in [`Module4 Tasks.md`](./Module4%20Tasks.md).

## Getting Started

### Prerequisites

- Linux host with Docker Engine v24.0+, `curl`, and `jq`

### Downloading the Script

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module4/SOLAR-DOCKER-LAB-MODULE4
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE4
```

## Usage

List all tasks in Module 4:

```bash
SOLAR-DOCKER-LAB-MODULE4 list
```

Grade a specific task (`task1` through `task5`):

```bash
SOLAR-DOCKER-LAB-MODULE4 grade task1
SOLAR-DOCKER-LAB-MODULE4 grade task4
SOLAR-DOCKER-LAB-MODULE4 grade task5
```

> **Important:** Grade `task4` while `legacy-app-instance` is running and after querying `/api/v1/inventory`, **before** stopping and removing `legacy-app-instance` in `task5`.
