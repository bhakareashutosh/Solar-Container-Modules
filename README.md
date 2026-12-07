<div align="center">

# Solar Container Training — Lab Verification Modules

[![Platform](https://img.shields.io/badge/Platform-Ubuntu%20Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#prerequisites)
[![Runtime](https://img.shields.io/badge/Runtime-Docker%20Engine-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#curriculum-overview)
[![Modules](https://img.shields.io/badge/Modules-3-0F766E?style=for-the-badge)](#curriculum-overview)
[![Gradable Tasks](https://img.shields.io/badge/Gradable%20Tasks-44-2563EB?style=for-the-badge)](#task-catalog)

Automated command-line task verification scripts for **Solar Training** hands-on container labs — covering Linux permissions & `systemd` host readiness, container kernel primitives (`cgroups`, `namespaces`, union filesystems), `Dockerfile` builds, container lifecycle management, and multi-container troubleshooting.

</div>

---

## Curriculum Overview

| Module | Topic | Labs | Tasks | Grader Binary | Docs |
| :-: | :--- | :--- | :-: | :--- | :--- |
| **1** | **Linux Essentials for Containers** | Lab 1: `chmod` & user permissions<br>Lab 2: Ubuntu web service & `systemd` | **13** | `SOLAR-CONTAINER-MODULE1` | [Guide](./Module1/README.md) · [Tasks](./Module1/Module1%20Tasks.md) |
| **2** | **Container Fundamentals** | Lab 1: Install Docker & map architecture<br>Lab 2: `cgroups`, `namespaces` & layers | **15** | `SOLAR-CONTAINER-MODULE2` | [Guide](./Module2/README.md) · [Tasks](./Module2/Module2%20Tasks.md) |
| **3** | **Working with Docker** | Lab 1: `Dockerfile` & container lifecycle<br>Lab 2: WordPress + MySQL deploy & fix | **16** | `SOLAR-CONTAINER-MODULE3` | [Guide](./Module3/README.md) · [Tasks](./Module3/Module3%20Tasks.md) |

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

Run on your Ubuntu lab host to install all three module graders into `/usr/bin`:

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

### 2. List Tasks in Any Module

```bash
SOLAR-CONTAINER-MODULE1 list
SOLAR-CONTAINER-MODULE2 list
SOLAR-CONTAINER-MODULE3 list
```

### 3. Grade a Task

You can grade any task using **either** its lab sheet **Task ID** (`L1-Setup`, `L1-01`, `L2-04`, `L1-Extra`) **or** its sequential **task alias** (`task1`, `task2`, ...):

```bash
# Using sheet Task IDs
sudo SOLAR-CONTAINER-MODULE1 grade L1-Setup
sudo SOLAR-CONTAINER-MODULE1 grade L1-01

# Using sequential task numbers
sudo SOLAR-CONTAINER-MODULE1 grade task1
```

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

## Task Catalog

<details open>
<summary><strong>Module 1 — Linux Essentials for Containers (13 Tasks)</strong></summary>

<br>

| Task ID | Alias | Type | Lab | Verification Summary |
| :-: | :-: | :-: | :--- | :--- |
| `L1-Setup` | `task1` | Setup | Lab 1: `chmod` | `team` group, `alice` (in `team`), `bob`, `/srv/lab` (`755` `alice:team`), `notes.txt` (`secret`), `hi.sh` (`hi`) |
| `L1-01` | `task2` | Required | Lab 1: `chmod` | `chmod 600 notes.txt`; `bob` reading returns `Permission denied` |
| `L1-02` | `task3` | Required | Lab 1: `chmod` | `chmod 644 notes.txt`; `bob` can read, append denied |
| `L1-03` | `task4` | Required | Lab 1: `chmod` | `chmod 666 notes.txt`; `bob` can write and appended `x` |
| `L1-04` | `task5` | Required | Lab 1: `chmod` | `chmod 644 hi.sh`; `alice` executing `./hi.sh` denied (no `x` bit) |
| `L1-05` | `task6` | Required | Lab 1: `chmod` | `chmod u+x hi.sh`; `alice` executing `./hi.sh` prints `hi` |
| `L1-06` | `task7` | Required | Lab 1: `chmod` | `chmod 750 /srv/lab`; `bob` listing `/srv/lab` denied |
| `L2-01` | `task8` | Required | Lab 2: Web Host | `/srv/www` exists and contains `index.html` |
| `L2-02` | `task9` | Required | Lab 2: Web Host | `webops` user in `devops` group; `/srv/www` owned by `webops:devops` with mode `750` |
| `L2-03` | `task10` | Required | Lab 2: Web Host | `curl`, `jq`, and `vim` installed via `apt` |
| `L2-04` | `task11` | Required | Lab 2: Web Host | `web.service` exists, is `enabled`, and is `active` |
| `L2-05` | `task12` | Required | Lab 2: Web Host | Port `8080` listening in `ss -tulpn` and answering `curl -I` |
| `L2-06` | `task13` | Required | Lab 2: Web Host | `check.sh` greps service logs and exits `1` when errors are present |

</details>

<details>
<summary><strong>Module 2 — Container Fundamentals (15 Tasks)</strong></summary>

<br>

| Task ID | Alias | Type | Lab | Verification Summary |
| :-: | :-: | :-: | :--- | :--- |
| `L1-01` | `task1` | Required | Lab 1: Install Docker | Conflicting packages (`docker.io`, `podman-docker`, `containerd`, `runc`) absent |
| `L1-02` | `task2` | Required | Lab 1: Install Docker | Docker GPG key & `/etc/apt/sources.list.d/docker.sources` configured; `download.docker.com` in `apt` cache |
| `L1-03` | `task3` | Required | Lab 1: Install Docker | `docker-ce`, `docker-ce-cli`, `containerd.io`, `buildx` & `compose` plugins installed; `docker` active |
| `L1-04` | `task4` | Required | Lab 1: Install Docker | `hello-world` container output prints `"Hello from Docker!"` |
| `L1-05` | `task5` | Required | Lab 1: Install Docker | User added to `docker` group and re-logged in; `docker ps` works without `sudo` |
| `L1-06` | `task6` | Required | Lab 1: Install Docker | `docker version` shows Client & Server; `dockerd` and `containerd` running |
| `L1-Extra` | `task7` | Optional | Lab 1: Install Docker | Storage Driver, Cgroup Driver, and Default Runtime recorded from `docker info` |
| `L2-01` | `task8` | Required | Lab 2: Inspect Container | `web` container (`nginx`) running with `--cpus 0.5` and `--memory 128m` |
| `L2-02` | `task9` | Required | Lab 2: Inspect Container | `docker stats --no-stream web` shows `128MiB` limit |
| `L2-03` | `task10` | Required | Lab 2: Inspect Container | Cgroup v2 `memory.max` equals `134217728` |
| `L2-04` | `task11` | Required | Lab 2: Inspect Container | `lsns` for `web` PID lists `mnt`, `uts`, `ipc`, `pid`, `net` |
| `L2-05` | `task12` | Required | Lab 2: Inspect Container | Host and `web` container report two different hostnames |
| `L2-06` | `task13` | Required | Lab 2: Inspect Container | `/tmp/f` (`hi`) appears as `A /tmp/f` in `docker diff web` |
| `L2-07` | `task14` | Required | Lab 2: Inspect Container | `web` removed; fresh `nginx` container confirms `/tmp/f` is gone |
| `L2-Extra` | `task15` | Optional | Lab 2: Inspect Container | Reflection associating steps with `cgroups`, `namespaces`, and union filesystem |

</details>

<details>
<summary><strong>Module 3 — Working with Docker (16 Tasks)</strong></summary>

<br>

| Task ID | Alias | Type | Lab | Verification Summary |
| :-: | :-: | :-: | :--- | :--- |
| `L1-01` | `task1` | Required | Lab 1: `Dockerfile` | `FROM` (`slim`), `COPY` (`requirements` first), `RUN`, non-root `USER`, and `CMD` |
| `L1-02` | `task2` | Required | Lab 1: `Dockerfile` | `flask-hello:1.0` built; rebuild reports `CACHED` layers |
| `L1-03` | `task3` | Required | Lab 1: `Dockerfile` | `hello` container running `-p 5000:5000`; `curl localhost:5000` returns greeting |
| `L1-04` | `task4` | Required | Lab 1: `Dockerfile` | Status `running`, single `python` process in `docker top`, live `docker stats` |
| `L1-05` | `task5` | Required | Lab 1: `Dockerfile` | `docker stop hello` (`Exited (0)`) followed by `docker start hello` (`Up`) |
| `L1-06` | `task6` | Required | Lab 1: `Dockerfile` | `docker pause` and `docker unpause` events verified; `curl` works after unpause |
| `L1-07` | `task7` | Required | Lab 1: `Dockerfile` | `hello` container removed (`docker rm -f hello`) |
| `L1-Extra` | `task8` | Optional | Lab 1: `Dockerfile` | `.dockerignore` and `HEALTHCHECK` configured; container reports `healthy` |
| `L2-01` | `task9` | Required | Lab 2: WordPress + MySQL | `wp-net` network and `db_data` volume created |
| `L2-02` | `task10` | Required | Lab 2: WordPress + MySQL | `mysql:8.4` running as `db` with 4 `MYSQL_` vars; logs show `ready for connections` |
| `L2-03` | `task11` | Required | Lab 2: WordPress + MySQL | `wordpress` running as `wp` on `wp-net` (`-p 8080:80`); installer reachable |
| `L2-04` | `task12` | Required | Lab 2: WordPress + MySQL | Install completed, post published, `wp` recreated, post persists in MySQL |
| `L2-05` | `task13` | Required | Lab 2: WordPress + MySQL | `SHOW TABLES` in MySQL lists `wp_posts` and all `wp_*` tables |
| `L2-06` | `task14` | Required | Lab 2: WordPress + MySQL | Recreated `wp` with wrong `WORDPRESS_DB_PASSWORD` shows DB connection error |
| `L2-07` | `task15` | Required | Lab 2: WordPress + MySQL | Fixed using `logs`, `inspect`, and `exec`; site loads & commands recorded in `notes.txt` |
| `L2-Extra` | `task16` | Optional | Lab 2: WordPress + MySQL | `--log-opt max-size=10m` on both containers; `--restart unless-stopped` on `wp` |

</details>

---

## Important Grading Notes for Students

1. **Grade sequential labs step-by-step:** Several labs intentionally mutate or tear down earlier state as you progress:
   - **Module 1 Lab 1 (`L1-01` → `L1-06`):** Each step changes `chmod` permissions on `notes.txt`, `hi.sh`, or `/srv/lab`. Run `grade` right after each step.
   - **Module 2 Lab 2 (`L2-01` → `L2-07`):** Grade `L2-01`..`L2-06` before running `L2-07` (`docker rm -f web`).
   - **Module 3 Lab 1 (`L1-03` → `L1-07`):** Grade `L1-03`..`L1-06` before removing `hello` in `L1-07`.
   - **Module 3 Lab 2 (`L2-06` → `L2-07`):** Grade `L2-06` while `wp` is intentionally broken, then fix `wp` and grade `L2-07`.
2. **Batch checks for additive labs:** You can also run `sudo SOLAR-CONTAINER-MODULE1 grade lab2` or `SOLAR-CONTAINER-MODULE2 grade lab1` to verify all steps in those additive labs at once.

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
