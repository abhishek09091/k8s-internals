# 09 — DNS in Kubernetes

DNS in Kubernetes seems trivial until it isn't. The 3 things that matter:

1. **CoreDNS** as a Deployment + Service `kube-dns` at `10.96.0.10`.
2. **Pod's `/etc/resolv.conf`** — kubelet writes it, and `ndots:5` is the gotcha.
3. **NodeLocal DNSCache** — per-node DNS cache that fixes the ndots conntrack pressure.

---

## CoreDNS basics

Replaced kube-dns since 1.13. Single Go binary. Plugin-based.

Default install (kubeadm) creates:

- Deployment `coredns` in `kube-system`, 2 replicas.
- Service `kube-dns` in `kube-system`, ClusterIP `10.96.0.10` (the 10th IP in the service CIDR), port 53/UDP+TCP.
- ConfigMap `coredns/Corefile`.
- ServiceAccount with RBAC to read `services`, `endpoints`, `endpointslices`, `pods`, `namespaces`.

### The Corefile

```
.:53 {
    errors
    health {
       lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf {
       max_concurrent 1000
    }
    cache 30
    loop
    reload
    loadbalance
}
```

What each plugin does:

- `errors` — log errors.
- `health` — `:8080/health`. `lameduck` keeps responding healthy for 5s during shutdown so the Service endpoint isn't yanked instantly.
- `ready` — `:8181/ready` for readiness probe; "ready" means all plugins below are loaded.
- `kubernetes cluster.local ...` — the heart. Watches Services + EndpointSlices; returns DNS records for `<svc>.<ns>.svc.cluster.local`, headless service A records, pod-by-IP `<a-b-c-d>.<ns>.pod.cluster.local`, SRV records for ports.
- `prometheus :9153` — metrics.
- `forward . /etc/resolv.conf` — anything not `cluster.local` is forwarded upstream (taken from CoreDNS pod's own resolv.conf, which by default is the host's resolv.conf).
- `cache 30` — 30 s positive cache, 5 s negative cache.
- `loop` — detects DNS forwarding loops (CoreDNS forwarding to itself). It crashes on detection — better to fail fast.
- `reload` — auto-reload Corefile changes (no restart).
- `loadbalance` — randomize round-robin for A records.

### Records served

- `nginx.default.svc.cluster.local` → A record = ClusterIP of the Service.
- Headless service: `cassandra.db.svc.cluster.local` → multiple A records, one per ready endpoint.
- StatefulSet pods: `cassandra-0.cassandra.db.svc.cluster.local` → A record = pod IP (when service is headless).
- SRV: `_http._tcp.nginx.default.svc.cluster.local` → port + target.
- Pod IP reverse: `1-2-3-4.default.pod.cluster.local` → A record = `1.2.3.4` (rarely useful).
- ExternalName Service: returns CNAME to the configured external name.

### TTL

Default 30 s (configurable). Important: short TTL is essential for K8s — pods come and go. But it means many DNS queries.

---

## Pod `/etc/resolv.conf` and the `ndots:5` gotcha

When kubelet starts a pod with `dnsPolicy: ClusterFirst` (default), it writes:

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

What `ndots:5` does (and why it bites):

- The resolver applies `search` domains to a name **only if it has fewer than `ndots` dots**.
- `ndots:5` means "for any name with fewer than 5 dots, try every search domain first".
- So when a pod resolves `google.com` (1 dot, less than 5):
  1. Try `google.com.default.svc.cluster.local` — NXDOMAIN
  2. Try `google.com.svc.cluster.local` — NXDOMAIN
  3. Try `google.com.cluster.local` — NXDOMAIN
  4. Try `google.com.` (absolute) — finally resolved

Four queries instead of one. Each query goes to CoreDNS, gets cached negatively, but still a real cost.

Why `ndots:5`? Because Service short names like `nginx` and `nginx.default` need search-domain expansion. The default was deliberately high to make DNS "just work" inside the cluster.

### Mitigations

1. **Use FQDNs** in pod config: `external.example.com.` (with the trailing dot) bypasses search.
2. **Lower `ndots`** per-pod via `dnsConfig`:

```yaml
spec:
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

3. **NodeLocal DNSCache** (next section) — absorbs the negative-lookup storm.

---

## DNS policies (`spec.dnsPolicy`)

| Policy | Resolves via |
|--------|--------------|
| `ClusterFirst` (default) | CoreDNS first, fallthrough to upstream from CoreDNS Corefile. |
| `Default` | The host node's `/etc/resolv.conf` directly (no CoreDNS). |
| `None` | Whatever you specify in `dnsConfig`. |
| `ClusterFirstWithHostNet` | Same as `ClusterFirst` but specifically for `hostNetwork: true` pods (which by default would inherit the host's resolv.conf). |

Edge case: `hostNetwork: true` + no `ClusterFirstWithHostNet` → pod uses host DNS, can't resolve `cluster.local`. Common interview gotcha.

---

## NodeLocal DNSCache

A DaemonSet that runs a CoreDNS instance **on every node**, listening on a special link-local IP `169.254.20.10`. Pods are reconfigured (or the kubelet args adjusted) so their `nameserver` is `169.254.20.10` instead of the cluster `kube-dns` Service.

Why:

- Most pod DNS queries are cluster-internal, low latency. A per-node cache eliminates network hops.
- The cache absorbs the `ndots:5` negative-lookup storm.
- It avoids **conntrack** entries for DNS — UDP DNS to `kube-dns` Service ClusterIP creates a conntrack entry per query, which can fill the table on busy nodes.
- Falls back via TCP to upstream CoreDNS for anything not cached, so you don't lose DNS during a restart.

```mermaid
flowchart LR
  Pod -->|"169.254.20.10:53 UDP"| NodeLocal[NodeLocal DNSCache - DaemonSet]
  NodeLocal -->|TCP - bypasses conntrack| CoreDNS[CoreDNS Deployment]
  CoreDNS --> Upstream[Host /etc/resolv.conf upstream]
```

The trick: `169.254.x.x` link-local doesn't go through conntrack on Linux (when the destination is bound on a dummy interface).

How it works under the hood:

- The DaemonSet pods bind `169.254.20.10` on a dummy interface (`nodelocaldns`).
- They run a CoreDNS instance with a Corefile that caches and forwards to the cluster's CoreDNS via TCP.
- iptables `NOTRACK` rules on the node skip conntrack for traffic destined to `169.254.20.10:53`.
- Pods use it via `nameserver 169.254.20.10` in `/etc/resolv.conf` (configured by passing `--cluster-dns=169.254.20.10` to kubelet).

Recommended for any cluster running > 50 nodes or seeing DNS issues. Massive operational improvement.

---

## End-to-end DNS lookup path (with NodeLocal DNSCache)

```mermaid
sequenceDiagram
  autonumber
  participant App as App in pod
  participant R as glibc resolver in pod
  participant NL as NodeLocal DNSCache (169.254.20.10)
  participant CD as CoreDNS Deployment (kube-dns 10.96.0.10)
  participant Up as Upstream resolver (host)

  App->>R: getaddrinfo("nginx")
  R->>R: append search domains (ndots:5)
  R->>NL: A? nginx.default.svc.cluster.local
  alt cached
    NL-->>R: A 10.96.x.y
  else not cached
    NL->>CD: TCP A? nginx.default.svc.cluster.local
    CD->>CD: kubernetes plugin: lookup Service
    CD-->>NL: A 10.96.x.y
    NL-->>R: A 10.96.x.y (ttl 30)
  end
  R-->>App: 10.96.x.y
  App->>App: connect 10.96.x.y:80 (kube-proxy DNATs)
```

For external names:

```
App: getaddrinfo("api.github.com")
  -> nodelocal: A? api.github.com.default.svc.cluster.local -> NXDOMAIN
  -> nodelocal: A? api.github.com.svc.cluster.local -> NXDOMAIN
  -> nodelocal: A? api.github.com.cluster.local -> NXDOMAIN
  -> nodelocal: A? api.github.com -> forward to CoreDNS -> upstream -> 140.82.112.6
```

NodeLocal caches all four answers (positive and negative).

---

## Common DNS failures and fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `nslookup kubernetes.default` from busybox returns SERVFAIL | CoreDNS pods aren't running (PodCIDR not ready, CNI not installed) | Install CNI; check `kubectl -n kube-system get pods -l k8s-app=kube-dns` |
| CoreDNS pod in CrashLoopBackOff with "loop detected" | CoreDNS' upstream resolver from `/etc/resolv.conf` points at itself (e.g. host has `nameserver 127.0.0.53` from systemd-resolved) | Replace `forward . /etc/resolv.conf` with explicit `forward . 8.8.8.8 1.1.1.1` |
| Sporadic 5-second DNS timeouts | Linux kernel race in conntrack with parallel A+AAAA queries to UDP DNS | Use NodeLocal DNSCache (TCP), or `single-request-reopen` in resolv.conf, or kernel patch |
| `nslookup external.com` slow | `ndots:5` causes 4 NXDOMAINs first | NodeLocal DNSCache, lower ndots, or use FQDN |
| Pod can resolve `nginx.default.svc.cluster.local` but not `nginx` | Wrong namespace; `search` order matters | Add namespace prefix or run pod in same namespace |
| `hostNetwork: true` pod can't resolve cluster names | dnsPolicy default is wrong for hostNet | Set `dnsPolicy: ClusterFirstWithHostNet` |
| Some pods get stale answers after Service IP change | TTL too long, or app caching DNS forever | Restart app, or reduce CoreDNS `cache` directive TTL |
| `getaddrinfo("foo.bar.svc.cluster.local")` fails for one user but not another | RBAC blocked CoreDNS' SA from reading Services in some namespace | `kubectl auth can-i list services --as system:serviceaccount:kube-system:coredns` |

---

## Pod `dnsConfig` for fine-grained control

```yaml
spec:
  dnsPolicy: None       # we handle it
  dnsConfig:
    nameservers:
      - 1.1.1.1
    searches:
      - example.com
    options:
      - name: ndots
        value: "1"
      - name: edns0
```

Useful for pods that talk only to external services and don't need cluster DNS at all (latency win).

---

## ExternalDNS

A controller that watches Services / Ingresses with annotations (`external-dns.alpha.kubernetes.io/hostname=foo.example.com`) and pushes records to **external** DNS providers (Route53, Cloudflare, Bind, RFC2136). Not part of cluster DNS — it's how cluster traffic is exposed to external DNS.

Often confused with CoreDNS but does the opposite job.

---

## Cross-references

- Service ClusterIP that DNS resolves to: [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
- StatefulSet pods using headless service DNS: [10-scheduling-taints-affinity.md](10-scheduling-taints-affinity.md)
- DNS troubleshooting workflow: [15-troubleshooting-cheatsheet.md](15-troubleshooting-cheatsheet.md)
