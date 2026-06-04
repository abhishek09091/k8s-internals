# 06 — Pod-to-Pod Networking

The Kubernetes networking model is famously simple to *state* and surprisingly involved to *implement*. This chapter does the implementation.

## The 3 rules

Kubernetes assumes a flat L3 network where:

1. Every pod has its own IP.
2. **Pods can reach each other directly, without NAT.**
3. **Nodes can reach pods directly, without NAT.**

These rules are the *contract*. The CNI plugin's job is to make them true on whatever underlay you have.

The contract has implications that are easy to miss:

- Pod IPs are routable across nodes — somehow.
- A pod's source IP, when reaching another pod, is its own pod IP, not its node's IP.
- Service IPs (ClusterIP) are NAT'd; pod IPs are not. This is the big asymmetry.

---

## The Linux primitives we'll use

### Network namespace (`netns`)

A network namespace is a private copy of the kernel's networking stack: interfaces, routing tables, iptables, conntrack table, ARP cache, etc.

Each pod has its own netns, held alive by the **pause container**.

Inside a pod's netns you'll see:

```
$ ip addr
1: lo: <LOOPBACK,UP> ...
3: eth0@if42: <BROADCAST,MULTICAST,UP> mtu 1450 ...
   inet 10.244.1.5/32 scope global eth0
```

`eth0@if42` means "I'm `eth0` here, and my peer is interface index 42 in another netns".

### veth pair

A virtual ethernet cable. Two interfaces tied together — packets sent on one come out the other. One end goes in the pod's netns (`eth0`), the other end stays in the host netns (`cali123abc` or `vethXYZ`).

```mermaid
flowchart LR
  subgraph pod [pod netns]
    eth0
  end
  subgraph host [host netns]
    veth1[vethXYZ]
    bridge[(cni0 / bridge)]
    ens192
  end
  eth0 <--veth pair--> veth1
  veth1 --- bridge
  bridge --- ens192
```

### Linux bridge or routed mode

Two common designs for getting pod traffic to/from the wire:

- **Bridged** — host has a Linux bridge (`cni0`, `cbr0`, `docker0`-like). All host-end veths are slaved to it. Traffic between pods on the same host is L2 switched on this bridge. Traffic to other hosts goes via the host's default route.
- **Routed (no bridge)** — Calico does this. Each pod has a `/32` host route on the host: `10.244.1.5 dev cali123abc`. Pod-to-pod on the same host goes through the host's routing table (not L2). More overhead but cleaner.

### Routing tables

`ip route show` on a node tells you everything:

```
default via 10.0.0.1 dev ens192
10.0.0.0/24 dev ens192  proto kernel  scope link  src 10.0.0.11
10.244.1.0/24 dev cni0   proto kernel  scope link  src 10.244.1.1   # local pod CIDR
10.244.2.0/24 via 10.0.0.12 dev ens192                              # remote node 2's pod CIDR
10.244.3.0/24 via 10.0.0.13 dev ens192                              # remote node 3's
```

That last block is the magic: each node has routes to every other node's pod CIDR. *How those routes get there* is the difference between CNIs (BGP, an overlay header, eBPF host-routing).

---

## Same-node pod-to-pod (the easy case)

```mermaid
flowchart LR
  subgraph node1 [Node 1]
    subgraph podA [Pod A - 10.244.1.5]
      neta[eth0]
    end
    subgraph podB [Pod B - 10.244.1.7]
      netb[eth0]
    end
    bridge[cni0 bridge / Calico host-routing]
    veth1
    veth2
    neta <--veth--> veth1
    netb <--veth--> veth2
    veth1 --- bridge
    veth2 --- bridge
  end
```

Path of a packet from A to B:

1. App in pod A writes to a TCP socket bound to `10.244.1.7:80`.
2. Pod A's kernel: route lookup on `10.244.1.7` → matches `10.244.1.0/24 dev eth0`.
3. ARP for `10.244.1.7` on the bridge / host → host responds (proxy ARP for routed mode, or normal ARP for bridge mode).
4. Frame goes out `eth0` → through the veth → onto the bridge / host.
5. Bridge / host forwards into pod B's veth → eth0 in pod B's netns.

Latency: a few microseconds. No encap, no NAT.

---

## Cross-node pod-to-pod (the interesting case)

Two strategies. Pick one.

### Strategy A: encapsulation (overlay) — VXLAN, IPIP, Geneve

Pretend pod traffic is just user data, wrap it in a UDP/IP packet between nodes.

```mermaid
flowchart LR
  subgraph nodeX [Node X 10.0.0.11]
    podA[Pod A 10.244.1.5]
    vxlanX[vxlan.calico/flannel.1]
    nicX[eth0 / ens192]
    podA --> vxlanX --> nicX
  end
  subgraph nodeY [Node Y 10.0.0.12]
    podB[Pod B 10.244.2.7]
    vxlanY[vxlan.calico/flannel.1]
    nicY[eth0 / ens192]
    nicY --> vxlanY --> podB
  end
  nicX -.UDP/4789.-> nicY
```

Packet on the wire:

```
[Outer Eth | Outer IP src=10.0.0.11 dst=10.0.0.12 | UDP dst=4789 | VXLAN VNI | Inner Eth | Inner IP src=10.244.1.5 dst=10.244.2.7 | TCP/HTTP ...]
```

- **VXLAN** (UDP 4789) — most common. Frame-in-frame.
- **Geneve** (UDP 6081) — VXLAN's successor, supports TLVs (used by OVN, some Cilium configs).
- **IPIP** (protocol 4) — pure IP-in-IP, no UDP. Less compatible with stateful firewalls.
- **WireGuard** — also encrypts. Used by Cilium's encryption mode.

Routing between nodes is just the underlay routing — L3 from any node to any node, no special config. The overlay handles pod IPs.

Cost: ~50 bytes header overhead per packet (VXLAN); set pod MTU 50 below your underlay MTU (typical: 1500 → 1450).

Pros:
- Works on any underlay (cloud, on-prem, mixed).
- No coordination with the network team.

Cons:
- Encap overhead (CPU + bandwidth).
- Harder to inspect; firewalls see opaque UDP.

### Strategy B: native routing — BGP

If your network is L3 (most modern data centers are leaf-spine fabrics), let the nodes **advertise their pod CIDRs to the routers via BGP**.

```mermaid
flowchart LR
  subgraph nodeX [Node X 10.0.0.11 advertises 10.244.1.0/24]
    podA[Pod A 10.244.1.5]
    bgpX[Calico BIRD]
  end
  subgraph nodeY [Node Y 10.0.0.12 advertises 10.244.2.0/24]
    podB[Pod B 10.244.2.7]
  end
  router[ToR router or fabric]
  bgpX <--BGP--> router
  router --routes 10.244.x.0/24 to right node--> nodeY
  nodeX --packet 10.244.2.7 via gateway--> router --> nodeY
```

The packet on the wire is the *original* packet — no encap. The fabric routes pod IPs natively.

Pros:
- Zero encap overhead.
- Network team sees the same protocol they always see (BGP) and can apply ACLs to pod CIDRs.

Cons:
- Need network team buy-in (peering on each ToR).
- Doesn't cross L3 boundaries to the public internet (you'll still SNAT for egress).

This is **Calico in BGP mode** and **Cilium with native routing**.

### Hybrid: BGP for in-rack, encap for cross-rack

`Calico` supports `crossSubnet` — encapsulate only when source and dest aren't in the same L2 subnet. Best of both worlds.

---

## Per-node pod CIDR allocation (IPAM)

Where do pod IPs come from?

Three flavors:

1. **kube-controller-manager IPAM** — when you pass `--allocate-node-cidrs --cluster-cidr=10.244.0.0/16 --node-cidr-mask-size=24`, the controller-manager assigns each node a `/24` (`spec.podCIDR`). The CNI reads this and uses it.
2. **CNI-native IPAM** — Calico, Cilium have their own IPAM (more flexible: per-pool, per-namespace, per-node).
3. **External IPAM** — Multus, AWS VPC CNI (uses real ENIs/secondary IPs from VPC).

Each pod IP is allocated when the CNI's `ADD` runs at sandbox creation, released on `DEL`.

### Why /24 per node?

A `/24` gives 254 pod IPs per node. Default kubelet `--max-pods=110`, so this is comfortable. If you want >250 pods per node, change the mask (`--node-cidr-mask-size=23` for /23 = 510 pods).

### What if pods need real routable IPs?

Calico can use **ServiceLB** addresses, or you run a CNI that assigns IPs from your real network (e.g. SR-IOV with PF/VF, AWS VPC CNI, Cilium with L3-routed BGP). On-prem with full BGP, the pod IPs *are* routable across the fabric — that's the point.

---

## Pod ↔ external internet

Pods talking *outbound* to the internet:

1. Pod sends packet src=10.244.1.5 dst=8.8.8.8.
2. Hits node's host netns via veth.
3. Host iptables `POSTROUTING` rule MASQUERADES (SNATs) src to the host's external IP if the destination isn't in `clusterCIDR`.
4. Packet leaves with src=10.0.0.11.
5. Reply comes back, conntrack reverses the SNAT, packet goes back into the pod.

This MASQUERADE rule is installed by kube-proxy or the CNI. If you remove it, pods can't reach the internet (unless your network knows how to route pod IPs via NAT gateways).

Inbound from the internet → pods is via Service `LoadBalancer` or `Ingress`, covered in [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md).

---

## Network namespaces in practice

You can poke inside a pod's netns from the host:

```bash
# find the container's PID
crictl ps                                  # list containers
crictl inspect <id> | jq '.info.pid'

# enter its netns
sudo nsenter -t <pid> -n ip addr
sudo nsenter -t <pid> -n ss -tnlp
sudo nsenter -t <pid> -n tcpdump -i eth0 -nn

# alternative: list netns by file
ls -la /proc/<pid>/ns/net
```

Useful when DNS isn't working or you suspect a CNI/iptables bug.

---

## eBPF datapath (Cilium)

When using Cilium with `kubeProxyReplacement=true`, the path looks different:

```mermaid
flowchart LR
  Pod[Pod] --> Sock[socket]
  Sock -->|cgroup connect bpf| Lookup[Cilium service map<br/>O(1) hash]
  Lookup --> Choose[Pick backend pod IP]
  Choose --> Out[lxcXXX bpf tc ingress/egress]
  Out --> Net[Network]
```

eBPF programs hook on:

- `cgroup/connect4`/`connect6` — when a pod calls `connect()`, eBPF rewrites the destination from ServiceIP to a backend pod IP at the *socket* level. Saves a DNAT step.
- `tc` ingress/egress on the pod's veth — for policy enforcement, encap/decap, host firewall.
- `socket-LB` for outbound services.

No iptables, no conntrack pressure for east-west traffic. This matters at scale: iptables-mode kube-proxy hits real wall-clock issues at ~5k Services with frequent updates.

Detail in [07-cni-deep-dive.md](07-cni-deep-dive.md) → Cilium.

---

## NetworkPolicy enforcement

The `NetworkPolicy` resource is *only a contract*; the CNI is what enforces it. If your CNI doesn't support NetworkPolicy (e.g. plain Flannel), `NetworkPolicy` objects are silently ignored.

How CNIs enforce it:

- **Calico** — Felix programs iptables (or eBPF) chains that drop packets not matching allowed flows. Two implementations: iptables backend, or Calico's eBPF dataplane.
- **Cilium** — eBPF programs check identity labels (not IPs!) against policy maps.
- **Weave** — iptables.

Anti-pattern: NetworkPolicies use IP CIDRs but pods are mortal — IPs change. Cilium's identity model (label-based) is much more aligned with how K8s thinks.

---

## End-to-end packet path (cross-node, VXLAN, no policy)

```mermaid
sequenceDiagram
  autonumber
  participant A as Pod A (nodeX)<br/>10.244.1.5
  participant netnsA as nodeX kernel netns
  participant nicX as nodeX eth0<br/>10.0.0.11
  participant nicY as nodeY eth0<br/>10.0.0.12
  participant netnsY as nodeY kernel netns
  participant B as Pod B (nodeY)<br/>10.244.2.7

  A->>A: socket connect 10.244.2.7:80
  A->>netnsA: packet via veth
  netnsA->>netnsA: route lookup -> 10.244.2.0/24 via vxlan.0
  netnsA->>nicX: encap VXLAN VNI=1 outer src=10.0.0.11 dst=10.0.0.12 udp/4789
  nicX-->>nicY: UDP/4789 across underlay
  nicY->>netnsY: decap VXLAN
  netnsY->>netnsY: route lookup 10.244.2.7 dev caliXYZ
  netnsY->>B: packet via veth
  B->>B: socket accept
```

For BGP (no encap), steps 4 and 7 disappear — packet goes out as-is, fabric routes it.

---

## Cross-references

- CNI plugin specifics (Calico, Cilium, Flannel): [07-cni-deep-dive.md](07-cni-deep-dive.md)
- Service-IP path (separate from pod-IP path): [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
- DNS resolution sits *on top* of this layer: [09-dns-in-kubernetes.md](09-dns-in-kubernetes.md)
