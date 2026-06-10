# nginx-gateway-observability

Observability stack for **NGINX Gateway Fabric (NGF)** on the homelab cluster:
Prometheus metrics for the NGF control plane and NGINX data plane, plus
**per-HTTPRoute metrics** derived from OpenTelemetry traces via an OTel
Collector running the spanmetrics connector.

Managed by Argo CD as the `nginx-gateway-observability` application
(see [`bootstrap/application.yaml`](bootstrap/application.yaml)).

> The NGF deployment itself remains a plain Helm release (`ngf` in namespace
> `nginx-gateway`, chart `oci://ghcr.io/nginx/charts/nginx-gateway-fabric`
> v2.6.0) and is **not** managed by this app. See
> [Helm release notes](#helm-release-notes).

---

## Table of contents

- [Environment](#environment)
- [Architecture](#architecture)
- [Metric sources](#metric-sources)
- [Per-HTTPRoute metrics](#per-httproute-metrics)
- [Repo layout](#repo-layout)
- [Bootstrap](#bootstrap)
- [Adding a new HTTPRoute](#adding-a-new-httproute)
- [Example queries](#example-queries)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Helm release notes](#helm-release-notes)
- [Design decisions](#design-decisions)

---

## Environment

| Component | Detail |
|---|---|
| Cluster | 4-node Kubernetes v1.36 (Fedora Server, CRI-O, Cilium) |
| NGF | nginx-gateway-fabric **2.6.0**, Helm release `ngf`, namespace `nginx-gateway` |
| Control plane | `ngf-nginx-gateway-fabric` Deployment, HPA 2–6 replicas, metrics on `:9113` |
| Data plane | `ngf-gateway-nginx` Deployment, HPA 2–6 replicas, LoadBalancer `172.16.0.6` |
| Gateway | `ngf-gateway` — listeners `HTTP:80`, `HTTPS:443`, `TCP:5432` (pgsql), all namespaces allowed |
| Client IPs | PROXY protocol from upstream LB (`rewriteClientIP`, trusted `10.10.0.254`) |
| Monitoring | kube-prometheus-stack (namespace `kube-prometheus-stack`), Prometheus operator |
| Collector | `ngf-otel-collector` — opentelemetry-collector-contrib **0.131.0** |

The kube-prometheus-stack Prometheus runs with empty
`podMonitorSelector`/`serviceMonitorSelector` (`{}`), so PodMonitors in any
namespace are discovered without special labels. The `release:
kube-prometheus-stack` label is still applied to all PodMonitors here for
convention. Note: `prometheus.io/scrape` pod annotations are **ignored** by
this Prometheus — discovery happens only through PodMonitor/ServiceMonitor,
which is why this repo exists.

## Architecture

```
                                  spans (OTLP/gRPC :4317)
  ngf-gateway-nginx pods  ─────────────────────────────────►  ngf-otel-collector
  (nginx + nginx-agent)                                        (spanmetrics connector)
   │                                                            │
   │ :9113/metrics                                              │ :8889/metrics
   │ (nginx-agent embedded OTel                                 │ (per-route metrics:
   │  collector: nginxreceiver →                                │  ngf_calls_total,
   │  Prometheus exporter)                                      │  ngf_duration_*)
   ▼                                                            ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │   Prometheus (kube-prometheus-stack) — discovers via PodMonitor  │
  └──────────────────────────────────────────────────────────────────┘
   ▲
   │ :9113/metrics (controller-runtime + NGF controller metrics)
  ngf-nginx-gateway-fabric pods (control plane)
```

Span flow for per-route metrics:

1. `NginxProxy` `ngf-proxy-config` configures the nginx OTel module exporter:
   `telemetry.exporter.endpoint: ngf-otel-collector.nginx-gateway.svc.cluster.local:4317`
   (OTLP/gRPC), `serviceName: ngf` → spans carry
   `service.name = ngf:nginx-gateway:ngf-gateway:ngf`.
2. `ObservabilityPolicy` resources switch tracing **on per route** — NGF emits
   no spans for a route unless a policy targets it.
3. The collector's **spanmetrics connector** aggregates spans into RED metrics
   (rate/errors/duration). Traces are not stored anywhere — no tracing backend
   exists; spans exist only to be counted.
4. Prometheus scrapes the collector's `:8889` Prometheus exporter.

## Metric sources

| Source | Port | PodMonitor | Metrics |
|---|---|---|---|
| NGF control plane | 9113 | `ngf-control-plane` | controller-runtime, reconcile/reload counters, event batch latency (~5.5k series) |
| NGINX data plane | 9113 | `ngf-data-plane` | stub_status-level from nginx-agent's embedded OTel collector: `nginx_http_connections_total`, `nginx_http_connection_count_connections`, `nginx_http_requests_total`, … — **global, not per route** (~90 series/pod) |
| OTel collector | 8889 | `ngf-otel-collector` | **per-HTTPRoute**: `ngf_calls_total`, `ngf_duration_milliseconds_*` |

All three scraped every 30s. NGINX OSS exposes no per-server/per-location
counters (that's an NGINX Plus feature), which is why per-route metrics are
trace-derived.

## Per-HTTPRoute metrics

Produced by the spanmetrics connector with a 30s flush interval:

| Metric | Type | Meaning |
|---|---|---|
| `ngf_calls_total` | counter | requests per route/method/status |
| `ngf_duration_milliseconds_bucket/sum/count` | histogram | request latency (buckets 2ms–10s) |

Key labels:

| Label | Source | Example |
|---|---|---|
| `net_host_name` | span attr — **the HTTPRoute hostname; the per-route key** | `grafana.apps.k8s.aizuddinzali.com` |
| `http_route` | matched location path | `/` |
| `http_method` | request method | `GET` |
| `http_status_code` | response status | `200` |
| `service_name` | NGF service name | `ngf:nginx-gateway:ngf-gateway:ngf` |

Tracing is enabled for **all 15 HTTPRoutes across 13 namespaces** by
`ObservabilityPolicy/ngf-tracing` in each route namespace
([`manifests/observability-policies.yaml`](manifests/observability-policies.yaml)),
with `strategy: ratio, ratio: 100, context: propagate`.

## Repo layout

```
bootstrap/
  application.yaml              Argo CD Application (apply once, manually)
manifests/                      ← Argo CD syncs this directory
  podmonitors.yaml              PodMonitors: NGF control plane + data plane
  otel-collector.yaml           Collector ConfigMap/Deployment/Service/PodMonitor
  observability-policies.yaml   ObservabilityPolicy per HTTPRoute namespace (13)
docs/
  ngf-helm-values-patch.yaml    Values to merge into the ngf Helm release
README.md
```

## Bootstrap

All resources are already live in-cluster (applied with kubectl); Argo CD
adopts them on first sync since names and namespaces match.

```sh
# 1. Create the repo in Gitea (org: infrastructure) and push
git remote add origin https://gitea.aizuddinzali.com/infrastructure/nginx-gateway-observability.git
git push -u origin main

# 2. Register the Argo CD application
kubectl apply -f bootstrap/application.yaml

# 3. Confirm
kubectl -n argocd get application nginx-gateway-observability
```

Sync policy is `automated` with `prune: true` and `selfHeal: true`, matching
the other apps in this cluster.

## Adding a new HTTPRoute

Per-route metrics only appear for routes targeted by an ObservabilityPolicy.

**New namespace** — add a policy to `manifests/observability-policies.yaml`:

```yaml
apiVersion: gateway.nginx.org/v1alpha2
kind: ObservabilityPolicy
metadata:
  name: ngf-tracing
  namespace: <route-namespace>
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: <route-name>
  tracing:
    strategy: ratio
    ratio: 100
    context: propagate
```

**Existing namespace** — append a `targetRefs` entry to that namespace's
policy. (ObservabilityPolicy is namespaced and may only target routes in its
own namespace.)

Commit, push, let Argo CD sync, then confirm:
`kubectl -n <ns> get observabilitypolicy ngf-tracing -o yaml` →
`Accepted=True` under `status.ancestors`.

## Example queries

```promql
# Requests/s per route
sum by (net_host_name) (rate(ngf_calls_total[5m]))

# p95 latency per route
histogram_quantile(0.95,
  sum by (net_host_name, le) (rate(ngf_duration_milliseconds_bucket[5m])))

# 5xx ratio per route
sum by (net_host_name) (rate(ngf_calls_total{http_status_code=~"5.."}[5m]))
/ sum by (net_host_name) (rate(ngf_calls_total[5m]))

# Status code breakdown for one route
sum by (http_status_code) (rate(ngf_calls_total{net_host_name="www.aizuddinzali.com"}[5m]))

# Gateway-wide connections (data plane, stub_status level)
sum(nginx_http_connection_count_connections{nginx_connections_outcome="ACTIVE"})

# NGF control plane reloads
rate(nginx_gateway_fabric_nginx_reloads_total[15m])
```

## Verification

```sh
# All NGF scrape targets healthy (expect 5 pods up: 2 control plane, 2 data plane, 1 collector)
kubectl get --raw '/api/v1/namespaces/kube-prometheus-stack/services/kube-prometheus-stack-prometheus:9090/proxy/api/v1/targets?state=active' \
  | jq -r '.data.activeTargets[] | select(.scrapePool|contains("nginx-gateway")) | [.scrapePool,.labels.pod,.health] | @tsv'

# Per-route metrics flowing
kubectl get --raw '/api/v1/namespaces/kube-prometheus-stack/services/kube-prometheus-stack-prometheus:9090/proxy/api/v1/query?query=sum(ngf_calls_total)%20by%20(net_host_name)' \
  | jq '.data.result'

# Policies accepted by NGF
kubectl get observabilitypolicies -A

# Raw collector output
kubectl get --raw '/api/v1/namespaces/nginx-gateway/services/ngf-otel-collector:8889/proxy/metrics' | grep ^ngf_calls
```

To generate test traffic from inside the cluster, remember the listeners
expect **PROXY protocol** (plain curl gets a connection reset / `000`):

```sh
kubectl run curl --rm -i --restart=Never --image=curlimages/curl:8.13.0 -n nginx-gateway --command -- \
  curl -sk --haproxy-protocol -o /dev/null -w '%{http_code}\n' \
  -H 'Host: healthcheck.apps.k8s.aizuddinzali.com' \
  --resolve healthcheck.apps.k8s.aizuddinzali.com:443:10.135.91.90 \
  https://healthcheck.apps.k8s.aizuddinzali.com/
```

(`10.135.91.90` = ClusterIP of `ngf-gateway-nginx`.)

## Troubleshooting

| Symptom | Check |
|---|---|
| No `ngf_*` metrics at all | Collector running? `kubectl -n nginx-gateway logs deploy/ngf-otel-collector`. NginxProxy telemetry endpoint set? `kubectl -n nginx-gateway get nginxproxy ngf-proxy-config -o yaml` |
| Metrics missing for one route | Does an ObservabilityPolicy target it, and is it `Accepted=True`? Spans only exist for requests made **after** the policy was accepted |
| Targets down in Prometheus | `kubectl -n nginx-gateway get podmonitors`; port names must match container ports (`metrics`) |
| Collector OOM / high cardinality | Check series count on `:8889`; reduce spanmetrics `dimensions` or add filtering. `http.route` is the matched location (bounded), but a route matching arbitrary paths via regex could expand it |
| Spans dropped under load | nginx OTel module batch defaults apply; tune `telemetry.exporter.{batchSize,batchCount,interval}` on the NginxProxy |

## Helm release notes

The live `NginxProxy` (`ngf-proxy-config`) fields `metrics`, `telemetry`,
`rewriteClientIP` and `ipFamily` were set with `kubectl patch` and are **not**
in the `ngf` Helm release values. Helm's three-way merge won't remove fields
it never set, so plain `helm upgrade` is safe — but to make values
authoritative, merge [`docs/ngf-helm-values-patch.yaml`](docs/ngf-helm-values-patch.yaml):

```sh
helm upgrade ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --version 2.6.0 -n nginx-gateway --reuse-values -f docs/ngf-helm-values-patch.yaml
```

Also note: the release values contain a **top-level `config:` key
(dnsResolver, ipFamily) that the 2.x chart ignores** — the correct location is
`nginx.config`. In particular `dnsResolver.disableIPv6: true` from those old
values is not live on the NginxProxy today; add it under `nginx.config` if
still wanted.

## Design decisions

- **Trace-derived metrics instead of NGINX Plus**: per-zone counters require
  Plus. The OTel module ships in the NGF OSS data plane image, so spans +
  spanmetrics give per-route RED metrics for free.
- **100% sampling**: span-derived metrics undercount proportionally with the
  sampling ratio. Homelab traffic volume makes 100% cheap; lower per-route
  ratios only if trace volume becomes a problem, accepting the undercount.
- **No tracing backend**: traces pipeline terminates at the spanmetrics
  connector. If Tempo/Jaeger is added later, add it as a second exporter in
  the `traces` pipeline of the collector config and traces are stored with no
  changes on the NGF side.
- **PodMonitor over ServiceMonitor**: no Service exposes the metrics ports
  (control plane Service only exposes 443; data plane Service only the
  listener ports), so pod-level discovery is the natural fit.
- **Collector in `nginx-gateway` namespace**: it serves only NGF; keeping it
  next to the gateway avoids cross-namespace policy churn and keeps the Argo
  CD app single-namespace (except the ObservabilityPolicies, which must live
  with their routes).
