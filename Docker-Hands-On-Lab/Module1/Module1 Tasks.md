**Solar Training**

**Module 1: Build Optimization with Multi-Stage Dockerfiles — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Initialize the lab workspace `~/docker-lab/{module1,module2,module3,module4}`. Inside `~/docker-lab/module1`, create `go.mod` (`module payment-gateway-api`, `go 1.22`) and `main.go` exposing `/health` and `/api/v1/charge` on `PORT` (default `8080`). |
| 2. | Create the single-stage `~/docker-lab/module1/Dockerfile.baseline` based on `golang:1.22` and build the baseline image `payment-gateway-api:baseline`. |
| 3. | Create `~/docker-lab/module1/.dockerignore` (excluding `.git`, `.gitignore`, `*.md`, `Dockerfile*`, `LICENSE`) and write the two-stage `~/docker-lab/module1/Dockerfile` (`golang:1.22-alpine` builder compiling a stripped static binary `CGO_ENABLED=0` `-ldflags="-s -w"`, and `alpine:3.20` runtime running as UID `10001` with a `HEALTHCHECK` on `/health`). |
| 4. | Build the production image `payment-gateway-api:optimized` and compare its image size against `payment-gateway-api:baseline`. |
| 5. | Run a detached container named `payment-api-test` publishing `-p 8080:8080` from `payment-gateway-api:optimized`, verify it executes under UID `10001`, wait for its health status to reach `healthy`, and test `http://localhost:8080/health`. |
| 6. | Remove the test container `payment-api-test` (`docker rm -f payment-api-test`) while keeping `payment-gateway-api:baseline` and `payment-gateway-api:optimized` for later modules. |
