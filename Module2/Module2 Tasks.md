**Solar Training**

**Module 2: Container Fundamentals — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Remove conflicting packages using `apt`: `docker.io`, `podman-docker`, `containerd`, and `runc`. |
| 2. | Add Docker's GPG key and configure `/etc/apt/sources.list.d/docker.sources`, then run `sudo apt update`. |
| 3. | Install `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, and `docker-compose-plugin`, and verify the `docker` service is active. |
| 4. | Run `sudo docker run hello-world`. |
| 5. | Add your user to the `docker` group, log in again, and run `docker ps` without `sudo`. |
| 6. | Check client and server versions with `docker version`, and locate the `dockerd` and `containerd` processes (`ps -ef \| grep -E 'dockerd\|containerd'`). |
| 7. | Run `docker info` and note the Storage Driver, Cgroup Driver, and Default Runtime. |
| 8. | Run an `nginx` container in detached mode named `web` limited to `0.5` CPUs and `128m` memory (`docker run -d --name web --cpus 0.5 --memory 128m nginx`). |
| 9. | Inspect container `web` resource limits using `docker stats --no-stream web`. |
| 10. | Read the cgroup memory limit for container `web` from `/sys/fs/cgroup/system.slice/docker-<ID>.scope/memory.max`. |
| 11. | List the namespaces of container `web` using `sudo lsns -p $(docker inspect -f '{{.State.Pid}}' web)`. |
| 12. | Compare the host hostname (`hostname`) with the container hostname (`docker exec web hostname`). |
| 13. | Create `/tmp/f` inside container `web` (`docker exec web sh -c 'echo hi > /tmp/f'`) and inspect changes with `docker diff web`. |
| 14. | Force-remove container `web` (`docker rm -f web`), then run `docker run --rm nginx cat /tmp/f`. |
| 15. | Reflect on Lab 2 and identify which steps demonstrated `namespaces`, which demonstrated `cgroups`, and which demonstrated the union file system. |
