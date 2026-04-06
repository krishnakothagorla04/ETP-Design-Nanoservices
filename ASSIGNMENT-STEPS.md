

```powershell
# Verify K3s is running
kubectl get nodes

# Verify Docker is available
docker version
```

---

## STEP 0: Build Docker Images & Deploy Everything

### 0a. Build all service images

```powershell

docker build -t chinni-gateway:latest  ./services/gateway
docker build -t chinni-checkout:latest ./services/checkout
docker build -t chinni-pricing:latest  ./services/pricing
docker build -t chinni-inventory:latest ./services/inventory
```

### 0b. Deploy to K3s

```powershell
# Create namespace
kubectl apply -f k8s/base/namespace.yaml

# Deploy Postgres (secrets + PVC + deployment)
kubectl apply -f k8s/db/secret.yaml
kubectl apply -f k8s/db/pvc.yaml
kubectl apply -f k8s/db/postgres-deployment.yaml

# Deploy all services + ingress
kubectl apply -f k8s/base/

# Wait for all pods to be ready
kubectl get pods -n checkout-demo -w
```

### 0c. Get the ingress address

```powershell
kubectl get ingress -n checkout-demo

```

---

## REQUIREMENT 1: Microservices Composition

> **What to show:** 4 services running, gateway routing to checkout, checkout composing pricing + inventory.

http://localhost/



### 1a. Show all running components

```powershell
kubectl get deploy,pods,svc,ingress -n checkout-demo
```

📸 **Screenshot this** — shows all 4 deployments + postgres + services + ingress.



### 1e. Test /health endpoints on dependencies

```powershell
# From inside the cluster using a temporary pod:
kubectl run toolbox --image=curlimages/curl -n checkout-demo --rm -it --restart=Never -- sh

# Inside the toolbox pod, run:
curl http://gateway:80/health
curl http://checkout:8003/health
curl http://pricing:8001/health
curl http://inventory:8002/health
# All should return: {"status":"ok"}
exit
```

### 1f. Test POST /api/checkout (happy path)

```powershell
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Headers @{"X-Request-Id"="test-req-001"} `
  -Body '{"items":[{"item_id":"item-1","quantity":2}]}'

# Expected: request_id=test-req-001, total_cost=20, order_id=<number>
```

### 1g. Test edge cases

```powershell
# Out of stock (item-2 has 0 stock)
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"item_id":"item-2","quantity":1}]}'
# Expected: 409 "Not enough stock for item-2"

# Item not found
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"item_id":"item-999","quantity":1}]}'
# Expected: 404 error from inventory

# No items
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[]}'
# Expected: 400 "No items provided"
```

---

## REQUIREMENT 2: Reliability & Partial Failures

> **What to show:** Gateway stays up when checkout's dependency (pricing) is down. Timeouts work. No indefinite hangs.

### Step 2.1: Verify timeouts are configured

The checkout service uses `HTTP_TIMEOUT_SECONDS=2.0` (set in K8s deployment env). This means if pricing or inventory don't respond within 2 seconds, checkout fails fast.

```powershell
kubectl describe deploy checkout -n checkout-demo | Select-String -Pattern "HTTP_TIMEOUT"
# Expected output: HTTP_TIMEOUT_SECONDS:  2.0
```

📸 **Screenshot this** — proves timeouts are configured.

### Step 2.2: First, confirm checkout works BEFORE we break it

```powershell
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"item_id":"item-1","quantity":2}]}' `
  -Headers @{"X-Request-Id"="before-failure-test"}

# Expected: request_id=before-failure-test, total_cost=20, order_id=<number>
```

📸 **Screenshot this** — proves system works before we simulate failure.

### Step 2.3: BREAK pricing — scale it to 0 (simulates pricing service crash)

```powershell
kubectl scale deploy pricing -n checkout-demo --replicas=0
```

Wait 5 seconds, then verify pricing is gone:

```powershell
kubectl get pods -n checkout-demo -l app=pricing
# Expected: No resources found — pricing is DOWN
```

📸 **Screenshot this** — shows pricing has 0 pods.

### Step 2.4: Prove gateway is STILL UP (partial failure — gateway survives)

```powershell
Invoke-RestMethod -Uri http://localhost/api/ping
# Expected: status = ok — gateway is STILL HEALTHY even though pricing is down!
```

📸 **Screenshot this** — gateway returns OK while pricing is down.

### Step 2.5: Show checkout FAILS FAST (no hang — returns error quickly)

```powershell
$time = Measure-Command {
    try {
        Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
          -ContentType "application/json" `
          -Body '{"items":[{"item_id":"item-1","quantity":1}]}'
    } catch {
        Write-Host "ERROR: $_"
    }
}
Write-Host "Failed in $($time.TotalSeconds) seconds"

# Expected output:
#   ERROR: ...503... "Pricing service unavailable"
#   Failed in 0.09 seconds  (fast failure, no indefinite hang!)
```

📸 **Screenshot this** — shows the fast failure with clear error message and timing.

### Step 2.6: Show the failure in checkout logs ( Not required)

```powershell
kubectl logs -l app=checkout -n checkout-demo --tail=5

# Expected: you'll see the 503 Service Unavailable log entry
# Example: "POST /api/checkout HTTP/1.1" 503 Service Unavailable
```

📸 **Screenshot this** — shows the failure logged in checkout service.

### Step 2.7: Restore pricing (fix the system)

```powershell
kubectl scale deploy pricing -n checkout-demo --replicas=1
```

Wait 10 seconds for the pod to start:

```powershell
kubectl get pods -n checkout-demo -l app=pricing
# Wait until it shows: 1/1  Running
```

Then verify checkout works again:

```powershell
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"item_id":"item-1","quantity":1}]}'

# Expected: 200 success — system recovered!
```

📸 **Screenshot this** — proves the system recovers after dependency is restored.

### Why This Happens (explanation for your report)

> When pricing has 0 replicas, the Kubernetes service `pricing:8001` has **no backing pods**. The checkout service's HTTP request to `http://pricing:8001/price` gets no response. The **2-second timeout** (`HTTP_TIMEOUT_SECONDS=2.0`) kicks in, and checkout returns a **503 error** immediately — no indefinite hang. The **gateway remains healthy** because the failure is isolated in the checkout→pricing dependency path. The gateway only forwards requests to checkout; it doesn't crash when a downstream dependency fails. This demonstrates **partial failure isolation** — a key benefit of microservices architecture.

---

## REQUIREMENT 3: Scaling with KEDA

## REQUIREMENT 3: Scaling with KEDA

> **What to show:** Scale-to-zero, scale-from-zero, live scaling demo, cold vs warm latency.

### Step 3.1: Install KEDA (one-time)

```powershell
kubectl apply --server-side --force-conflicts -f https://github.com/kedacore/keda/releases/download/v2.19.0/keda-2.19.0.yaml

# Wait for KEDA operator to be ready (1/1 Running)
kubectl get pods -n keda -w
```

### Step 3.2: Install KEDA HTTP Add-on (one-time)

```powershell
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm install http-add-on kedacore/keda-add-ons-http -n keda
# If already installed, skip this step
```

### Step 3.3: Apply KEDA HTTPScaledObject for gateway

```powershell
kubectl apply -f k8s/keda/httpscaledobject-gateway-scale-to-zero.yaml
kubectl apply -f k8s/keda/scaledobject-checkout.yaml
```

### Step 3.4: Show the KEDA config

```powershell
cat k8s/keda/httpscaledobject-gateway-scale-to-zero.yaml
# Shows: min: 0, max: 5 — proves KEDA is configured for scale-to-zero
```

📸 **Screenshot this** — shows KEDA configuration with min=0.

### Step 3.5: Show gateway at zero replicas (scale-to-zero proof)

```powershell
kubectl get deploy gateway -n checkout-demo
# Expected: READY 0/0 — KEDA scaled it to zero automatically
```

📸 **Screenshot this** — proves scale-to-zero works.

### Step 3.6: Run live scaling demo (0 → 1 → 3 → 5 → 0)

Open **2 terminals side by side:**

**Terminal 1 — Watch scaling live:**

```powershell
kubectl get deploy gateway -n checkout-demo -w
```

**Terminal 2 — Run load generator:**

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\scaling-demo.ps1

```

**What Terminal 1 will show:**

```
NAME      READY
gateway   0/0     ← zero pods (no traffic)
gateway   1/1     ← 1 pod (light load)
gateway   3/3     ← 3 pods (medium load)
gateway   5/5     ← 5 pods (heavy load)
gateway   3/3     ← cooling down
gateway   0/0     ← back to zero (no traffic)
```

📸 **Screenshot both terminals** — proves scaling up under load and back to zero.

### Step 3.7: Measure cold vs warm latency

First, make sure gateway is at 0 replicas:

```powershell
kubectl get deploy gateway -n checkout-demo
# Should show 0/0. If not, wait or apply the HTTPScaledObject again
```

Delete HTTPScaledObject temporarily so KEDA doesn't override:

```powershell
kubectl delete httpscaledobject gateway-http-scaler -n checkout-demo
```

**Measure COLD start (pod creation + first request):**

```powershell
$cold = Measure-Command {
    kubectl scale deploy gateway -n checkout-demo --replicas=1
    kubectl rollout status deploy/gateway -n checkout-demo --timeout=60s
}
Write-Host "COLD start (pod creation): $($cold.TotalSeconds) seconds"
```

**Send first request to the fresh pod:**

```powershell
$coldReq = Measure-Command {
    Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
      -ContentType "application/json" `
      -Headers @{"X-Request-Id"="cold-001"} `
      -Body '{"items":[{"item_id":"item-1","quantity":1}]}'
}
Write-Host "COLD request latency: $($coldReq.TotalMilliseconds) ms"
```

**Send 5 WARM requests (pod already running):**

```powershell
1..5 | ForEach-Object {
    $n = $_
    $w = Measure-Command {
        Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
          -ContentType "application/json" `
          -Body '{"items":[{"item_id":"item-1","quantity":1}]}'
    }
    Write-Host "WARM request ${n}: $($w.TotalMilliseconds) ms"
}
```

📸 **Screenshot the cold and warm results.**

**Re-apply KEDA (scales back to zero):**

```powershell
kubectl apply -f k8s/keda/httpscaledobject-gateway-scale-to-zero.yaml
```

### Step 3.8: Fill in this table for your report

| Scenario | Latency |
|----------|---------|
| Cold start (pod creation to ready) | ~6-13 seconds |
| COLD request (first request to new pod) | ~200-500 ms |
| WARM requests (average) | ~50-150 ms |

### Why cold start is slower (explanation for report)

> Cold start is significantly slower because Kubernetes must schedule the pod, load the container image, start the Python/uvicorn process, and initialize the FastAPI application. Warm requests skip all of this and go directly to an already-running process, resulting in much lower latency. KEDA's HTTPScaledObject with `min: 0` enables scale-to-zero, saving resources when no traffic is present. When traffic arrives, pods scale up automatically. When traffic stops, KEDA scales back to zero.

---

## REQUIREMENT 4: Request Correlation / Tracing-Lite (go to end page and run the 4 commands)

> **What to show:** X-Request-Id propagated across gateway → checkout → pricing → inventory, visible in logs.

### 4a. Send a request with a known X-Request-Id

Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Headers @{"X-Request-Id"="TRACE-ABC-122"} `
  -Body '{"items":[{"item_id":"item-1","quantity":2}]}'


Note: You may also need to scale the gateway back up first since KEDA scaled it to 0:

powershell
kubectl delete httpscaledobject gateway-http-scaler -n checkout-demo
kubectl scale deploy gateway -n checkout-demo --replicas=1
kubectl rollout status deploy/gateway -n checkout-demo --timeout=60s
### 4b. Check logs across ALL services for the same request ID

```powershell
# Gateway logs
kubectl logs -l app=gateway -n checkout-demo --tail=10 | Select-String "TRACE-ABC-123"

# Checkout logs
kubectl logs -l app=checkout -n checkout-demo --tail=10 | Select-String "TRACE-ABC-123"

# Pricing logs
kubectl logs -l app=pricing -n checkout-demo --tail=10 | Select-String "TRACE-ABC-123"

# Inventory logs
kubectl logs -l app=inventory -n checkout-demo --tail=10 | Select-String "TRACE-ABC-123"
```

📸 **Screenshot all 4 log outputs** — shows the same `TRACE-ABC-123` appearing in gateway, checkout, pricing, and inventory logs.

### 4c. Show auto-generated request ID (when client doesn't send one)

```powershell
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"item_id":"item-1","quantity":1}]}'
# Check response headers — should include X-Request-Id (auto-generated)
# Check logs — the auto-generated ID appears across services
kubectl logs -l app=gateway -n checkout-demo --tail=5
kubectl logs -l app=checkout -n checkout-demo --tail=5
```

---

## REQUIREMENT 5: Troubleshooting Evidence

> **What to show:** A repeatable diagnosis workflow with 5 categories of evidence.

### 5a. "What exists" — show all resources

```powershell
kubectl get deploy,pods,svc,ingress -n checkout-demo
kubectl get scaledobjects,httpscaledobjects -n checkout-demo
kubectl get pvc,secrets -n checkout-demo
```

📸 **Screenshot this.**

### 5b. Failure mode evidence — simulate a bad image and show events

```powershell
# Deploy a bad image to trigger a failure
kubectl set image deploy/checkout checkout=chinni-checkout:BROKEN -n checkout-demo

# Wait ~30 seconds, then show the failure
kubectl get pods -n checkout-demo
kubectl describe pod -l app=checkout -n checkout-demo | Select-String -Pattern "Events:" -Context 0,20
kubectl get events -n checkout-demo --sort-by='.lastTimestamp' | Select-Object -Last 15
```

📸 **Screenshot this** — shows ImagePullBackOff or ErrImageNeverPull events.

```powershell
# Restore the correct image
kubectl set image deploy/checkout checkout=chinni-checkout:latest -n checkout-demo
kubectl get pods -n checkout-demo -w
```

### 5c. Logs evidence

```powershell
# Show logs from each service
kubectl logs -l app=gateway -n checkout-demo --tail=20
kubectl logs -l app=checkout -n checkout-demo --tail=20
kubectl logs -l app=pricing -n checkout-demo --tail=20
kubectl logs -l app=inventory -n checkout-demo --tail=20
kubectl logs -l app=postgres -n checkout-demo --tail=10
```

### 5d. Service routing evidence

```powershell
kubectl get endpoints -n checkout-demo
kubectl get endpointslices -n checkout-demo
```

📸 **Screenshot this** — shows which pod IPs back each service.

### 5e. Inside-cluster connectivity check

```powershell
# Run a toolbox pod and test connectivity from inside the cluster
kubectl run toolbox --image=curlimages/curl -n checkout-demo --rm -it --restart=Never -- sh

# Inside the toolbox:
curl -s http://gateway:80/api/ping
curl -s http://checkout:8003/health
curl -s http://pricing:8001/health
curl -s http://inventory:8002/health
curl -s http://postgres:5432      # will error but proves DNS resolution works
exit
```

📸 **Screenshot the inside-cluster curl results.**

---

## REQUIREMENT 6: Persistence (Postgres)

> **What to show:** Secret-managed credentials, PVC storage, data survives pod restart.

### 6a. Show secret-managed credentials

```powershell
kubectl get secret postgres-credentials -n checkout-demo -o yaml
# Shows POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB (base64 encoded)
# Note: passwords are NOT in plaintext in manifests (they use Kubernetes Secrets)
```

### 6b. Show PVC-backed storage

```powershell
kubectl get pvc -n checkout-demo
# Expected: postgres-pvc  Bound  1Gi
```

### 6c. Insert a row via checkout API

```powershell
Invoke-RestMethod -Uri http://localhost/api/checkout -Method POST `
  -ContentType "application/json" `
  -Headers @{"X-Request-Id"="persist-test-001"} `
  -Body '{"items":[{"item_id":"item-1","quantity":3}]}'
# Note the order_id in the response
```

### 6d. Verify the row exists in Postgres

```powershell
# Connect to Postgres and query
kubectl exec deploy/postgres -n checkout-demo -- psql -U checkout -d checkout -t -c "SELECT id, request_id, total_cost FROM orders ORDER BY id DESC LIMIT 5;"

# Expected: shows the order row with request_id='persist-test-001'
```

📸 **Screenshot the SELECT output.**

### 6e. Restart the Postgres pod

```powershell
# Delete the pod (Kubernetes will recreate it)
kubectl delete pod -l app=postgres -n checkout-demo

# Wait for new pod to be ready
kubectl get pods -n checkout-demo -l app=postgres -w
```

### 6f. Verify data persisted after restart

```powershell
kubectl exec deploy/postgres -n checkout-demo -- psql -U checkout -d checkout -t -c "SELECT id, request_id, total_cost FROM orders ORDER BY id DESC LIMIT 5;"

# Expected: SAME rows as before — data survived the pod restart!
```

📸 **Screenshot this** — proves PVC persistence works.

---

## Summary Checklist

| # | Requirement | How to Demonstrate |
|---|------------|-------------------|
| 1 | Microservices composition | Show all 4 services + successful checkout flow |
| 2 | Reliability & partial failures | Scale pricing to 0, show gateway up + checkout fails fast |
| 3 | KEDA scaling | Show scale-to-zero, scale-from-zero, cold vs warm latency |
| 4 | Request correlation | Send X-Request-Id, grep logs across 4 services |
| 5 | Troubleshooting | Run all 5 diagnosis categories with screenshots |
| 6 | Persistence | Insert row → restart pod → verify row still exists |



Disable the KEDA HTTP scaler temporarily:
kubectl delete httpscaledobject gateway-http-scaler -n checkout-demo


Scale gateway yourself:
kubectl scale deploy gateway -n checkout-demo --replicas=1


Wait for readiness:
kubectl rollout status deploy/gateway -n checkout-demo --timeout=60s

verify
 kubectl get pods -n checkout-demo -l app=gateway
