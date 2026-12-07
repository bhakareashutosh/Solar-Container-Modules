# Module 1: Linux Essentials for Containers

This directory contains the task verification script for **Module 1: Linux Essentials for Containers**. You can find all problem statements in [`Module1 Tasks.md`](./Module1%20Tasks.md).

## Getting Started

### Prerequisites

- Ubuntu Linux operating system with `sudo` access

### Downloading the Script

Run the following command on your Ubuntu terminal to download `SOLAR-CONTAINER-MODULE1` into `/usr/bin`:

```bash
sudo wget -P /usr/bin https://raw.githubusercontent.com/bhakareashutosh/Solar-Container-Modules/main/Module1/SOLAR-CONTAINER-MODULE1
```

### Giving Execute Permission

```bash
sudo chmod +x /usr/bin/SOLAR-CONTAINER-MODULE1
```

## Usage

List all tasks in Module 1:

```bash
SOLAR-CONTAINER-MODULE1 list
```

Grade any task using either its sheet **Task ID** (`L1-Setup`, `L1-01` .. `L2-06`) or sequential **task number** (`task1` .. `task13`):

```bash
sudo SOLAR-CONTAINER-MODULE1 grade L1-Setup
sudo SOLAR-CONTAINER-MODULE1 grade L1-01
```

Or using sequential task numbers:

```bash
sudo SOLAR-CONTAINER-MODULE1 grade task1
```

> **Important:**
> - **Lab 1 (`L1-Setup` .. `L1-06`):** Each step changes `chmod` permissions on `/srv/lab/notes.txt`, `/srv/lab/hi.sh`, or `/srv/lab`. Run `grade` right after completing each step.
> - **Lab 2 (`L2-01` .. `L2-06`):** Grade individually or run all Lab 2 checks together with `sudo SOLAR-CONTAINER-MODULE1 grade lab2`.
