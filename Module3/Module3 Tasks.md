**Solar Training**

**Module 3: Working with Docker — Gradable Tasks**

### Lab 1: Write a Dockerfile and drive the lifecycle

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L1-01` | `task1` | Required | Write a `Dockerfile` for the Flask app: `slim` base, `requirements` first, non-root `USER`. | File has `FROM` (`slim`), `COPY` (requirements first), `RUN`, non-root `USER`, and `CMD` |
| `L1-02` | `task2` | Required | `docker build -t flask-hello:1.0 .` and run it again. | Second build shows `CACHED` steps |
| `L1-03` | `task3` | Required | `docker run -d --name hello -p 5000:5000 flask-hello:1.0` | `curl localhost:5000` returns the greeting |
| `L1-04` | `task4` | Required | Inspect it: `docker ps`, `inspect -f '{{.State.Status}}'`, `top`, `stats`. | Status `running`; one `python` process |
| `L1-05` | `task5` | Required | `docker stop hello`, then `docker start hello`. | `STATUS` goes `Exited (0)`, then `Up` |
| `L1-06` | `task6` | Required | `docker pause` and `unpause hello`; `curl` while paused. | `curl` hangs while paused, works after |
| `L1-07` | `task7` | Required | `docker rm hello` (fails), then `docker rm -f hello`. | Error on a running container; then gone |
| `L1-Extra` | `task8` | Optional | Stretch: add a `.dockerignore` and a `HEALTHCHECK`, then watch the health status in `docker ps`. | `.dockerignore` and `HEALTHCHECK` exist; `healthy` status visible in `docker ps` |

---

### Lab 2: Deploy WordPress and MySQL, then fix it

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L2-01` | `task9` | Required | Create network `wp-net` and volume `db_data`. | `docker network ls` and `volume ls` list them |
| `L2-02` | `task10` | Required | Run `mysql:8.4` as `db` with the four `MYSQL_` variables. | `docker logs db` shows `ready for connections` |
| `L2-03` | `task11` | Required | Run `wordpress` as `wp` on `wp-net` with `-p 8080:80`. | Browser / `curl` at `http://<host>:8080` shows the installer |
| `L2-04` | `task12` | Required | Finish the install, write a post, then `docker rm -f wp` and run it again. | Your post is still there (data lives in MySQL) |
| `L2-05` | `task13` | Required | `docker exec -it db mysql -uwp -p wp`, then `SHOW TABLES;` | `wp_posts` and other `wp_` tables listed |
| `L2-06` | `task14` | Required | Break it: recreate `wp` with a wrong `WORDPRESS_DB_PASSWORD`. | `Error establishing a database connection` |
| `L2-07` | `task15` | Required | Fix it using only `logs`, `inspect`, and `exec`; record each command in `notes.txt`. | Site loads again; notes list the steps |
| `L2-Extra` | `task16` | Optional | Stretch: add `--log-opt max-size=10m` to both containers and `--restart unless-stopped` to `wp`. | Both containers have `max-size=10m`; `wp` restart policy is `unless-stopped` |
