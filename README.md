<div align="center">

# Solar Container Training — Lab Verification Modules

[![Platform](https://img.shields.io/badge/Platform-Ubuntu%20Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#prerequisites)
[![Runtime](https://img.shields.io/badge/Runtime-Docker%20Engine-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#curriculum-overview)
[![Modules](https://img.shields.io/badge/Modules-3-0F766E?style=for-the-badge)](#curriculum-overview)
[![Gradable Tasks](https://img.shields.io/badge/Gradable%20Tasks-44-2563EB?style=for-the-badge)](#curriculum-overview)

Automated command-line task verification scripts for **Solar Training** hands-on container labs — covering Linux permissions & `systemd` host readiness, container kernel primitives (`cgroups`, `namespaces`, union filesystems), `Dockerfile` builds, container lifecycle management, and multi-container troubleshooting.

</div>

---

## Curriculum Overview

| Module | Topic | Labs | Tasks | Grader Binary | Docs |
| :-: | :--- | :--- | :-: | :--- | :--- |
| **1** | **Linux Essentials for Containers** | Lab 1: Test user permissions with `chmod`<br>Lab 2: Prepare an Ubuntu host to run a web service | **13** | `SOLAR-CONTAINER-MODULE1` | [Guide](./Module1/README.md) · [Tasks](./Module1/Module1%20Tasks.md) |
| **2** | **Container Fundamentals** | Lab 1: Install Docker and map its architecture<br>Lab 2: Limit, inspect and change a running container | **15** | `SOLAR-CONTAINER-MODULE2` | [Guide](./Module2/README.md) · [Tasks](./Module2/Module2%20Tasks.md) |
| **3** | **Working with Docker** | Lab 1: Write a `Dockerfile` and drive the lifecycle<br>Lab 2: Deploy WordPress and MySQL, then fix it | **16** | `SOLAR-CONTAINER-MODULE3` | [Guide](./Module3/README.md) · [Tasks](./Module3/Module3%20Tasks.md) |

---

## Learning Path

```mermaid
flowchart LR
    M1["Module 1<br/>Linux Essentials<br/>(Users, chmod, systemd, ports)"] --> M2["Module 2<br/>Container Fundamentals<br/>(Docker Engine, cgroups, namespaces, layers)"]
    M2 --> M3["Module 3<br/>Working with Docker<br/>(Dockerfiles, caching, networks, volumes, debugging)"]
```

---

## Prerequisites

- **OS:** Ubuntu Linux (`22.04 LTS` / `24.04 LTS` or newer)
- **Privileges:** `sudo` access on the lab VM
- **Tools:** `wget` (or `curl`) to download the verification binaries into `/usr/bin`

---

## Quick Start

### 1. Download & Enable the Verification Scripts

Run on your Ubuntu lab host to install the module graders into `/usr/bin`:

```bash
# Module 1: Linux Essentials for Containers
sudo wget -q -O /usr/bin/SOLAR-CONTAINER-MODULE1 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module1/SOLAR-CONTAINER-MODULE1
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE1

# Module 2: Container Fundamentals
sudo wget -q -O /usr/bin/SOLAR-CONTAINER-MODULE2 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module2/SOLAR-CONTAINER-MODULE2
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE2

# Module 3: Working with Docker
sudo wget -q -O /usr/bin/SOLAR-CONTAINER-MODULE3 \
  https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module3/SOLAR-CONTAINER-MODULE3
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE3
```

### 2. Grade a Task

Refer to each module's `Tasks.md` for the problem statements (`1.` through `N.`), then grade any task with `grade task<N>`:

```bash
sudo SOLAR-CONTAINER-MODULE1 grade task1
sudo SOLAR-CONTAINER-MODULE1 grade task2
```

*(Lab sheet IDs such as `L1-Setup`, `L1-01`, `L2-01` and `SOLAR-CONTAINER-MODULE1 list` are also supported.)*

### Sample Output

```text
===================================================================
                 Exclusive task for Solar Student                  
         Grading MODULE_3 (Working with Docker) - L1-01 (task1) 
===================================================================
ℹ Inspecting Dockerfile: /home/ubuntu/flask-app/Dockerfile
✔ FROM uses a slim base image
✔ COPY copies requirements first (before RUN install and app COPY) for optimal layer caching
✔ RUN instruction is present
✔ Non-root USER instruction is configured (USER appuser)
✔ CMD instruction is present
-----Task is Successful-----
```

---

## Important Grading Notes for Students

1. **Grade sequential labs step-by-step:** Several labs intentionally modify or remove earlier resources as you progress:
   - **Module 1 (`task2` → `task7`):** Each step changes `chmod` permissions on `notes.txt`, `hi.sh`, or `/srv/lab`. Run `grade` right after completing each step.
   - **Module 2 (`task8` → `task14`):** Grade `task8`..`task13` before running `task14` (`docker rm -f web`).
   - **Module 3 (`task3` → `task7`):** Grade `task3`..`task6` before removing `hello` in `task7`.
   - **Module 3 (`task14` → `task15`):** Grade `task14` while `wp` is intentionally broken, then fix `wp` and grade `task15`.
2. **Batch checks for additive labs:** You can run `sudo SOLAR-CONTAINER-MODULE1 grade lab2` or `SOLAR-CONTAINER-MODULE2 grade lab1` to verify all steps in those additive labs at once.

---

## Repository Structure

```text
Solar-Container-Modules/
├── README.md
├── Module1/
│   ├── Module1 Tasks.md
│   ├── README.md
│   └── SOLAR-CONTAINER-MODULE1
├── Module2/
│   ├── Module2 Tasks.md
│   ├── README.md
│   └── SOLAR-CONTAINER-MODULE2
└── Module3/
    ├── Module3 Tasks.md
    ├── README.md
    └── SOLAR-CONTAINER-MODULE3
```
