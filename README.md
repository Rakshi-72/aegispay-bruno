# AegisPay Bruno Collection

Plain-text [Bruno](https://www.usebruno.com/) collection covering all AegisPay APIs, RBAC/tenant-isolation checks, gRPC risk scoring, and local observability health probes.

## Open in Bruno
1. Open Bruno → **Open Collection** → select `D:\coding\aegispay-bruno`.
2. Choose an environment from the top-right dropdown:
   - **`local-envoy`** *(default)* — sends `/v1/payments` and `/v1/ledger` through Envoy TLS 1.3 (`https://localhost:8443`), `/v2/payments` directly to `https://localhost:8081` (until `/v2/payments` is added to `envoy.yaml`), and `/v1/risk/rules` to `https://localhost:8083`.
   - **`local-direct-mtls`** — calls every microservice directly over TLS 1.3 mTLS (`:8081`, `:8082`, `:8083`).
   - **`local-plain-http`** — calls services over plain HTTP when started **without** `-Dquarkus.profile=mtls`.

## TLS / mTLS Setup in Bruno (for `local-envoy` & `local-direct-mtls`)
The local dev CA and client certs live in `D:\coding\aegispay-platform-sdk\infra\pki\generated\`:
- **Custom CA Certificate** (Preferences → General → CA Certificate):
  `D:\coding\aegispay-platform-sdk\infra\pki\generated\ca-bundle.pem`
- **Client Certificate** (Collection Settings → Client Certificates, required for direct calls to `:8081`, `:8082`, `:8083`, and gRPC `:9001`):
  - Domain: `localhost`
  - Cert: `D:\coding\aegispay-platform-sdk\infra\pki\generated\envoy-client.pem`
  - Key: `D:\coding\aegispay-platform-sdk\infra\pki\generated\envoy-client.key`
  *(Note: Envoy `:8443` only requires the CA cert; direct service ports `:8081/:8082/:8083/:9001` require mTLS client auth.)*

## Suggested Run Order
1. `01-Auth/01-Get-Merchant-A-Token` (stores `accessToken` and `merchantAToken`)
2. `01-Auth/02-Get-Merchant-B-Token` (stores `merchantBToken`, no `risk:admin` role)
3. `02-Payments-v1/` (create → idempotent replay → 422 payload mismatch → get → capture → refund)
4. `03-Payments-v2/` (create v2 → get v2, verifies `schemaVersion: 2`, `riskDecision`, and no `Deprecation` header)
5. `04-Ledger-v1/` (wait ~2–5s after capture/refund for Outbox → Kafka → Ledger, then balance → 304 ETag → cursor page 1 → page 2)
6. `05-Risk-Admin-v1/` (get rules → replace rules → gRPC `ScorePayment`)
7. `06-Security-Checks/` (401 missing JWT, 404 cross-tenant, spoofed `X-Aegis-Tenant-Id` ignored, 403 missing `risk:admin`)
8. `07-Health-And-Infra/` (health probes for all 4 microservices + Apicurio + Prometheus + Grafana)

## Note on CLI (`bru run`)
For HTTP flows via `local-envoy` / `local-plain-http`:
```powershell
bru run --env local-envoy --cacert D:\coding\aegispay-platform-sdk\infra\pki\generated\ca-bundle.pem
```
*(Interactive gRPC execution runs in the Bruno Desktop UI.)*

## Local Dev Credentials
The Keycloak client secrets in `environments/*.bru` are **local Docker dev realm secrets only** (`aegispay-realm.json`). Never commit real staging/production secrets into `.bru` files — move them to `vars:secret` or a secret manager.
