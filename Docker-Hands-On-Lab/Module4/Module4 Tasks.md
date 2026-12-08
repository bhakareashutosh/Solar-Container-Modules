**Solar Training**

**Module 4: Containerizing Legacy Monolithic Applications — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Inside `~/docker-lab/module4`, create `requirements.txt` (`Flask==2.2.5`, `lxml==4.9.3`, `gunicorn==21.2.0`), `app.py` (reading `/app/config.ini`, logging to `/var/log/inventory/app.log`, and serving `/health` and `/api/v1/inventory`), and `config.ini.template` with `${APP_ENV}`, `${LOG_LEVEL}`, `${DB_URI}`, and `${DB_POOL_SIZE}` placeholders. |
| 2. | Create `~/docker-lab/module4/entrypoint.sh` (`#!/bin/sh`, default fallback environment exports, `envsubst < /app/config.ini.template > /app/config.ini`, symlinking `/var/log/inventory/app.log` to `/dev/stdout`, and `exec "$@"`) and make it executable (`chmod +x entrypoint.sh`). |
| 3. | Write the two-stage `~/docker-lab/module4/Dockerfile` (`python:3.11-slim-bookworm` builder compiling wheels with `gcc`, `libxml2-dev`, `libxslt1-dev`, and a hardened runtime stage without `gcc` running as UID `10002` with `HEALTHCHECK`, `ENTRYPOINT ["/app/entrypoint.sh"]`, and `gunicorn` `CMD`), then build `legacy-inventory-portal:v1.0.0`. |
| 4. | Run container `legacy-app-instance` on `-p 5000:5000` with `-e APP_ENV=staging`, `-e DB_URI=postgresql://admin:SecurePass@postgres-internal:5432/inventory_db`, and `-e DB_POOL_SIZE=25`, query `http://localhost:5000/api/v1/inventory`, and verify application logs appear in `docker logs legacy-app-instance`. |
| 5. | Stop `legacy-app-instance` (`time docker stop legacy-app-instance`) to verify graceful `SIGTERM` termination under 1.5–2 seconds, then remove the container (`docker rm legacy-app-instance`). |
