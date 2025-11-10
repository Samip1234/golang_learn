### Overview
Build a learning project that delivers a Go-based Todo REST API with authentication, SQL migrations, Docker/Kubernetes deployment, and Kafka integration. Follow the steps sequentially; each stage reinforces prior concepts.

### 1. Prerequisites & Environment Setup
- Install Go 1.23 (`go env` to verify PATH), Git, and a SQL client.
- Set up PostgreSQL locally; create a dedicated database and user for development/testing.
- Install Docker Desktop, Docker Compose, `kubectl`, and either `kind` or `minikube` for local Kubernetes.
- Install Kafka tooling: Docker images (e.g., Bitnami/Confluent), `kafka-topics`, `kafka-console-producer/consumer`.
- Configure environment variables via `.env` (app secrets, DB URL, Kafka broker).
- Initialize a Go module (`go mod init github.com/{user}/todo-api`) and enable modules.

### 2. Go Foundations
- Work through https://tour.golang.org focusing on types, structs, interfaces, methods, error handling, and concurrency.
- Practice with tooling: `go fmt`, `go vet`, `golangci-lint`, and `go test`.
- Build mini exercises:
  - CLI calculator (structuring packages, interfaces).
  - File-based Todo manager using interfaces for storage.
  - Worker pool that processes tasks concurrently.
- Adopt testing conventions:
  - Table-driven tests.
  - HTTP tests using `http.NewRequest`, query via `req.URL.Query`, `httptest.NewRecorder`, and context-based status assertions.
- Define domain-driven services returning DTOs; keep route handlers thin as adapters.

### 3. Project Structure
```
/cmd/api/main.go
/internal/config/
/internal/errorx/
/internal/http/handlers/
/internal/http/middleware/
/internal/service/{auth,todo}/
/internal/store/postgres/
/migrations/
/pkg/kafka/
/tests/
```
- `main.go`: wire configuration, DB, Kafka, services, router.
- `errorx`: central error definitions (no `fmt.Errorf`).
- `service`: business logic with interfaces (`AuthService`, `TodoService`).
- `handlers`: decode/encode JSON, call services, render DTOs.
- `store`: repository implementation using `database/sql` with context support.
- `pkg/kafka`: producer/consumer helpers with retries and context cancellation.

### 4. REST API Learning Path
1. **Domain Modeling**
   - DTOs: `UserDTO`, `TodoDTO`, `AuthResponseDTO`.
   - Entities: `User`, `Todo` (include ownership, timestamps, status).
2. **Authentication Flow**
   - Signup: hash passwords with `bcrypt`, validate inputs, persist users.
   - Login: check hash, issue JWT (`github.com/golang-jwt/jwt/v5`), return tokens via DTO.
   - Middleware: parse Authorization header, validate JWT, inject user ID into context.
3. **Todo Operations**
   - Routes: `/auth/signup`, `/auth/login`, `/todos`, `/todos/{id}`.
   - Handlers: parse JSON, call services, translate errors to HTTP responses.
   - Services: create/list/update/delete with ownership checks, returning DTOs.
   - Repositories: parameterized queries, prepared statements, transactions where required.
4. **Validation & Errors**
   - Input validation helpers.
   - Centralized error mapping in handlers (`errorx.ErrNotFound`, etc.).
5. **Testing**
   - Unit tests for services with mock repositories.
   - Handler tests per preferred pattern (request creation → recorder → context assertions).
   - Integration tests against a test database schema.

### 5. SQL Migrations
- Choose `golang-migrate`.
- Migration directory with files named `method_name_up.sql` / `method_name_down.sql` (e.g., `create_users_up.sql`).
- Define schema:
  - `users(id uuid pk, email unique, password_hash, created_at)`.
  - `todos(id uuid pk, user_id fk, title, description, completed bool, created_at, updated_at)`.
- Automate via Makefile targets:
  - `make migrate-up`, `make migrate-down`, `make migrate-create name=create_todos`.
- Run migrations in CI against a clean test database.

### 6. Docker & Compose
- Multi-stage Dockerfile:
  1. Build stage: `golang:1.23-alpine`, `go build` to produce static binary.
  2. Runtime stage: `distroless` or `alpine`, copy binary and `config`.
- Docker Compose services:
  - `app`: mounts env file, depends on `postgres`, `kafka`, `zookeeper`.
  - `postgres`: initialize with SQL scripts for local dev.
  - `kafka` + `zookeeper`: configure broker advertising, topic auto-creation for dev.
- Add targets: `make docker-build`, `make docker-up`, `make docker-down`.

### 7. Kafka Integration
- Use `segmentio/kafka-go` or `confluentinc/confluent-kafka-go`.
- Implement `TodoEventPublisher` in service layer:
  - On create/update/delete, publish event `{type, userId, todoId, payload}`.
- Add consumer (optional stretch) that logs or syncs events to an analytics store.
- Implement retry/backoff and DLQ pattern for failures.
- Test with integration suite using Docker Compose Kafka, verifying events via consumer group.

### 8. Kubernetes Deployment
- Create manifests under `deploy/k8s/`:
  - `deployment.yaml`: app container, liveness/readiness probes, env vars from ConfigMap/Secret, resource requests/limits.
  - `service.yaml`: ClusterIP exposing HTTP port.
  - `configmap.yaml`: non-secret config (API host, Kafka topic).
  - `secret.yaml`: DB URL, JWT secret.
  - Optional: `postgres.yaml`, `kafka.yaml` or use Helm charts/external services.
- Use `kustomize` overlays for `dev` vs `prod`.
- Workflow:
  1. Build & push image to local registry (`kind load docker-image`).
  2. Apply migrations via Job or external runner.
  3. Deploy app with `kubectl apply -k deploy/k8s/dev`.
  4. Verify readiness, port-forward for manual testing.
- Add `Makefile` targets: `make k8s-apply`, `make k8s-delete`.

### 9. End-to-End Practice Path
1. Implement core Go API without auth; ensure CRUD works.
2. Add authentication & JWT middleware; update tests.
3. Integrate PostgreSQL persistence via repositories and migrations.
4. Containerize with Docker; run end-to-end via Docker Compose.
5. Introduce Kafka publisher; verify events locally.
6. Deploy entire stack to local Kubernetes cluster.
7. Add CI pipeline (GitHub Actions) running lint, unit tests, integration tests, migrations.
8. Extend with observability (OpenTelemetry, Prometheus metrics), caching, or GraphQL gateway.

### 10. Suggested Extensions
- Refresh tokens & role-based access control.
- Pagination, filtering, and search for Todos.
- Rate limiting and circuit breaker middleware.
- Terraform or Pulumi for cloud infrastructure (optional).
- gRPC version of the API; gateway to HTTP/JSON.
- Event-driven features: consume Kafka to trigger reminders.

### 11. Learning Resources
- Go: https://golang.org/doc/effective_go, https://changelog.com/gotime.
- SQL migrations: https://github.com/golang-migrate/migrate/tree/master/cmd/migrate.
- Docker: https://docs.docker.com/language/golang/build-images/.
- Kubernetes: https://kubernetes.io/docs/home/, https://kubernetes.io/training/.
- Kafka: https://developer.confluent.io/, https://pkg.go.dev/github.com/segmentio/kafka-go@latest.
- Testing: https://go.dev/blog/subtests, https://pkg.go.dev/testing#hdr-Examples.

### 12. Milestone Checklist
- [ ] Complete Go language fundamentals and tooling exercises.
- [ ] Establish project structure with services, repositories, handlers.
- [ ] Implement REST endpoints with auth, tests, and error handling.
- [ ] Apply SQL migrations and integration tests.
- [ ] Containerize app and dependencies with Docker Compose.
- [ ] Produce Kafka events on Todo changes; validate with consumer.
- [ ] Deploy stack to local Kubernetes cluster.
- [ ] Document learnings and next steps in project wiki or journal.

