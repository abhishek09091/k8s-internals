# 08 — Services and Load Balancing

This chapter answers two related interview questions:

1. **How does a Service actually work end-to-end?** (kube-proxy, EndpointSlices)
2. **How does an external load balancer learn the node IPs?** (cloud-controller / MetalLB / kube-vip / hardware LB controllers)

---

## Service types — what each one programs

| Type | Where it's reachable | Implementation |
|------|----------------------|----------------|
| `ClusterIP` (default) | Inside the cluster only | kube-proxy DNATs the virtual IP to a pod IP |
| `NodePort` | ClusterIP **plus** a port (30000-32767) on every node's IP | iptables DNAT on incoming packets to that port |
| `LoadBalancer` | NodePort **plus** an external LB pointed at all node IPs | Cloud / MetalLB / hardware LB controller fronts the NodePort |
| `ExternalName` | Returns a CNAME to the value | CoreDNS `kubernetes` plugin returns a CNAME record |
| Headless (`clusterIP: None`) | Inside the cluster, but no proxying | DNS returns A records for every endpoint pod |

### What ClusterIP gives you

`kubectl create service clusterip foo --tcp=80:8080` → assigns `10.96.x.y:80` from `--service-cluster-ip-range`. That IP doesn't live on any interface anywhere — it's purely a kube-proxy iptables/ipvs target.

You'll see the service as the `kubernetes` Service: `10.96.0.1:443` is the apiserver, accessible from any pod.

### Headless services

```yaml
spec:
  clusterIP: None
  selector: ...
  ports: [...]
```

No virtual IP, no DNAT. CoreDNS returns one A record **per ready endpoint** when you resolve `<svc>.<ns>.svc.cluster.local`. Used by:

- StatefulSets — each pod gets a stable DNS name (`pod-0.headless-svc.ns.svc.cluster.local`).
- Apps that want client-side load balancing (gRPC, Cassandra drivers).
- Service discovery without proxy overhead.

---

## Endpoints vs EndpointSlices

For each Service, controllers maintain the list of backend pod IPs.

- **Endpoints** (legacy, single object per Service): one `Endpoints` object lists all pod IPs. Updates touch one big object → bad for big services.
- **EndpointSlices** (`discovery.k8s.io/v1`, default since 1.21): sharded into many slices (each up to 100 endpoints by default). Updates only touch the affected slice. Massive improvement at scale.

Each slice has:
- `endpoints[]` — list of `{addresses, conditions: {ready, serving, terminating}, hostname, nodeName, zone}`.
- `ports[]`.
- `addressType: IPv4 | IPv6 | FQDN`.

The `serving` condition (vs `ready`) lets clients consume terminating-but-still-serving pods (graceful shutdown).

---

## kube-proxy modes (recap from worker-plane)

| Mode | Mechanism | Best for |
|------|-----------|----------|
| `iptables` | netfilter NAT chains, random-mode for LB | Default; OK up to ~5k Services |
| `ipvs` | IPVS hash tables | Bigger clusters, less rule churn |
| `nftables` | nftables rules | New default in newer Kubernetes |
| (Cilium) | eBPF socket-LB | Largest scale, lowest latency |

### iptables chains (high level)

```
PREROUTING (nat) ──> KUBE-SERVICES
                   ├── (match clusterIP, port) ──> KUBE-SVC-<hash>
                   │     ├── (random 1/N) ──> KUBE-SEP-<hash> ──> DNAT to pod IP
                   │     ├── (random 1/(N-1)) ──> KUBE-SEP-<hash>
                   │     └── ...
                   └── (NodePort match) ──> KUBE-NODEPORTS ──> KUBE-SVC-<hash>
```

Per Service:
- One `KUBE-SVC-<hash>` chain.
- One `KUBE-SEP-<hash>` chain per backend.

Plus `KUBE-MARK-MASQ` for hairpin / external traffic.

### ipvs differences

- One `IPVS` virtual server per Service.
- Real servers are pod IPs.
- Scheduler `rr`/`wrr`/`sh`/`lc`.
- Rule changes are O(1) instead of regenerating big iptables blobs.

The host needs a dummy interface (`kube-ipvs0`) where Service VIPs are bound (so the kernel's input path treats them as local, then IPVS rewrites them).

---

## externalTrafficPolicy and internalTrafficPolicy

For `NodePort` and `LoadBalancer`:

- **`externalTrafficPolicy: Cluster`** (default): inbound traffic to any node is DNAT'd to *any* backend pod (possibly on a different node). Source IP is **SNATed** to the receiving node's IP (otherwise reply path breaks). You lose client IP.
- **`externalTrafficPolicy: Local`**: only nodes that have a backend pod accept the traffic. Source IP is preserved. Nodes without local backends drop the packet (LB health-check decides which nodes to send to).

For ClusterIP traffic (in-cluster):

- **`internalTrafficPolicy: Cluster`** (default): any backend pod cluster-wide.
- **`internalTrafficPolicy: Local`**: only pods on the same node as the client. Used to keep traffic node-local (DaemonSet sidecars, log shippers, etc.).

### Topology-aware routing

`service.kubernetes.io/topology-mode: Auto` (used to be `topologyAwareHints`). EndpointSlice controller annotates slices with hints, kube-proxy prefers same-zone backends. Saves cross-AZ bandwidth in cloud, reduces latency. Activates only when there are enough endpoints per zone.

### Session affinity

`spec.sessionAffinity: ClientIP` → kube-proxy installs sticky rules (iptables `recent` module, or IPVS `sh` scheduler). Sticky for `sessionAffinityConfig.clientIP.timeoutSeconds`.

---

## How an external load balancer learns the node IPs

This is **the** interview question. Three contexts.

### Context A: Cloud (AWS/GCP/Azure)

```mermaid
sequenceDiagram
  autonumber
  participant U as kubectl apply Service type=LoadBalancer
  participant API as kube-apiserver
  participant SC as service-controller<br/>(in cloud-controller-manager)
  participant CL as Cloud LB API
  participant LB as Cloud LB
  participant N as Nodes

  U->>API: create Service (LoadBalancer)
  API-->>SC: watch event ADDED
  SC->>CL: CreateLoadBalancer(targets=node-IPs : nodePort)
  CL-->>LB: provision LB + listener + target group
  SC->>API: patch Service.status.loadBalancer.ingress = [external IP]
  API-->>U: visible in kubectl get svc

  Note over SC: keeps watching Nodes (AddedNode/RemovedNode events)
  SC->>CL: register/deregister targets on node lifecycle
```

The **service-controller** (lives in cloud-controller-manager) watches both Services and Nodes. When a node joins, it adds it to the LB target pool. When it leaves, removes it. `externalTrafficPolicy: Local` adds health checks at `:10256/healthz` so unhealthy / no-local-pod nodes are excluded.

### Context B: On-prem with MetalLB

No cloud-controller-manager. MetalLB is what closes the gap.

Two sub-modes:

#### B1. L2 mode (ARP / NDP)

```mermaid
flowchart LR
  Client[Client - same L2 broadcast domain]
  ClientArp[ARP for VIP 10.10.10.50]
  Router[Router]
  subgraph cluster [Cluster]
    speaker1[metallb-speaker on node1 - leader]
    speaker2[metallb-speaker on node2]
    speaker3[metallb-speaker on node3]
  end
  Client --> ClientArp
  ClientArp --> speaker1
  speaker1 -->|gratuitous ARP - I am 10.10.10.50| Client
  Client -->|TCP to 10.10.10.50| speaker1
  speaker1 --> kubeproxy[kube-proxy DNAT to pod]
```

- `metallb-speaker` DaemonSet runs on every node.
- Speakers do *leader election* per Service — one speaker "owns" the VIP at a time.
- The leader sends gratuitous ARP/NDP so the VIP MAC = leader node's MAC.
- All client traffic enters that one leader node, kube-proxy DNATs to whatever backend.
- On leader failure, election picks a new owner, sends gratuitous ARP, the L2 fabric re-learns within seconds.

Pros: no router config; works on flat L2.
Cons: no real load balancing (one node owns the VIP); failover takes seconds; only one VIP per service consumes one node's bandwidth.

#### B2. BGP mode

```mermaid
flowchart LR
  Client[Client]
  Router[ToR router / fabric]
  subgraph cluster [Cluster]
    speaker1[speaker - peers BGP]
    speaker2[speaker - peers BGP]
    speaker3[speaker - peers BGP]
  end
  speaker1 <--BGP--> Router
  speaker2 <--BGP--> Router
  speaker3 <--BGP--> Router
  Client --> Router
  Router -->|ECMP - hash 5-tuple| cluster
```

- Each speaker peers BGP with the data center router(s).
- Each speaker advertises the Service VIPs as `/32` next-hop = its own node IP.
- Router sees N equal-cost routes (ECMP) and hashes traffic by 5-tuple across all of them.
- True load balancing across nodes. No single bottleneck.

Configure with:

```yaml
apiVersion: metallb.io/v1beta1
kind: BGPPeer
spec:
  myASN: 64500
  peerASN: 64501
  peerAddress: 10.0.0.1
---
apiVersion: metallb.io/v1beta1
kind: BGPAdvertisement
spec:
  ipAddressPools: [my-pool]
```

Pros: real load balancing; failover sub-second; scales to many VIPs.
Cons: needs network team to peer; you must understand BGP.

### Context C: Hardware load balancer (F5, Citrix, AVI)

Common in big enterprises. The pattern: a **vendor controller** runs in-cluster, watches Services, and pushes config to the hardware via vendor API:

```mermaid
flowchart LR
  API[apiserver]
  Ctl[F5 / Citrix Ingress Controller]
  HW[F5 BIG-IP / Citrix ADC / Avi]
  Nodes[Nodes : nodePort]

  API --watch Services + EndpointSlices--> Ctl
  Ctl --vendor REST API--> HW
  HW --health checks--> Nodes
  Client --> HW --> Nodes
```

Node IPs come from `EndpointSlices` (or NodePort target list). The controller refreshes the LB whenever Endpoints change. Practically the same model as cloud — the LB lives outside K8s, a controller programs it.

### Context D: kube-vip in service-LB mode

`kube-vip` can do double duty: provide the apiserver VIP **and** implement Service `LoadBalancer` IPs (similar to MetalLB L2). Common on edge / single-binary setups.

---

## End-to-end: client outside cluster → pod (LoadBalancer + externalTrafficPolicy: Cluster)

```mermaid
sequenceDiagram
  participant C as External client
  participant LB as External LB (cloud/MetalLB/F5)
  participant N as Random node
  participant KP as kube-proxy iptables on N
  participant CT as conntrack on N
  participant P as Pod (might be on different node)

  C->>LB: TCP to lb-ip:443
  LB->>N: DNAT to nodeIP:nodePort
  N->>KP: PREROUTING -> KUBE-SERVICES
  KP->>KP: random pick of endpoint slice
  KP->>N: DNAT to podIP:targetPort
  KP->>N: SNAT (MASQ) source to nodeIP (so pod replies to N)
  CT-->>N: record translation
  N->>P: cross-node packet via CNI
  P-->>N: reply (if pod on another node)
  N-->>LB: reply, conntrack reverses SNAT and DNAT
  LB-->>C: reply
```

For `externalTrafficPolicy: Local`, the LB only sends to nodes whose `:10256` healthz says "I have local endpoints", and there's no SNAT — pod sees the client's real source IP.

---

## End-to-end: pod → ClusterIP Service

```mermaid
sequenceDiagram
  participant P1 as Pod A
  participant K as Pod A's kernel
  participant H as Host kernel (host netns)
  participant KP as kube-proxy iptables/ipvs
  participant P2 as Pod B (a backend)

  P1->>K: connect 10.96.0.50:80 (ClusterIP)
  K->>H: packet exits via veth
  H->>KP: PREROUTING -> KUBE-SERVICES match
  KP->>H: DNAT to 10.244.2.7:8080 (a chosen backend)
  H->>P2: forward via CNI to Pod B's node, into Pod B
  P2-->>H: reply src=10.244.2.7:8080
  H-->>KP: conntrack reverses DNAT -> reply src looks like 10.96.0.50:80
  H-->>K: into Pod A
  K-->>P1: socket sees reply from 10.96.0.50:80
```

With Cilium kubeProxyReplacement, the DNAT happens at `cgroup/connect4` BPF, before the packet ever leaves the socket layer — no conntrack entry is even created. That's where the latency win comes from.

---

## Source-IP preservation summary

| Path | Source IP seen by pod |
|------|----------------------|
| ClusterIP (in-cluster) | The originating pod's IP (no SNAT) |
| NodePort, ETP=Cluster | The node's IP (SNAT'd) |
| NodePort, ETP=Local | Real client IP (no SNAT, only nodes with local pods receive) |
| LoadBalancer, ETP=Cluster | Node IP |
| LoadBalancer, ETP=Local | Real client IP |
| Cloud LB with `proxy_protocol` | Real client IP via PROXY header (app must parse) |
| Cilium with DSR (Direct Server Return) | Real client IP, reply skips LB |

Knowing this matters when:
- Apps log "client IP" for audit (gets node IP otherwise).
- NetworkPolicy `from.ipBlock` rules want real client CIDRs.
- Cookie / sticky-IP load balancing.

---

## Healthz endpoint of kube-proxy

`:10256/healthz` returns `503` if kube-proxy hasn't synced yet, `200` once it has. External LBs hit this to decide whether to send Service traffic to a node. (Don't confuse with kubelet `:10248/healthz` — that's a different service.)

---

## Service mesh vs Service

A service mesh (Istio, Linkerd) sits **on top** of Kubernetes Services:
- Sidecar proxy (Envoy) intercepts traffic via iptables `REDIRECT`.
- mTLS, retries, circuit breakers, fine-grained traffic split.
- Doesn't replace Services; uses them as discovery.

Mentioned here only so you don't conflate it with kube-proxy. If asked, the mesh is a userspace proxy, kube-proxy is a kernel-level redirector.

---

## Cross-references

- kube-proxy modes mechanics: [04-worker-plane-internals.md](04-worker-plane-internals.md)
- Pod-to-pod packet path: [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md)
- DNS layer that resolves Service names to ClusterIPs: [09-dns-in-kubernetes.md](09-dns-in-kubernetes.md)
