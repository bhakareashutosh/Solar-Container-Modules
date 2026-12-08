<div align="center">

# Solar Training — Advanced Docker Hands-On Lab Verification Suite

[![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#prerequisites)
[![Docker](https://img.shields.io/badge/Docker%20Engine-v24.0%2B-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#prerequisites)
[![Compose](https://img.shields.io/badge/Docker%20Compose-v2.20%2B-1D63ED?style=for-the-badge&logo=docker&logoColor=white)](#curriculum-overview)
[![Modules](https://img.shields.io/badge/Modules-4%20(21%20Tasks)-0F766E?style=for-the-badge)](#curriculum-overview)

Automated CLI task verification scripts for **Docker Hands-On Lab: Multi-Stage Builds, Compose, Registry Security & Legacy App Containerization**.

</div>

---

## Curriculum Overview

| Module | Topic | Focus Area | Tasks | Grader Binary | Docs |
| :-: | :--- | :--- | :-: | :--- | :--- |
| **1** | **Build Optimization with Multi-Stage Dockerfiles** | Static Go compilation, stripped symbols, `alpine:3.20` runtime, UID `10001`, `HEALTHCHECK` | **6** | `SOLAR-DOCKER-LAB-MODULE1` | [Guide](./Module1/README.md) · [Tasks](./Module1/Module1%20Tasks.md) |
| **2** | **Multi-Container Orchestration with Docker Compose** | `api` + `postgres:16-alpine` + `redis:7-alpine`, `service_healthy` gates, `internal: true` network | **5** | `SOLAR-DOCKER-LAB-MODULE2` | [Guide](./Module2/README.md) · [Tasks](./Module2/Module2%20Tasks.md) |
| **3** | **Private Registry Deployment & Vulnerability Scanning** | Local `registry:2` on `:5000`, Registry V2 HTTP API, Trivy / Docker Scout security gate | **5** | `SOLAR-DOCKER-LAB-MODULE3` | [Guide](./Module3/README.md) · [Tasks](./Module3/Module3%20Tasks.md) |
| **4** | **Containerizing Legacy Monolithic Applications** | Multi-stage Python C-extension wheels, `envsubst` `config.ini`, `stdout` log symlink, PID 1 `SIGTERM` | **5** | `SOLAR-DOCKER-LAB-MODULE4` | [Guide](./Module4/README.md) · [Tasks](./Module4/Module4%20Tasks.md) |

---

## Lab Workflow

```mermaid
flowchart LR
    M1["Module 1<br/>Multi-Stage Go Build<br/>(baseline vs optimized)"] --> M2["Module 2<br/>Docker Compose Stack<br/>(Postgres + Redis + Internal Net)"]
    M1 --> M3["Module 3<br/>Private Registry v2<br/>(Push + V2 API + Trivy Scan)"]
    M3 --> M4["Module 4<br/>Legacy Flask Migration<br/>(Wheels + envsubst + SIGTERM)"]
```

---

## Prerequisites

- **Docker Engine:** `v24.0.0` or later (with non-root `docker` group membership or `sudo`)
- **Docker Compose Plugin:** `v2.20.0` or later (`docker compose version`)
- **Security Scanner:** Trivy CLI (`trivy --version`) or Docker Scout CLI plugin
- **Utilities:** `curl`, `jq`, `git`, and standard POSIX shell tools
- **Lab Workspace:** `~/docker-lab/{module1,module2,module3,module4}`

---

## Quick Start

### 1. Download & Enable the Verification Scripts

```bash
# Module 1: Build Optimization with Multi-Stage Dockerfiles
sudo wget -q -O /usr/bin/SOLAR-DOCKER-LAB-MODULE1 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module1/SOLAR-DOCKER-LAB-MODULE1
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE1

# Module 2: Multi-Container Orchestration with Docker Compose
sudo wget -q -O /usr/bin/SOLAR-DOCKER-LAB-MODULE2 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module2/SOLAR-DOCKER-LAB-MODULE2
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE2

# Module 3: Private Registry Deployment & Image Vulnerability Scanning
sudo wget -q -O /usr/bin/SOLAR-DOCKER-LAB-MODULE3 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module3/SOLAR-DOCKER-LAB-MODULE3
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE3

# Module 4: Containerizing Legacy Monolithic Applications
sudo wget -q -O /usr/bin/SOLAR-DOCKER-LAB-MODULE4 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Docker-Hands-On-Lab/Module4/SOLAR-DOCKER-LAB-MODULE4
sudo chmod +x /usr/bin/SOLAR-DOCKER-LAB-MODULE4
```

### 2. List Tasks in a Module

```bash
SOLAR-DOCKER-LAB-MODULE1 list
```

### 3. Grade a Task

Refer to each module's `Tasks.md` for the numbered problem statements, then run:

```bash
SOLAR-DOCKER-LAB-MODULE1 grade task1
SOLAR-DOCKER-LAB-MODULE1 grade task2
```

### Sample Output

```text
===================================================================
                 Exclusive task for Solar Student                  
   Grading MODULE_1 (Build Optimization with Multi-Stage Dockerfiles) - Task 3
===================================================================
✔ File /home/ubuntu/docker-lab/module1/.dockerignore excludes .git, *.md, and Dockerfile*
✔ Multi-stage Dockerfile uses golang:1.22-alpine builder and minimal alpine:3.20/distroless runtime
✔ Builder stage compiles static binary with stripped symbols (CGO_ENABLED=0, -ldflags '-s -w')
✔ Runtime stage copies artifact --from=builder and enforces non-root USER (10001)
✔ Runtime stage configures HEALTHCHECK and ENTRYPOINT/CMD
-----Task is Successful-----
```

---

## Important Grading Notes

Each module finishes with a cleanup task that removes running containers/volumes so ports `8080` and `5000` are free for subsequent modules. Grade live runtime checks **before** running each module's final cleanup task:

- **Module 1:** Grade `task5` (`payment-api-test` running on `:8080`) before `task6` (`docker rm -f payment-api-test`). Keep the `payment-gateway-api:baseline` and `payment-gateway-api:optimized` images for Module 3.
- **Module 2:** Grade `task3` and `task4` while the Compose stack is running, before `task5` (`docker compose down -v`).
- **Module 3:** Grade `task1`..`task4` while `enterprise-registry` is running on `:5000`, before `task5` (`docker rm -f enterprise-registry && docker volume rm registry_storage`).
- **Module 4:** Grade `task4` while `legacy-app-instance` is running on `:5000`, before stopping and removing it in `task5`.

---

## Directory Structure

```text
Docker-Hands-On-Lab/
├── README.md
├── Module1/
│   ├── Module1 Tasks.md
│   ├── README.md
│   └── SOLAR-DOCKER-LAB-MODULE1
├── Module2/
│   ├── Module2 Tasks.md
│   ├── README.md
│   └── SOLAR-DOCKER-LAB-MODULE2
├── Module3/
│   ├── Module3 Tasks.md
│   ├── README.md
│   └── SOLAR-DOCKER-LAB-MODULE3
└── Module4/
    ├── Module4 Tasks.md
    ├── README.md
    └── SOLAR-DOCKER-LAB-MODULE4
```
