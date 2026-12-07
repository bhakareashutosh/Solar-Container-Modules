**Solar Training**

**Module 1: Linux Essentials for Containers — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Create a group named `team`, a user `alice` (member of `team`), and a user `bob`. Create `/srv/lab` with mode `755` owned by `alice:team`. As `alice`, create `/srv/lab/notes.txt` containing `secret` and `/srv/lab/hi.sh` that prints `hi`. |
| 2. | Set permissions on `/srv/lab/notes.txt` to `600`, then try to read `/srv/lab/notes.txt` as `bob` using `cat`. |
| 3. | Set permissions on `/srv/lab/notes.txt` to `644`, then as `bob` read `/srv/lab/notes.txt` with `cat` and attempt to append to it. |
| 4. | Set permissions on `/srv/lab/notes.txt` to `666`, then as `bob` append `x` to `/srv/lab/notes.txt` (`echo x >> /srv/lab/notes.txt`). |
| 5. | Set permissions on `/srv/lab/hi.sh` to `644`, then try to execute `./hi.sh` as `alice`. |
| 6. | Grant owner execute permission (`chmod u+x`) on `/srv/lab/hi.sh`, then run `./hi.sh` as `alice`. |
| 7. | Set permissions on `/srv/lab` to `750`, then try to list `/srv/lab` as `bob` (`ls /srv/lab`). |
| 8. | Create the directory `/srv/www` and add an `index.html` page inside it. |
| 9. | Create a user `webops` in group `devops`, set ownership of `/srv/www` to `webops:devops`, and set its mode to `750`. |
| 10. | Install `curl`, `jq`, and `vim` on the Ubuntu host using `apt`. |
| 11. | Write a `web.service` systemd unit to serve `/srv/www` on port `8080`, enable and start it, and check `systemctl status`. |
| 12. | Verify port `8080` is listening and responding to HTTP requests using `ss -tulpn` and `curl -I`. |
| 13. | Write a script named `check.sh` that searches the service logs with `grep` and exits with code `1` when errors are present. |
