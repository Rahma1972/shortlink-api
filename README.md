# shortlink-api

A small URL shortener REST API built with **Spring Boot 4 / Java 21**, used as the base of a complete DevOps pipeline: Git workflow, CI/CD, Docker, Kubernetes, observability (metrics, logs, tracing) and security scans (SAST + DAST).

Docker image: <https://hub.docker.com/r/rtopcu2004/shortlink-api>

## API

Links are stored in memory (no database).

| Method | Endpoint | Description |
|---|---|---|
| POST | `/shorten` | Create a short link. Body: `{"url": "https://...", "alias": "optional"}` |
| GET | `/{code}` | Redirect (`302`) to the original URL |
| GET | `/stats/{code}` | Link details and click count |
| GET | `/links?limit=10` | Most clicked links |
| DELETE | `/{code}` | Delete a link |
| GET | `/actuator/health` | Health check |
| GET | `/actuator/prometheus` | Prometheus metrics |

### Examples (PowerShell)

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8080/shorten -ContentType "application/json" -Body '{"url":"https://example.com","alias":"demo"}'
curl.exe -i http://localhost:8080/demo
Invoke-RestMethod http://localhost:8080/stats/demo
Invoke-RestMethod http://localhost:8080/links
Invoke-RestMethod -Method Delete http://localhost:8080/demo
```

### Examples (curl, Linux/macOS)

```bash
curl -X POST http://localhost:8080/shorten -H "Content-Type: application/json" -d '{"url":"https://example.com","alias":"demo"}'
curl -i http://localhost:8080/demo
curl http://localhost:8080/stats/demo
```

## Run locally

Prerequisites: Java 21 (Maven is provided by the wrapper).

```bash
./mvnw test
./mvnw spring-boot:run
```

On Windows PowerShell, use `.\mvnw` instead of `./mvnw`. The API listens on <http://localhost:8080>.

## Docker

Run the published image:

```bash
docker run --rm -p 8080:8080 rtopcu2004/shortlink-api:latest
```

Or build it yourself (multi-stage `Dockerfile`):

```bash
docker build -t shortlink-api:local .
docker run --rm -p 8080:8080 shortlink-api:local
```

## Docker Compose (API + observability stack)

```bash
docker compose up
```

| Service | URL |
|---|---|
| API | <http://localhost:8080> |
| Prometheus | <http://localhost:9090> |
| Grafana (admin / admin) | <http://localhost:3000> |
| Jaeger | <http://localhost:16686> |

In Grafana, add a Prometheus data source with the URL `http://prometheus:9090`.

## Kubernetes (minikube)

```bash
minikube start --driver=docker
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward svc/shortlink 8080:8080
```

The manifests are in `k8s/` (Deployment with readiness and liveness probes, and a Service).

## Observability

- **Metrics**: Micrometer and Prometheus at `/actuator/prometheus` (HTTP requests plus `shortlink_shortened_total`, `shortlink_redirects_total`, `shortlink_active`).
- **Logs**: structured JSON logs on the console, including one line per incoming request.
- **Tracing**: OpenTelemetry traces exported to Jaeger.

## CI/CD and security

| Workflow | What it does |
|---|---|
| `ci.yml` | Build and run the tests |
| `docker-publish.yml` | Build and push the image to Docker Hub |
| `security.yml` | SAST with CodeQL and secret scanning with Gitleaks |
| `dast.yml` | DAST with OWASP ZAP baseline scan against the running API |
| `deploy.yml` | Deploy to a temporary `kind` cluster and run a smoke test |

SonarQube Cloud also analyses every pull request.

## Project structure

```
src/                 application and tests
k8s/                 Kubernetes manifests
monitoring/          Prometheus configuration
.github/workflows/   CI/CD pipelines
Dockerfile           multi-stage image
docker-compose.yml   API + Prometheus + Grafana + Jaeger
```

## Limitations

Links are stored in memory, so the service runs as a single replica and data is lost on restart. A production version would use a shared database.