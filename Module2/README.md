# Module 2: Container Fundamentals

This directory contains the task verification script for **Module 2: Container Fundamentals**. You can find all problem statements in [`Module2 Tasks.md`](./Module2%20Tasks.md).

## Getting Started

### Prerequisites

- Ubuntu Linux operating system with `sudo` access

### Downloading the Script

Run the following command on your Ubuntu terminal to download `SOLAR-CONTAINER-MODULE2` into `/usr/bin`:

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module2/SOLAR-CONTAINER-MODULE2
```

### Giving Execute Permission

```bash
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE2
```

## Usage

List all tasks in Module 2:

```bash
SOLAR-CONTAINER-MODULE2 list
```

Grade any task using either its sheet **Task ID** (`L1-01` .. `L2-Extra`) or sequential **task number** (`task1` .. `task15`):

```bash
SOLAR-CONTAINER-MODULE2 grade L1-01
SOLAR-CONTAINER-MODULE2 grade L1-05
sudo SOLAR-CONTAINER-MODULE2 grade L2-04
```

Or using sequential task numbers:

```bash
SOLAR-CONTAINER-MODULE2 grade task1
```

> **Notes:**
> - Run `L1-05` as your regular non-root user (without `sudo`) after logging back in to verify `docker ps` works without `sudo`.
> - Run `L2-04` with `sudo` because `lsns` requires root privileges to inspect container namespaces.
> - Grade `L2-01` through `L2-06` **before** running `L2-07` (`docker rm -f web`), since `L2-07` removes the `web` container.
