**Solar Training**

**Module 1: Linux Essentials for Containers — Gradable Tasks**

### Lab 1: Test user permissions with `chmod`

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L1-Setup` | `task1` | Setup | Create group `team`, user `alice` (member of `team`), and user `bob`; create `/srv/lab` with mode `755` owned by `alice:team`; as `alice`, create `/srv/lab/notes.txt` containing `secret` and `/srv/lab/hi.sh` printing `hi`. | Users, group, directory, and files exist as specified. |
| `L1-01` | `task2` | Required | `chmod 600 notes.txt`; as `bob`: `cat notes.txt` | `Permission denied` |
| `L1-02` | `task3` | Required | `chmod 644 notes.txt`; as `bob`: `cat`, then append | Read OK, write denied |
| `L1-03` | `task4` | Required | `chmod 666 notes.txt`; as `bob`: `echo x >> notes.txt` | Anyone can write (`x` appended) |
| `L1-04` | `task5` | Required | `chmod 644 hi.sh`; as `alice`: `./hi.sh` | Denied: no `x` bit |
| `L1-05` | `task6` | Required | `chmod u+x hi.sh`; as `alice`: `./hi.sh` | Prints: `hi` |
| `L1-06` | `task7` | Required | `chmod 750 /srv/lab`; as `bob`: `ls /srv/lab` | Folder denied |

---

### Lab 2: Prepare an Ubuntu host to run a web service

| **Task ID** | **Alias** | **Type** | **Task** | **Expected Result / Check** |
| :-: | :-: | :-: | :--- | :--- |
| `L2-01` | `task8` | Required | Create `/srv/www` and add an `index.html` page. | `/srv/www` exists and contains `index.html` |
| `L2-02` | `task9` | Required | Add user `webops` in group `devops`; give `/srv/www` ownership `webops:devops` and mode `750`. | `webops` belongs to `devops`; `/srv/www` ownership is `webops:devops` and mode is `750` |
| `L2-03` | `task10` | Required | Install `curl`, `jq`, and `vim` with `apt`. | `curl`, `jq`, and `vim` are installed |
| `L2-04` | `task11` | Required | Write `web.service`, enable it, and check `systemctl status`. | `web.service` exists, is enabled, and is active |
| `L2-05` | `task12` | Required | Prove port `8080` answers using `ss -tulpn` and `curl -I`. | `ss` shows port `8080` listening; `curl -I` receives an HTTP response |
| `L2-06` | `task13` | Required | Write `check.sh` that greps the logs and exits `1` on errors. | `check.sh` searches logs and returns exit code `1` when errors are present |
