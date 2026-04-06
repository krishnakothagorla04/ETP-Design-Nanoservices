# Project Technology Document

## Nanoservices Checkout System on Kubernetes (K3s)

**Module:** Enterprise Architecture Design (ENTPH6001)  
**Architecture Label:** `nanoservices-k8s-keda`

---

## 1. Project Overview

This project implements a nanoservices-based e-commerce checkout workflow deployed on Kubernetes (K3s). The system consists of four microservices (gateway, checkout, pricing, inventory) plus a PostgreSQL database, all orchestrated with declarative YAML manifests and autoscaled using KEDA.

---

## 2. Technology Stack Summary

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Language | Python | 3.10 | All four microservices |
| Web Framework | FastAPI | ≥ 0.100.0 | REST API endpoints for all services |
| ASGI Server | Uvicorn | ≥ 0.20.0 | Production HTTP server for FastAPI |
| HTTP Client | HTTPX | ≥ 0.24.0 | Async inter-service communication (gateway → checkout, checkout → pricing/inventory) |
| Database Driver | psycopg2-binary | ≥ 2.9.0 | Checkout → PostgreSQL connection |
| Database | PostgreSQL | 15 (Alpine) | Order persistence |
| Containerisation | Docker | latest | Container image builds |
| Container Orchestration | Kubernetes (K3s) | latest | Production deployment target |
| Ingress Controller | Traefik | Built into K3s | HTTP routing from external traffic to gateway |
| Autoscaling | KEDA | 2.19.0 | Event-driven pod autoscaling |
| HTTP Autoscaling | KEDA HTTP Add-on | latest (Helm) | HTTP-aware scale-to-zero for gateway |
| Package Manager | Helm | 3.x | Used only to install KEDA HTTP Add-on |
| Local Dev | Docker Compose | v2 | Local multi-service development |
| Testing | pytest + FastAPI TestClient | latest | Unit tests for all four services |
| OS | Windows | 10/11 | Development machine |

---

## 3. Application Architecture

### 3.1 Services

| Service | Port | Role | Dependencies |
|---------|------|------|-------------|
| **Gateway** | 8000 | Public edge / UI. Routes `POST /api/checkout` to checkout service. Serves HTML UI at `/`, architecture label at `/api/arch`, health at `/api/ping` and `/health` | Checkout |
| **Checkout** | 8003 | Business logic. Composes pricing + inventory calls, validates stock, calculates totals, persists orders to Postgres | Pricing, Inventory, PostgreSQL |
| **Pricing** | 8001 | Returns price for a given item and quantity. Supports bulk discounts (10%+ for qty ≥ 10) | None |
| **Inventory** | 8002 | Returns stock availability for a given item. In-memory data store | None |
| **PostgreSQL** | 5432 | Relational database. Stores order records (id, request_id, total_cost, created_at) | PVC for persistence |

### 3.2 Request Flow

```
Browser/curl
    → Traefik Ingress (K3s built-in)
        → Gateway (:8000)
            → Checkout (:8003)
                → Pricing (:8001)   [GET /price]
                → Inventory (:8002) [GET /stock]
                → PostgreSQL (:5432) [INSERT orders]
            ← JSON response
        ← JSON response
    ← HTTP 200 + X-Request-Id header
```

### 3.3 Endpoints

| Method | Path | Service | Description |
|--------|------|---------|-------------|
| GET | `/` | Gateway | HTML UI with checkout form |
| GET | `/ui` | Gateway | Same HTML UI (explicit endpoint) |
| GET | `/api/arch` | Gateway | Returns architecture label as plain text |
| GET | `/api/ping` | Gateway | Health/timing check |
| GET | `/health` | All services | Health endpoint |
| POST | `/api/checkout` | Gateway → Checkout | Submit checkout order |
| GET | `/price` | Pricing | Get price for item_id + quantity |
| GET | `/stock` | Inventory | Get stock availability for item_id |

---

## 4. Python Dependencies (per service)

### Gateway
```
fastapi>=0.100.0
uvicorn[standard]>=0.20.0
httpx>=0.24.0
```

### Checkout
```
fastapi>=0.100.0
uvicorn[standard]>=0.20.0
httpx>=0.24.0
psycopg2-binary>=2.9.0
```

### Pricing & Inventory
```
fastapi>=0.100.0
uvicorn[standard]>=0.20.0
```

---

## 5. Containerisation

### Docker Images

All services use the same Dockerfile pattern:

| Setting | Value |
|---------|-------|
| Base Image | `python:3.10-slim` |
| Working Directory | `/app` |
| Environment | `PYTHONDONTWRITEBYTECODE=1`, `PYTHONUNBUFFERED=1` |
| Install | `pip install --no-cache-dir -r requirements.txt` |
| Server | `uvicorn main:app --host 0.0.0.0 --port <PORT>` |

| Image | Exposed Port |
|-------|-------------|
| `chinni-gateway:latest` | 8000 |
| `chinni-checkout:latest` | 8003 |
| `chinni-pricing:latest` | 8001 |
| `chinni-inventory:latest` | 8002 |

### PostgreSQL
- Image: `postgres:15-alpine` (official, pulled from Docker Hub)
- No custom Dockerfile required

---

## 6. Kubernetes Deployment

### 6.1 Cluster

| Component | Detail |
|-----------|--------|
| Distribution | K3s (lightweight Kubernetes) |
| Runtime | Rancher Desktop |
| Ingress | Traefik (bundled with K3s) |
| Namespace | `checkout-demo` |

### 6.2 Manifests Structure

```
k8s/
├── base/
│   ├── namespace.yaml              # checkout-demo namespace
│   ├── gateway-deployment.yaml     # Deployment + Service
│   ├── checkout-deployment.yaml    # Deployment + Service
│   ├── pricing-deployment.yaml     # Deployment + Service
│   ├── inventory-deployment.yaml   # Deployment + Service
│   └── ingress.yaml                # Traefik Ingress (path: /)
├── db/
│   ├── secret.yaml                 # postgres-credentials (Opaque Secret)
│   ├── pvc.yaml                    # 1Gi PersistentVolumeClaim
│   └── postgres-deployment.yaml    # Deployment + Service
└── keda/
    ├── httpscaledobject-gateway-scale-to-zero.yaml  # KEDA HTTP scaler
    └── scaledobject-checkout.yaml                    # KEDA CPU scaler
```

### 6.3 Deployment Features

| Feature | Implementation |
|---------|---------------|
| **Probes** | All services have `readinessProbe` and `livenessProbe` (HTTP GET on health endpoints; pg_isready for Postgres) |
| **Resource Limits** | CPU: 100m request / 500m limit; Memory: 128Mi request / 256Mi limit |
| **Security** | `runAsNonRoot: true`, `runAsUser: 1000` on all application containers |
| **Secrets** | PostgreSQL credentials via Kubernetes `Secret` (not hardcoded in manifests) |
| **PVC** | 1Gi `ReadWriteOnce` claim for Postgres data persistence |
| **Labels** | Consistent `app: <name>` labels on all resources |

### 6.4 Ingress Configuration

| Field | Value |
|-------|-------|
| Class | `traefik` |
| Host | `""` (any host) |
| Path | `/` (Prefix) |
| Backend | `gateway:80` → container port `8000` |

---

## 7. KEDA Autoscaling

### 7.1 KEDA Core

| Detail | Value |
|--------|-------|
| Version | 2.19.0 |
| Install Method | `kubectl apply -f` (official YAML release) |
| Namespace | `keda` |

### 7.2 KEDA HTTP Add-on

| Detail | Value |
|--------|-------|
| Install Method | Helm chart (`kedacore/keda-add-ons-http`) |
| Namespace | `keda` |
| Components | Operator, Interceptor Proxy, Scaler |

### 7.3 Scaling Configuration

**Gateway — HTTPScaledObject (scale-to-zero)**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Kind | `HTTPScaledObject` | HTTP-aware scaling |
| Min Replicas | **0** | Scale to zero when idle |
| Max Replicas | 5 | Cap under heavy load |
| Scale-down Period | 60 seconds | Time idle before scaling to zero |
| Scaling Metric | Concurrency (target: 10) | Scale up when >10 concurrent requests |
| Host | `gateway.checkout-demo.svc.cluster.local` | Traffic matching |

**Checkout — ScaledObject (CPU-based)**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Kind | `ScaledObject` | Standard KEDA scaler |
| Min Replicas | 1 | Always keep 1 pod running |
| Max Replicas | 5 | Cap under heavy load |
| Cooldown Period | 120 seconds | Wait before scaling down |
| Trigger | CPU Utilization > 50% | Scale up under CPU pressure |

---

## 8. Reliability & Fault Tolerance

| Mechanism | Implementation | Detail |
|-----------|---------------|--------|
| **HTTP Timeouts** | `HTTP_TIMEOUT_SECONDS=2.0` | Checkout service timeout for pricing/inventory calls |
| **Fail-Fast** | httpx `Timeout(2.0)` | No indefinite hangs; returns 503 immediately |
| **Partial Failure Isolation** | Gateway independent of checkout dependencies | Gateway stays healthy when pricing/inventory are down |
| **Error Handling** | HTTPException with clear status codes | 400 (bad input), 404 (not found), 409 (out of stock), 503 (dependency down) |
| **Readiness Probes** | HTTP GET on `/health` or `/api/ping` | Kubernetes routes traffic only to healthy pods |
| **Liveness Probes** | HTTP GET on `/health` or `/api/ping` | Kubernetes restarts unhealthy containers |

---

## 9. Request Correlation (Tracing-Lite)

| Component | Behaviour |
|-----------|-----------|
| **Gateway Middleware** | If `X-Request-Id` header is missing, auto-generates one (`req-<timestamp>`) |
| **Gateway → Checkout** | Forwards `X-Request-Id` in the proxied POST request |
| **Checkout → Pricing** | Sends `X-Request-Id` header with every GET /price call |
| **Checkout → Inventory** | Sends `X-Request-Id` header with every GET /stock call |
| **All Services** | Log `request_id=<value>` with every request for cross-service tracing |
| **Response** | Gateway sets `X-Request-Id` in the HTTP response header |

---

## 10. Persistence

| Component | Detail |
|-----------|--------|
| Database | PostgreSQL 15 (Alpine image) |
| Storage | 1Gi PVC (`ReadWriteOnce`) backed by K3s default StorageClass |
| Credentials | Kubernetes Secret `postgres-credentials` |
| Table | `orders` (id SERIAL, request_id TEXT, total_cost NUMERIC, created_at TIMESTAMPTZ) |
| Auto-creation | Checkout service creates table on first use (`CREATE TABLE IF NOT EXISTS`) |
| Persistence Proof | Data survives pod deletion and restart |

---

## 11. Testing

| Category | Tool | Scope |
|----------|------|-------|
| Unit Tests | pytest + FastAPI TestClient | All 4 services (gateway, checkout, pricing, inventory) |
| Functional Tests | PowerShell `Invoke-RestMethod` | Happy path, edge cases (out-of-stock, invalid input, empty cart) |
| Reliability Tests | `kubectl scale` + `Measure-Command` | Dependency down, fast failure timing, recovery |
| Scaling Tests | KEDA + `scaling-demo.ps1` | Scale-from-zero, scale-to-zero, cold vs warm latency |
| Troubleshooting | kubectl (describe, logs, events, endpoints) | Bad image rollout, inside-cluster connectivity |

---

## 12. Local Development

Docker Compose is available for local development only (not the final deployment target):

```yaml
# docker-compose.yml
services:
  gateway:     (build: ./services/gateway,  port: 8000)
  checkout:    (build: ./services/checkout, port: 8003)
  pricing:     (build: ./services/pricing,  port: 8001)
  inventory:   (build: ./services/inventory, port: 8002)
  postgres:    (image: postgres:15-alpine,  port: 5432, volume: pgdata)
```

---

## 13. Project File Structure

```
├── ASSIGNMENT-STEPS.md                  # Step-by-step demonstration guide
├── PROJECT-TECHNOLOGY-DOCUMENT.md       # This document
├── docker-compose.yml                   # Local dev environment
├── ETP Design Assignment.pdf            # Assignment brief
│
├── k8s/
│   ├── base/                            # Core Kubernetes manifests
│   │   ├── namespace.yaml
│   │   ├── gateway-deployment.yaml
│   │   ├── checkout-deployment.yaml
│   │   ├── pricing-deployment.yaml
│   │   ├── inventory-deployment.yaml
│   │   └── ingress.yaml
│   ├── db/                              # Database manifests
│   │   ├── secret.yaml
│   │   ├── pvc.yaml
│   │   └── postgres-deployment.yaml
│   └── keda/                            # Autoscaling manifests
│       ├── httpscaledobject-gateway-scale-to-zero.yaml
│       └── scaledobject-checkout.yaml
│
├── scripts/
│   └── scaling-demo.ps1                 # Live scaling demonstration
│
├── services/
│   ├── gateway/                         # Edge service (UI + API proxy)
│   │   ├── Dockerfile
│   │   ├── main.py
│   │   └── requirements.txt
│   ├── checkout/                        # Business logic (composes pricing + inventory)
│   │   ├── Dockerfile
│   │   ├── main.py
│   │   └── requirements.txt
│   ├── pricing/                         # Price calculation
│   │   ├── Dockerfile
│   │   ├── main.py
│   │   └── requirements.txt
│   └── inventory/                       # Stock availability
│       ├── Dockerfile
│       ├── main.py
│       └── requirements.txt
│
└── tests/
    ├── conftest.py
    ├── test_gateway.py
    ├── test_checkout.py
    ├── test_pricing.py
    └── test_inventory.py
```

---

## 14. Build & Deploy Commands

### Build Docker Images
```powershell
docker build -t chinni-gateway:latest  ./services/gateway
docker build -t chinni-checkout:latest ./services/checkout
docker build -t chinni-pricing:latest  ./services/pricing
docker build -t chinni-inventory:latest ./services/inventory
```

### Deploy to K3s
```powershell
kubectl apply -f k8s/base/namespace.yaml
kubectl apply -f k8s/db/secret.yaml
kubectl apply -f k8s/db/pvc.yaml
kubectl apply -f k8s/db/postgres-deployment.yaml
kubectl apply -f k8s/base/
```

### Install KEDA
```powershell
kubectl apply --server-side --force-conflicts -f https://github.com/kedacore/keda/releases/download/v2.19.0/keda-2.19.0.yaml
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install http-add-on kedacore/keda-add-ons-http -n keda
```

### Apply KEDA Scalers
```powershell
kubectl apply -f k8s/keda/httpscaledobject-gateway-scale-to-zero.yaml
kubectl apply -f k8s/keda/scaledobject-checkout.yaml
```

---

## 15. Security Measures

| Measure | Implementation |
|---------|---------------|
| No hardcoded passwords | Kubernetes Secret `postgres-credentials` |
| Non-root containers | `runAsNonRoot: true`, `runAsUser: 1000` on all app containers |
| Minimal base image | `python:3.10-slim` (reduced attack surface) |
| No cache in builds | `pip install --no-cache-dir` (smaller image, no cached packages) |
| Resource limits | CPU and memory limits on all deployments |
| Exception | Postgres container runs as `postgres` user (required by the official image) |

---

## 16. References

| Technology | Documentation |
|-----------|---------------|
| FastAPI | https://fastapi.tiangolo.com/ |
| Uvicorn | https://www.uvicorn.org/ |
| HTTPX | https://www.python-httpx.org/ |
| psycopg2 | https://www.psycopg.org/docs/ |
| PostgreSQL | https://www.postgresql.org/docs/15/ |
| Docker | https://docs.docker.com/ |
| Kubernetes | https://kubernetes.io/docs/ |
| K3s | https://docs.k3s.io/ |
| Traefik | https://doc.traefik.io/traefik/ |
| KEDA | https://keda.sh/docs/2.19/ |
| KEDA HTTP Add-on | https://github.com/kedacore/http-add-on |
| Helm | https://helm.sh/docs/ |
| pytest | https://docs.pytest.org/ |
