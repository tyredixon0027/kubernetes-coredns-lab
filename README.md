# kubernetes-coredns-lab
# kubernetes-coredns-lab

> Kubernetes-native DNS configuration, service discovery validation, and identity-aware CoreDNS tuning — demonstrating how DNS underpins IAM infrastructure in production clusters.

---

## Why This Project Exists

DNS is the first link in every authentication chain. Before a pod can reach an LDAP server, an OAuth2 issuer, or a Saviynt instance — it resolves a hostname. In Kubernetes, that resolution goes through CoreDNS. An IAM engineer who can configure, debug, and monitor cluster DNS controls a critical layer of the identity stack.

This lab documents a custom CoreDNS configuration with real IAM-relevant use cases: service aliasing for identity providers, stub zones for internal IdP integration, Prometheus metrics exposure, and cross-namespace service discovery validation.

---

## Architecture

```
Pod
 │
 ▼
CoreDNS (10.96.0.10:53)
 ├── cluster.local zone
 │    ├── Rewrite: auth-service → real-auth-svc.identity (IdP alias)
 │    ├── Stub zone: idp.internal → 10.96.0.20 (enterprise LDAP/AD sim)
 │    └── Kubernetes service discovery
 │
 └── External zone (.:53)
      └── Forward → 8.8.8.8 / 8.8.4.4 (OIDC / OAuth2 endpoints)
```

---

## Features

| Feature | IAM Relevance |
|---|---|
| Service name rewrite rule | Decouple identity provider endpoints from pod configs — rotate backend services without client reconfiguration |
| Stub zone for `idp.internal` | Simulate enterprise LDAP / Active Directory DNS integration |
| Prometheus metrics on `:9153` | Monitor DNS latency to auth services — slow DNS = slow logins |
| External upstream (8.8.8.8) | Resolve external OIDC / OAuth2 provider endpoints from within the cluster |
| Short TTL on auth records | Prevent stale DNS caching of identity provider addresses |

---

## Prerequisites

- Kubernetes cluster (tested on v1.28+)
- `kubectl` configured with cluster access
- CoreDNS running as the cluster DNS provider (default for kubeadm clusters)

Verify CoreDNS is running:
```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

---

## Quick Start

### 1. Back up the existing CoreDNS ConfigMap

```bash
kubectl get configmap coredns -n kube-system -o yaml > coredns-backup.yaml
```

Always back up before modifying cluster DNS. A misconfigured CoreDNS will break all pod-to-pod communication.

### 2. Apply the custom ConfigMap

```bash
kubectl apply -f coredns-configmap.yaml
```

### 3. Reload CoreDNS

CoreDNS watches its ConfigMap and reloads automatically (the `reload` plugin handles this). Force a rollout if needed:

```bash
kubectl rollout restart deployment/coredns -n kube-system
kubectl rollout status deployment/coredns -n kube-system
```

### 4. Verify DNS resolution

Confirm cluster DNS is responding:
```bash
kubectl run dns-test --image=busybox --restart=Never -it --rm -- \
  nslookup kubernetes.default.svc.cluster.local
```

Expected output:
```
Server:         10.96.0.10
Address:        10.96.0.10:53

Name:   kubernetes.default.svc.cluster.local
Address: 10.96.0.1
```

Confirm external resolution:
```bash
kubectl run dns-ext --image=busybox --restart=Never -it --rm -- \
  nslookup google.com
```

### 5. Inspect the resolv.conf inside a pod

```bash
kubectl run resolv-check --image=busybox --restart=Never -it --rm -- \
  cat /etc/resolv.conf
```

Expected:
```
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

---

## Cross-Namespace Service Discovery

One of the most important DNS behaviors for IAM: pods in one namespace resolving services in another.

Deploy a test service in the `identity` namespace:
```bash
kubectl create namespace identity

kubectl run identity-svc --image=nginx \
  --namespace=identity \
  --expose --port=80
```

Resolve it from the `default` namespace:
```bash
kubectl run cross-ns-test --image=busybox --restart=Never -it --rm -- \
  nslookup identity-svc.identity.svc.cluster.local
```

This is how a pod running an IAM agent in `default` would reach an identity provider deployed in a dedicated `identity` namespace.

---

## Prometheus Metrics

CoreDNS exposes metrics at `:9153/metrics`. Key metrics for IAM monitoring:

| Metric | What It Tells You |
|---|---|
| `coredns_dns_request_duration_seconds` | Latency of DNS queries — spikes mean auth slowdowns |
| `coredns_dns_responses_total` | Total responses by rcode (NOERROR, NXDOMAIN, SERVFAIL) |
| `coredns_forward_request_duration_seconds` | Upstream resolver latency (8.8.8.8, IdP DNS) |
| `coredns_cache_hits_total` | Cache efficiency — low hits = repeated IdP lookups |

Access metrics from within the cluster:
```bash
kubectl run metrics-test --image=curlimages/curl --restart=Never -it --rm -- \
  curl http://10.96.0.10:9153/metrics
```

---

## Restore Original Config

```bash
kubectl apply -f coredns-backup.yaml
kubectl rollout restart deployment/coredns -n kube-system
```

---

## Files

```
kubernetes-coredns-lab/
├── coredns-configmap.yaml   # Custom CoreDNS Corefile with IAM-tuned config
├── coredns-backup.yaml      # Your backup of the original (generated locally)
└── README.md
```

---

## Key Concepts Demonstrated

- **CoreDNS Corefile syntax** — zone blocks, plugin chaining, forwarding
- **DNS rewrite rules** — service aliasing for identity provider decoupling
- **Stub zones** — routing internal IdP domains to dedicated resolvers
- **Cross-namespace service discovery** — foundational for multi-tier IAM deployments
- **Prometheus integration** — observability for DNS-dependent auth flows
- **TTL strategy** — balancing cache efficiency against auth record freshness

