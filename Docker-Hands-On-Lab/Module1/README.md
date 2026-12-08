# Module 1: Build Optimization with Multi-Stage Dockerfiles

This directory contains the task verification script for **Module 1: Build Optimization with Multi-Stage Dockerfiles**. You can find all problem statements in [`Module1 Tasks.md`](./Module1%20Tasks.md).

## Getting Started

### Prerequisites

- Linux host with Docker Engine v24.0+ and `curl`

### Downloading the Script

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module1/SOLAR-DOCKER-LAB-MODULE1
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE1
```

## Usage

List all tasks in Module 1:

```bash
SOLAR-DOCKER-LAB-MODULE1 list
```

Grade a specific task (`task1` through `task6`):

```bash
SOLAR-DOCKER-LAB-MODULE1 grade task1
SOLAR-DOCKER-LAB-MODULE1 grade task5
```

> **Important:** Grade `task5` **before** removing the `payment-api-test` container in `task6`.
