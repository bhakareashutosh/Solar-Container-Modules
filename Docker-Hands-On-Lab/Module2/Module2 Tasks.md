**Solar Training**

**Module 2: Multi-Container Orchestration with Docker Compose — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Copy the production application files (`go.mod`, `main.go`, `Dockerfile`, `.dockerignore`) from `~/docker-lab/module1` into `~/docker-lab/module2`. Create `~/docker-lab/module2/.env` (`PORT=8080`, `LOG_LEVEL=info`, `POSTGRES_DB=payment_db`, `POSTGRES_USER=pg_payment_admin`, `POSTGRES_PASSWORD`, `POSTGRES_PORT=5432`, `REDIS_PORT=6379`) and a sanitized `~/docker-lab/module2/.env.example` template with empty database credential values. |
| 2. | Create `~/docker-lab/module2/docker-compose.yml` defining `api` (`payment_gateway_api`), `db` (`postgres:16-alpine`, `payment_pg_db`), and `redis` (`redis:7-alpine`, `payment_cache_redis` with `--appendonly yes`), healthchecks (`pg_isready`, `redis-cli ping`), `depends_on` with `condition: service_healthy`, segmented bridge networks (`frontend_net` and `backend_net` with `internal: true`), and named volumes (`pg_data`, `redis_data`). |
| 3. | Deploy the stack in detached mode (`docker compose up -d --build`) and verify with `docker compose ps` that `payment_gateway_api`, `payment_pg_db`, and `payment_cache_redis` are all running and `healthy`. |
| 4. | Confirm `localhost:5432` is inaccessible directly from the host network, create table `test_ledger` in `payment_db` and insert `'tx_test_persistence'`, tear down and bring the stack back up (`docker compose down` then `docker compose up -d`), and verify `'tx_test_persistence'` persists in `test_ledger`. |
| 5. | Tear down the Docker Compose stack and purge its storage volumes (`docker compose down -v`). |
