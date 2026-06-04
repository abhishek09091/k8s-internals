# 07 — CNI Deep Dive

## What CNI actually is

The **Container Network Interface** is a tiny spec from the CNCF. Three things:

1. A directory of binaries: `/opt/cni/bin/`
2. A directory of JSON configs: `/etc/cni/net.d/`
3. A protocol: when a runtime needs to wire up a pod's network, it `exec`s a binary with environment variables and stdin JSON; the binary returns JSON with the assigned IP and routes.

That's it. CNI doesn't know about Kubernetes; Kubernetes uses CNI like a library.

### The contract

Inputs (env vars):
- `CNI_COMMAND` — `ADD`, `DEL`, `CHECK`, `VERSION`
- `CNI_CONTAINERID` — sandbox ID
- `CNI_NETNS` — path to the pod's netns (`/proc/<pid>/ns/net`)
- `CNI_IFNAME` — `eth0` (in the pod)
- `CNI_PATH` — `/opt/cni/bin`

Stdin: the network configuration JSON (from `/etc/cni/net.d/`).

Stdout (for `ADD`): the IPAM result — the IP, gateway, routes that got assigned.

Sample config (`/etc/cni/net.d/10-calico.conflist`):

```json
{
  "name": "k8s-pod-network",
  "cniVersion": "1.0.0",
  "plugins": [
    { "type": "calico", "ipam": { "type": "calico-ipam" }, "policy": { "type": "k8s" }, "kubernetes": { "kubeconfig": "/etc/cni/net.d/calico-kubeconfig" } },
    { "type": "portmap", "capabilities": { "portMappings": true } },
    { "type": "bandwidth", "capabilities": { "bandwidth": true } }
  ]
}
```

That `plugins` array is a **chain**. The runtime invokes them in order:

1. `calico` — creates veth, assigns IP, plumbs routes.
2. `portmap` — adds iptables DNAT for `hostPort`.
3. `bandwidth` — applies `tc` qdiscs for ingress/egress bandwidth limits.

### Sequence: pod start → CNI ADD

```mermaid
sequenceDiagram
  autonumber
  participant K as kubelet
  participant C as containerd CRI
  participant N as runc / netns
  participant P as CNI plugin
  participant I as IPAM

  K->>C: RunPodSandbox
  C->>N: create pause container with new netns
  C->>P: exec calico ADD (with stdin json + env)
  P->>I: allocate IP from pool
  I-->>P: 10.244.1.5
  P->>P: create veth, move one end to pod netns
  P->>P: configure 10.244.1.5/32 on eth0 in pod
  P->>P: install host route 10.244.1.5 dev caliXYZ
  P-->>C: { ip: 10.244.1.5, routes: ... }
  C-->>K: sandbox up with podIP
```

`DEL` is the reverse: release IP back to IPAM, remove veth, clean iptables.

### Common upstream plugins (`/opt/cni/bin/`)

- `bridge` — Linux bridge.
- `ptp` — point-to-point veth (no bridge).
- `host-local` — file-based IPAM under `/var/lib/cni/networks/`.
- `loopback` — sets up `lo` in the pod netns.
- `portmap` — `hostPort` support.
- `bandwidth` — bandwidth shaping via `tc`.
- `firewall` — adds default ACCEPT rules.
- `tuning` — sets sysctls inside the pod's netns.

The "real" CNI (Calico, Cilium) ships its own plugin binary that replaces `bridge`+`host-local`.

---

## Calico

The most common production CNI for on-prem.

### Components

| Component | Role | Runs as |
|-----------|------|---------|
| `calico-node` | Per-node agent: programs routes, iptables, runs BIRD | DaemonSet (one pod per node) |
| `calico-kube-controllers` | Cluster-level controllers: workload endpoints, IP pools, GC | Deployment |
| `calico-typha` | Watch fanout proxy (optional but essential at scale) | Deployment, 2-3 replicas |
| `calicoctl` | CLI | binary |

Inside `calico-node` (one pod, multiple containers/processes):

- **Felix** — the actual datapath programmer. Watches Calico CRDs (`WorkloadEndpoint`, `Profile`, `IPPool`, `NetworkPolicy`) and writes iptables / ipsets, or programs eBPF if eBPF dataplane is enabled.
- **BIRD** — the BGP daemon. Peers with other nodes (and optionally external routers) and announces this node's local pod IPs.
- **confd** — generates BIRD config from etcd / kube-apiserver state.

### Typha

Without Typha, every `calico-node` watches the apiserver. With 1000 nodes, that's 1000 watch streams — apiserver melts.

Typha is a **watch-cache + multiplexer**: a few Typha pods watch the apiserver (low fanout to apiserver), and each `calico-node` connects to a Typha (low fanout from apiserver). Recommended for clusters > ~50 nodes.

### Datapath modes

Calico has two datapath flavors:

#### iptables datapath (default)

- Routed mode (no bridge): each pod has a `/32` host route on the node.
- Felix programs:
  - iptables `filter` chains for NetworkPolicy (`cali-fw-*`, `cali-tw-*`, `cali-fh-*`, `cali-th-*`).
  - iptables `nat` for SNAT outbound.
  - ipset for label sets (efficient set membership).

#### eBPF datapath

- Replaces kube-proxy iptables.
- Pod-to-pod and Service traffic handled by BPF programs at `tc` and `cgroup` hooks.
- Faster, lower latency, better at scale; trades off some debuggability.

### Encapsulation modes (for cross-node)

Set per `IPPool`:

- `BGP` (no encap) — `ipipMode: Never`, `vxlanMode: Never`, peer with external routers or use full mesh / route reflectors.
- `IPIP` — IP-in-IP encap. Default in many installs because it works without network team coordination. `ipipMode: Always` or `CrossSubnet`.
- `VXLAN` — UDP/4789 encap. Good when IPIP is blocked (e.g. cloud provider firewalls).
- `WireGuard` — encrypted, set with `wireguardEnabled: true`.

### IPAM

Calico has three pool concepts:

- `IPPool` — a CIDR (e.g. `10.244.0.0/16`).
- `BlockSize` — chunk allocated to a node when it has pods (default `/26`). Blocks can be borrowed by other nodes if a pool is shared and one node uses up its blocks.
- Pools can be **per-namespace** (annotate the namespace) or per-pod (annotate the pod).

This is much more flexible than the kube-controller-manager's per-node `/24`.

### Calico NetworkPolicy

Calico supports both standard `networking.k8s.io/v1.NetworkPolicy` and its own richer `crd.projectcalico.org/v1.GlobalNetworkPolicy` (cluster-wide, ordered, with `Allow/Deny/Pass/Log`).

`Pass` is special: it lets you write hierarchical tiers (e.g. "platform tier passes through to app tier").

### Calico BGP topologies

```mermaid
flowchart LR
  subgraph mesh [Full mesh]
    n1 --- n2
    n1 --- n3
    n2 --- n3
  end
```

Full mesh is fine up to ~100 nodes. Beyond that, BGP sessions explode quadratically; use **route reflectors**:

```mermaid
flowchart LR
  RR1[Route Reflector 1]
  RR2[Route Reflector 2]
  N1 --- RR1
  N2 --- RR1
  N3 --- RR1
  N1 --- RR2
  N2 --- RR2
  N3 --- RR2
```

Or peer all nodes with the **ToR switches** (preferred at large scale: the data center already has BGP, just add nodes as iBGP peers).

---

## Cilium

The eBPF-native CNI. Picks up where Calico's eBPF mode does, but designed eBPF-first from day 1.

### Components

| Component | Role |
|-----------|------|
| `cilium-agent` | Per-node DaemonSet. Loads BPF programs, manages local state. |
| `cilium-operator` | Cluster-level. IPAM coordination, identity garbage collection, image GC. |
| `hubble-relay` + `hubble-ui` | Observability — flow logs, service maps. |
| `cilium-cli` | CLI. |
| `etcd-operator` (legacy) / kvstore | For ClusterMesh, Cilium can use external KV. Optional. |

### eBPF datapath highlights

- **Identity-based policy**: every endpoint gets a *security identity* derived from labels. Policy is enforced against identities, not IPs. So pod IP changes don't churn rules.
- **kube-proxy replacement**: socket-LB at `cgroup/connect4` rewrites destination IP at connect-time. Plus per-node BPF maps for Service backends.
- **Bandwidth manager**: `EDT` (Earliest Departure Time) qdisc replacement — better than `tc htb` for pod bandwidth limits.
- **Host firewall**: protect node IPs themselves with policy.
- **BPF host routing** (no veth bridging) — faster pod-to-host path.

### Networking modes

- **Tunnel** (VXLAN or Geneve) — works anywhere, default.
- **Native routing** — `tunnel: disabled`, `autoDirectNodeRoutes: true`. Each node's pod CIDR routed via the node's IP. Requires L3 connectivity.
- **AWS ENI / Azure IPAM** — pods use real cloud IPs (similar to AWS VPC CNI).

### Hubble

L3/L4/L7 observability for free, in-line. Flow logs without manual instrumentation. `hubble observe --pod=foo`.

### ClusterMesh

Cilium-specific feature: federate Services across clusters. Pods in cluster A can reach Services in cluster B by name, transparent encryption between them.

### Pros / cons of Cilium

Pros:
- Best-in-class scale and latency.
- Identity-based policy is operationally cleaner.
- L7 (HTTP method, gRPC) policies — Calico doesn't have these built-in.
- Hubble observability is invaluable.

Cons:
- Steeper learning curve; eBPF is "magic" until you've debugged it.
- Older kernels (RHEL 8, kernel 4.18) miss some features.
- Bigger image, more memory per agent than Calico.

---

## Flannel

The minimal, "just make pods reach each other" CNI.

- VXLAN by default. UDP backend, host-gw backend (only if all nodes share an L2).
- IPAM: `host-local`, fed from the kube-controller-manager's per-node `/24`.
- **No NetworkPolicy**.
- One DaemonSet (`flanneld`), simple config in a ConfigMap (`net-conf.json`).

When to pick: tiny clusters, learning labs, when you'll add a separate policy enforcer (Calico `NetworkPolicy` only mode — "Canal").

---

## Weave Net

- Mesh VXLAN, peer-discovers other nodes.
- Has its own DNS server (rare these days).
- NetworkPolicy support via npc.
- Has fallen out of fashion since Weaveworks shut down; community fork exists. Avoid for greenfield.

---

## Multus

Not a primary CNI — a **meta-plugin**. Lets pods have **multiple network interfaces** (each from a different CNI).

```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: macvlan-conf,sriov-conf
```

Common in telco / NFV: one interface for the management / Service network (Calico), additional interfaces for user-plane traffic (SR-IOV VFs at line rate).

Multus delegates to a **default** CNI and to additional **NetworkAttachmentDefinitions**.

---

## Choosing a CNI

| You want... | Pick |
|-------------|------|
| Default safe choice for on-prem | Calico (BGP if your network team plays ball, else VXLAN) |
| Best perf, eBPF, observability | Cilium |
| Tiny lab / learning | Flannel |
| Multiple interfaces per pod | Multus + chosen default |
| Full mesh, encryption | Cilium WireGuard or Calico WireGuard |
| Air-gapped / paranoid simplicity | Calico VXLAN |
| Already running OpenShift | OVN-Kubernetes (the OpenShift default) |
| Equinix/Triton/SmartOS | Look at Romana, Kube-OVN |

Mental model: in 2025+, the realistic choices for new clusters are **Calico** or **Cilium**. The others are special-case.

---

## How CNIs interact with kube-proxy / Services

CNI's job ends at pod IPs. *kube-proxy* programs Service rules. They are layered:

```
Pod traffic → CNI plumbing → host kernel → (optionally kube-proxy DNAT for Service IPs) → wire
```

Exception: with **Cilium kubeProxyReplacement**, both layers are eBPF programs in cilium-agent. Calico's eBPF dataplane similarly absorbs kube-proxy.

When you uninstall kube-proxy (`kubectl delete ds -n kube-system kube-proxy`), only Cilium / Calico-eBPF will keep services working. With iptables-mode CNIs, you've broken the cluster.

---

## Verifying CNI is healthy

```bash
# Plugin binaries present?
ls /opt/cni/bin/
# Plugin config valid?
cat /etc/cni/net.d/*.conflist | jq .

# Pod's eth0 is wired up?
kubectl exec -it mypod -- ip a
kubectl exec -it mypod -- ip r

# Host side
ip a | grep -E 'cali|cilium|flannel'
ip r | grep 10.244

# Calico-specific
calicoctl node status
calicoctl get ippools -o wide

# Cilium-specific
cilium status
cilium connectivity test
```

---

## Cross-references

- The Linux primitives CNIs use: [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md)
- How kube-proxy and Services layer on top: [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
- NetworkPolicy enforcement context: [11-operators-crds-controllers.md](11-operators-crds-controllers.md) (admission, CRDs)
