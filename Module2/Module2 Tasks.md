**Solar Training**

**Module 2: Container Fundamentals — Gradable Tasks**

### Lab 1: Install Docker and map its architecture

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L1-01` | `task1` | Required | Remove conflicting packages: `docker.io`, `podman-docker`, `containerd`, `runc`. | `apt` removes them or reports none installed |
| `L1-02` | `task2` | Required | Add Docker's GPG key and the `/etc/apt/sources.list.d/docker.sources` file. | `sudo apt update` lists `download.docker.com` |
| `L1-03` | `task3` | Required | Install `docker-ce`, `docker-ce-cli`, `containerd.io`, and the two plugins (`docker-buildx-plugin`, `docker-compose-plugin`). | `systemctl status docker` shows `active (running)` |
| `L1-04` | `task4` | Required | Run `sudo docker run hello-world`. | `"Hello from Docker!"` is printed |
| `L1-05` | `task5` | Required | Add yourself to the `docker` group, then log in again. | `docker ps` works without `sudo` |
| `L1-06` | `task6` | Required | Find each piece: `docker version`, then `ps -ef \| grep -E 'dockerd\|containerd'`. | Client and Server versions; `dockerd` and `containerd` processes running |
| `L1-Extra` | `task7` | Optional | Stretch: run `docker info` and note the Storage Driver, Cgroup Driver, and Default Runtime (in `docker-info.txt` or interactively). | Storage Driver, Cgroup Driver, and Default Runtime recorded |

---

### Lab 2: Limit, inspect and change a running container

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L2-01` | `task8` | Required | `docker run -d --name web --cpus 0.5 --memory 128m nginx` | `docker ps` shows `web` Up |
| `L2-02` | `task9` | Required | `docker stats --no-stream web` | `MEM LIMIT` shows `128MiB` |
| `L2-03` | `task10` | Required | `cat /sys/fs/cgroup/system.slice/docker-<ID>.scope/memory.max` | `134217728` |
| `L2-04` | `task11` | Required | `sudo lsns -p $(docker inspect -f '{{.State.Pid}}' web)` | `mnt`, `uts`, `ipc`, `pid`, `net` listed |
| `L2-05` | `task12` | Required | `hostname; docker exec web hostname` | Two different hostnames |
| `L2-06` | `task13` | Required | `docker exec web sh -c 'echo hi > /tmp/f'; docker diff web` | `A /tmp/f` in the writable layer |
| `L2-07` | `task14` | Required | `docker rm -f web; docker run --rm nginx cat /tmp/f` | `No such file`: the layer is gone |
| `L2-Extra` | `task15` | Optional | Reflect: which steps showed namespaces, which showed cgroups, and which showed the union file system? | Steps accurately associated with namespaces, cgroups, and union file system |
