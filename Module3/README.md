# Module 3: Working with Docker

This directory contains the task verification script for **Module 3: Working with Docker**. You can find all problem statements in [`Module3 Tasks.md`](./Module3%20Tasks.md).

## Getting Started

### Prerequisites

- Ubuntu Linux operating system with Docker Engine running

### Downloading the Script

Run the following command on your Ubuntu terminal to download `SOLAR-CONTAINER-MODULE3` into `/usr/bin`:

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module3/SOLAR-CONTAINER-MODULE3
```

### Giving Execute Permission

```bash
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE3
```

## Usage

List all tasks in Module 3:

```bash
SOLAR-CONTAINER-MODULE3 list
```

Grade any task using either its sheet **Task ID** (`L1-01` .. `L2-Extra`) or sequential **task number** (`task1` .. `task16`):

```bash
SOLAR-CONTAINER-MODULE3 grade L1-01
SOLAR-CONTAINER-MODULE3 grade L2-06
SOLAR-CONTAINER-MODULE3 grade L2-07
```

Or using sequential task numbers:

```bash
SOLAR-CONTAINER-MODULE3 grade task1
```

> **Tips:**
> - **Lab 1:** Run `SOLAR-CONTAINER-MODULE3` from inside your Flask project directory (or set `DOCKERFILE_PATH=/path/to/Dockerfile`), and grade `L1-03` .. `L1-06` before removing `hello` in `L1-07`.
> - **Lab 2:** Grade `L2-06` right after recreating `wp` with an intentionally wrong `WORDPRESS_DB_PASSWORD`, then fix `wp`, record your `logs`, `inspect`, and `exec` commands in `notes.txt`, and grade `L2-07`.
