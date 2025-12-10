# FlowMag Demo Commerce Platform

FlowMag demonstrates a small-scale commerce platform composed of:

- **Spring Cloud Gateway** fronting all APIs, validating JWTs, forwarding bearer tokens to downstream services, and exposing Prometheus metrics.
- **Product Service** (Spring Boot, Postgres, Flyway) for catalog CRUD with MinIO-backed image URLs.
- **Cart Service** (Spring Boot, Postgres, Flyway) for persistent carts keyed by the JWT subject claim.
- **React SPA** (Vite + Axios) that fetches products anonymously and performs cart operations with an `Authorization: Bearer <jwt>` header.
- **MinIO** simulating a CDN, **Prometheus + Grafana** for monitoring, and optional **Keycloak** for local identity.

[Architecture notes](docs/ARCHITECTURE.md) cover component boundaries and future enhancements.

## Repository structure

- `gateway/` – Spring Cloud Gateway + Spring Security + Token Relay + Dockerfile.
- `product-service/` – Catalog service (JPA entities, Flyway migrations, OpenAPI, actuator/Prometheus, Dockerfile).
- `cart-service/` – Cart service (JWT-derived users, Flyway, OpenAPI, tests, Dockerfile).
- `auth-service/` - Spring Boot facade that handles Keycloak login/registration for the SPA.
- `frontend/` – React SPA using `VITE_API_BASE` (`http://localhost:8080` by default) and optional `VITE_DEMO_JWT`.
- `infra/` – Docker Compose, Prometheus config, Grafana provisioning, MinIO assets, Keycloak realm, smoke test script.
- `docs/` – Architecture notes.

## Authentication & authorization flow

1. A shopper registers or signs in via the SPA (`/register` or `/login`). Those screens call `auth-service`, which exchanges the credentials with Keycloak and stores the resulting JWT in `localStorage` (`flowmag_jwt`). When the shopper stays anonymous, the SPA generates a stable `flowmag_guest_id` and sends it on every cart call as `X-Anonymous-Id`, so carts persist per browser even without an account.
2. Requests to the gateway include `Authorization: Bearer <token>` when available plus the `X-Anonymous-Id` header emitted by the SPA.
3. Gateway validates the JWT signature + issuer using `spring.security.oauth2.resourceserver.jwt.*` and enforces authorization rules:
   - `GET /api/products/**` – public
   - Mutating `/api/products/**` – requires a valid JWT
   - `/api/carts/**` – always requires a valid JWT
4. Gateway’s TokenRelay filter forwards the same bearer token to product-service and cart-service.
5. Downstream services run as OAuth2 resource servers. Cart-service extracts the user ID from the JWT (prefers `sub`, falls back to the configurable `app.security.preferred-user-claim`, default `preferred_username`) via `CurrentUserProvider` and uses it as the cart owner key. When no JWT is present, it falls back to the `X-Anonymous-Id` header, so anonymous carts remain isolated per browser and survive reloads.

`auth-service` proxies two endpoints through the gateway:

- `POST /api/auth/login` – wraps Keycloak’s password grant, returning `access_token`, `refresh_token`, etc.
- `POST /api/auth/register` – uses the Keycloak Admin REST API to create a new user and set the permanent password.

Example IdP snippets:

- **Keycloak**: issuer `http://localhost:8180/realms/flowmag`, JWKS `http://localhost:8180/realms/flowmag/protocol/openid-connect/certs`.
- **Auth0**: issuer `https://<tenant>.us.auth0.com/`, JWKS `https://<tenant>.us.auth0.com/.well-known/jwks.json`.

## Observability stack

- All Spring Boot services expose `/actuator/prometheus` with `micrometer-registry-prometheus`.
- `infra/prometheus/prometheus.yml` scrapes gateway, product-service, and cart-service every 15s.
- Grafana runs on port 3000 with admin/admin and auto-provisions the Prometheus datasource and two dashboards (`JVM Overview`, `Spring Service Health`).

## Running locally

### Prerequisites

- Docker + Docker Compose
- JDK 17+ / Maven 3.9+ (if you plan to build outside Docker)
- Node.js 18+ / npm (for local SPA dev)
- A JWT issuer (the repo ships with a Keycloak realm; bring your own if desired)

### 1. Start the stack

```bash
# Start Prometheus, Grafana, services, Keycloak, frontend, MinIO, Postgres
docker compose up --build
```

| Component        | URL                                | Notes                                            |
| ---------------- | ---------------------------------- | ------------------------------------------------ |
| Gateway          | http://localhost:8080              | Public `/api/products`, protected `/api/carts`   |
| Product Swagger  | http://localhost:8081/swagger-ui.html | Catalog API docs                              |
| Cart Swagger     | http://localhost:8082/swagger-ui.html | Cart API docs                                 |
| Auth Service     | http://localhost:8083              | `/api/auth/login` + `/api/auth/register` proxy   |
| Frontend (nginx) | http://localhost:3100              | SPA (can also run `npm run dev`)                |
| MinIO console    | http://localhost:9001              | login `minio` / `minio123`                      |
| Prometheus       | http://localhost:9090              | Read-only                                        |
| Grafana          | http://localhost:3000              | login `admin` / `admin`, dashboards auto-loaded |
| Keycloak         | http://localhost:8180              | login `admin` / `admin`, realm `flowmag`        |

MinIO assets (`infra/minio/assets`) are copied into the `products` bucket automatically. Re-run the seeding job with `docker compose run --rm minio-init` if you add/replace images.

### 2. Sign in with Keycloak (SPA or stay anonymous)

- **SPA flow (recommended)** – Visit `http://localhost:3100/register` to create a user or `http://localhost:3100/login` to authenticate. The frontend talks to `auth-service`, which calls the Keycloak realm (`infra/keycloak/flowmag-realm-export.json`) on your behalf and stores the resulting `access_token` in `localStorage` (`flowmag_jwt`). Once signed in, cart mutations sync across devices and checkout is enabled.
- **CLI flow** – Call Keycloak directly when you need a token outside the UI:

  ```bash
  curl --location --request POST 'http://localhost:8180/realms/flowmag/protocol/openid-connect/token' \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode 'client_id=flowmag-frontend' \
    --data-urlencode 'username=demo-user' \
    --data-urlencode 'password=demo-pass' \
    --data-urlencode 'grant_type=password'
  ```

  Copy `access_token` into `localStorage` or `VITE_DEMO_JWT` if you prefer to seed the SPA without using the login page.

Gateway demo tokens are disabled by default now that Keycloak runs alongside the stack. You can re-enable them by setting `GATEWAY_DEMO_AUTH_ENABLED=true` (gateway + services must share the same `JWT_SHARED_SECRET`). Anonymous carts still work either way because the SPA always emits `X-Anonymous-Id`.

### 3. Anonymous carts

- Every browser session gets a generated `flowmag_guest_id` stored in `localStorage`. The SPA attaches it as `X-Anonymous-Id` for all cart requests.
- Incognito windows/tabs now each get their own guest ID because it is persisted in `sessionStorage` (falls back to `localStorage` when sessions aren’t available). That prevents two anonymous visitors from sharing a cart accidentally.
- Gateway forwards that header downstream. Cart-service trusts it only when no JWT is present and prefixes it with `anon:` internally, so carts stay unique per visitor.
- When a guest authenticates, the frontend calls `POST /api/carts/merge` (gateway proxies to the cart-service), which migrates all items from the anonymous cart into the user’s open cart before the SPA fetches it.
- The header name is configurable via `app.security.anonymous-header` (`X-Anonymous-Id` by default) if you need to align with an edge proxy or cookie.
- Checkout remains gated behind a real login, but browsing products and adding/removing items works for anonymous guests.
-
- **Analytics note** – Every cart row still lives in Postgres (user IDs stored as `anon:<id>` for guests), so you can join `cart` + `cart_item` to analyze abandoned carts. Logged-in users reuse their existing cart IDs, and merged carts keep their analytics trail because we transfer guest items into the user’s `cart` record rather than deleting them.
### 4. Frontend dev server (optional)

```bash
cd frontend
npm install
VITE_API_BASE=http://localhost:8080 VITE_DEMO_JWT=<token> npm run dev
```

The SPA automatically includes `Authorization` headers when `flowmag_jwt` (or `VITE_DEMO_JWT`) is present. Anonymous browsing still works for `GET /api/products`.

> **CORS tip:** Gateway defaults to allowing `http://localhost:3100`. When running `npm run dev` (Vite’s default 3000), export `CORS_ALLOWED_ORIGINS=http://localhost:3000` before starting the gateway (or add it to `.env`).

## Monitoring & dashboards

- Prometheus automatically scrapes gateway/product/cart metrics.
- Grafana provisioning (`infra/grafana/provisioning`) points to `/var/lib/grafana/dashboards`, where the project ships with JVM and Spring service dashboards.
- Modify or add dashboards in `infra/grafana/dashboards` and restart Grafana to reload them.

## Authentication behavior tests

1. **Public catalog** – `curl http://localhost:8080/api/products` succeeds without credentials.
2. **Protected cart** – `curl http://localhost:8080/api/carts` returns `401` without `Authorization`.
3. **Authorized cart** – `curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/carts` creates/returns the user’s cart.
4. **Product mutation** – `curl -X POST http://localhost:8080/api/products` requires a token (401 otherwise).
5. **Observability** – Visit Grafana → FlowMag dashboards to see JVM heap, GC, HTTP request rates, and latency curves populated shortly after traffic begins.

## Keycloak realm details

Keycloak starts automatically with the `flowmag` realm import mounted at `/opt/keycloak/data/import/flowmag-realm.json`. The realm contains:

- Public client `flowmag-frontend`
- User `demo-user` / `demo-pass`
- Default redirect URI `http://localhost:3100/*`

Use the OpenID token endpoint:

```bash
curl --location --request POST 'http://localhost:8180/realms/flowmag/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'client_id=flowmag-frontend' \
  --data-urlencode 'username=demo-user' \
  --data-urlencode 'password=demo-pass' \
  --data-urlencode 'grant_type=password'
```

You can paste `access_token` values into `localStorage` (`flowmag_jwt`) for the SPA or export them as `SMOKE_JWT` when running automated checks.

## Testing & smoke checks

- **Unit/Integration** – `mvn test` inside each Spring service uses Testcontainers (requires Docker) and a fake `JwtDecoder` for security contexts.
- **End-to-end** – `SMOKE_JWT=<token> bash infra/smoke-test.sh` starts the compose stack (including Prometheus/Grafana) and verifies:
  - `/api/products` returns data via the gateway
  - Authenticated cart creation succeeds
  - Cart data persists & can be fetched again
- **Manual checks** – After `docker compose up`, exercise Swagger UIs or the SPA with valid JWTs. Grafana should show metrics shortly after requests flow through the system.

## Environment variables overview

| Component         | Key(s)                                         | Default                                                                 |
| ----------------- | ---------------------------------------------- | ----------------------------------------------------------------------- |
| Gateway           | `PRODUCT_SERVICE_URL`, `CART_SERVICE_URL`, `AUTH_SERVICE_URL` | `http://product-service:8081`, `http://cart-service:8082`, `http://auth-service:8083` |
| Gateway           | `GATEWAY_DEMO_AUTH_*`                          | `enabled=false`, `shared-secret=demo-signing-key`, `subject=demo-user`  |
| Gateway & services| `OAUTH_ISSUER_URI`, `OAUTH_JWKS_URI`           | `http://keycloak:8080/realms/flowmag`, `.../protocol/openid-connect/certs` |
| Product Service   | `SPRING_DATASOURCE_URL/USERNAME/PASSWORD`      | `jdbc:postgresql://postgres-products:5432/productsdb`, `demo`, `demo`   |
| Cart Service      | `SPRING_DATASOURCE_URL/USERNAME/PASSWORD`      | `jdbc:postgresql://postgres-carts:5432/cartsdb`, `demo`, `demo`         |
| Auth Service      | `KEYCLOAK_BASE_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_ADMIN_*` | `http://keycloak:8080`, `flowmag`, `flowmag-frontend`, `admin-cli` / `admin` |
| Frontend build    | `VITE_API_BASE`, `VITE_AUTH_BASE`, `VITE_DEMO_JWT` | `http://localhost:8080`, `http://localhost:8080`, empty                |
| MinIO             | `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`       | `minio`, `minio123`                                                     |
| Grafana           | `GF_SECURITY_ADMIN_USER`, `GF_SECURITY_ADMIN_PASSWORD` | `admin`, `admin`                                                |

Override any of these with a `.env` file (Docker Compose automatically reads it).

## Production hardening reminders

- Replace the demo Keycloak realm with your corporate IdP or a managed service (Auth0, Azure AD, etc.).
- Enforce TLS for gateway, MinIO, Prometheus, and Grafana in production.
- Lock down Grafana/Prometheus with proper authentication and RBAC.
- Externalize secrets (Vault/KMS/Kubernetes secrets).
- Harden JWT claim validation (audiences/scopes) and add role-based authorization rules where appropriate.
- Extend dashboards/alerts for thresholds relevant to your SLOs.
