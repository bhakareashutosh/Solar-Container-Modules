**Solar Training**

**Module 3: Working with Docker — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Write a `Dockerfile` for the Flask app using a `slim` base image, copying and installing `requirements.txt` first, setting a non-root `USER`, and defining `CMD`. |
| 2. | Build the image with `docker build -t flask-hello:1.0 .` and run the build command again. |
| 3. | Run the image in detached mode named `hello` publishing port `5000:5000` (`docker run -d --name hello -p 5000:5000 flask-hello:1.0`) and test `curl localhost:5000`. |
| 4. | Inspect container `hello` using `docker ps`, `docker inspect -f '{{.State.Status}}' hello`, `docker top hello`, and `docker stats --no-stream hello`. |
| 5. | Stop container `hello` using `docker stop hello`, then start it again using `docker start hello`. |
| 6. | Pause container `hello` (`docker pause hello`), test `curl localhost:5000` while paused, and then unpause it (`docker unpause hello`). |
| 7. | Try removing the running container with `docker rm hello`, then force-remove it with `docker rm -f hello`. |
| 8. | Add a `.dockerignore` file and a `HEALTHCHECK` instruction to the `Dockerfile`, rebuild and run the container, and check its health status in `docker ps`. |
| 9. | Create a Docker network named `wp-net` and a Docker volume named `db_data`. |
| 10. | Run `mysql:8.4` as `db` on `wp-net` with volume `db_data` and the four `MYSQL_` variables (`MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`). |
| 11. | Run `wordpress` as `wp` on `wp-net` with `-p 8080:80` connected to `db`. |
| 12. | Complete the WordPress installation at `http://<host>:8080`, publish a post, then remove (`docker rm -f wp`) and recreate `wp`. |
| 13. | Open a MySQL shell inside `db` (`docker exec -it db mysql -uwp -p wp`) and run `SHOW TABLES;`. |
| 14. | Recreate container `wp` with a wrong `WORDPRESS_DB_PASSWORD`. |
| 15. | Troubleshoot and fix `wp` using only `docker logs`, `docker inspect`, and `docker exec`, and record each command in `notes.txt`. |
| 16. | Add `--log-opt max-size=10m` to both `db` and `wp` containers, and set `--restart unless-stopped` on `wp`. |
