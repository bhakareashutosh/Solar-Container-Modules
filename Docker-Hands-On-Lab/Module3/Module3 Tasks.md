**Solar Training**

**Module 3: Private Registry Deployment & Image Vulnerability Scanning — Gradable Tasks**

| **Sr. No.** | **Tasks** |
| :-: | :--- |
| 1. | Run a local Docker Registry (`registry:2`) container in detached mode named `enterprise-registry`, exposed on `-p 5000:5000`, with `--restart=always` and named volume `registry_storage:/var/lib/registry`. |
| 2. | Tag `payment-gateway-api:optimized` as `localhost:5000/payment-gateway-api:v1.0.0` and `payment-gateway-api:baseline` as `localhost:5000/payment-gateway-api:baseline`, then push both images to `localhost:5000`. |
| 3. | Query the Registry V2 HTTP REST API (`http://localhost:5000/v2/_catalog` and `http://localhost:5000/v2/payment-gateway-api/tags/list`) to confirm the published repository and tags. |
| 4. | Scan `localhost:5000/payment-gateway-api:baseline` and `localhost:5000/payment-gateway-api:v1.0.0` for `HIGH,CRITICAL` vulnerabilities using Trivy (`trivy image --severity HIGH,CRITICAL --exit-code 1 localhost:5000/payment-gateway-api:v1.0.0`) or Docker Scout. |
| 5. | Clean up the local registry by removing container `enterprise-registry` (`docker rm -f enterprise-registry`) and volume `registry_storage` (`docker volume rm registry_storage`). |
