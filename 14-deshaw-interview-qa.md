# 14 - DEShaw Interview Q and A

This chapter is structured per question. For each:

- Question paraphrased
- What they wanted to hear
- 60-second crisp answer
- Likely follow-ups
- Common gotchas

The questions cover the round you described, plus likely follow-ups senior interviewers in this niche ask.

---

## Q1. How would you set up a Kubernetes cluster on-prem from scratch?

**What they wanted to hear**: an end-to-end mental model of bare-metal K8s, not a tutorial. Layers: hardware/network plan, OS prep, container runtime, kubeadm, HA, add-ons.

**60-second answer**: I would lay out 3 control plane nodes and 3+ workers, all NTP-synced with chrony and on static IPs. On every node I disable swap, load `br_netfilter` and `overlay` kernel modules, set sysctls (`bridge-nf-call-iptables=1`, `ip_forward=1`, raise `nf_conntrack_max` and inotify limits), and run on cgroup v2. I install containerd with `SystemdCgroup=true` and `runc`, then kubelet/kubeadm/kubectl pinned to the same minor. For the apiserver VIP I use kube-vip (or keepalived+haproxy) on the CP nodes. `kubeadm init --control-plane-endpoint=<VIP>:6443 --upload-certs` on the first CP creates `/etc/kubernetes/pki` and writes the static-pod manifests for etcd, apiserver, controller-manager, scheduler. The other CPs join with `--control-plane`, workers with regular `kubeadm join`. I install Calico (or Cilium) for CNI, MetalLB for `LoadBalancer` IPs, CoreDNS comes default, plus metrics-server, an ingress controller, and a CSI storage driver.

**Likely follow-ups**:
- Why odd number of CP nodes? -> etcd raft quorum: with 3 you tolerate 1 failure, with 5 you tolerate 2; even counts give the same fault tolerance as one less odd while doubling write latency.
- What does `kubeadm init` actually do? -> preflight checks, generates the cert tree under `/etc/kubernetes/pki/`, writes kubeconfigs, drops static-pod manifests in `/etc/kubernetes/manifests/`, kubelet starts them, taints CP nodes with `node-role.kubernetes.io/control-plane:NoSchedule`, deploys kube-proxy + CoreDNS.
- Stacked vs external etcd? -> stacked: etcd runs on the CP nodes as static pods (kubeadm default, simpler). External: dedicated etcd cluster (better blast-radius, more ops).
- Why is `SystemdCgroup` so critical? -> kubelet's cgroup driver must match containerd's. With systemd as PID 1, both must use the systemd driver, otherwise both fight over `/sys/fs/cgroup` and pods fail to start.

**Gotchas**: forgetting to open `6443, 2379-2380, 10250, 30000-32767`. Forgetting to renew the 1-year default certs. Not setting `--node-ip` when nodes have multiple NICs - apiserver picks the wrong address and `kubectl logs/exec` break.

See [02-on-prem-setup.md](02-on-prem-setup.md) and [03-control-plane-internals.md](03-control-plane-internals.md).

---

## Q2. How is a cluster created when a customer requests one?

**What they wanted to hear**: Cluster API (CAPI) and/or hosted control planes - not "I run kubeadm by hand 200 times".

**60-second answer**: At small scale, scripted kubeadm via Ansible or Terraform is fine. Beyond ~10 clusters you want declarative provisioning. The modern answer is **Cluster API** running in a management cluster: customers (or a UI on top) apply a `Cluster` CRD plus `KubeadmControlPlane` and `MachineDeployment`. CAPI controllers reconcile these into real machines via an infrastructure provider - vSphere (CAPV), OpenStack (CAPO), AWS (CAPA), or for bare metal Metal3 with Ironic doing PXE+IPMI provisioning. The bootstrap provider (CABPK) renders cloud-init that calls `kubeadm init`/`join` with a generated token. CNI and other add-ons are installed through `ClusterResourceSet`. The kubeconfig is dropped into a Secret in the management cluster, which the customer pulls. For SaaS-style fast provisioning you use **hosted control planes** (Kamaji, HyperShift, vCluster) - the control plane runs as pods inside the management cluster, so there is no VM provisioning for the CP, only for workers, and a new cluster comes up in seconds.

**Likely follow-ups**:
- Trade-offs of hosted CP vs dedicated CP? -> hosted: fast, cheap, packs density, but the hub cluster is a SPOF and shared etcd has noisy-neighbor risk. Dedicated: slow to provision, expensive, but blast-radius isolation.
- What's a `ClusterResourceSet`? -> a CAPI CRD that applies a set of manifests to every matching workload cluster - your "addons bundle" (CNI, MetalLB, monitoring stack).
- How does a brand-new bare-metal node get bootstrapped? -> Metal3 BareMetalHost CRD + Ironic. Power on via IPMI, PXE-boot, deploy OS image, run cloud-init, kubeadm join.
- How is the customer kubeconfig delivered? -> Secret named `<cluster>-kubeconfig` in the management cluster; UI fetches and shows it.

**Gotchas**: handing out tokens with long TTLs. Sharing a CA across clusters (don't). Letting customers reach the management cluster directly (don't).

See [05-cluster-provisioning-for-customers.md](05-cluster-provisioning-for-customers.md).

---

## Q3. How is the control plane created with all components?

**What they wanted to hear**: the static-pod bootstrap chain. The control plane is *itself* a workload running on its own kubelet.

**60-second answer**: kubelet is the only thing that needs to start as a real systemd unit. After `kubeadm init` writes static-pod manifests to `/etc/kubernetes/manifests/`, the kubelet picks them up directly (no apiserver involved yet) and runs them as ordinary pods. The etcd manifest comes up first; once etcd is available, the apiserver static pod becomes ready - it talks to etcd via mTLS gRPC. Once the apiserver is up, controller-manager and scheduler join, both authenticated with their kubeconfigs and electing leaders via `Lease` objects in `kube-system`. kubelet then registers a Node object and starts publishing mirror pods for the static control-plane components. CoreDNS and kube-proxy come up as regular Deployments/DaemonSets after a CNI is installed. The whole thing is a beautiful chicken-and-egg: K8s bootstraps itself by running its own control plane on its own kubelet.

**Likely follow-ups**:
- What's a static pod? -> a pod whose manifest lives on disk and is run directly by kubelet without going through the apiserver. Kubelet creates a read-only "mirror pod" in the apiserver for visibility once it's up.
- What if I `kubectl edit pod kube-apiserver-cp1`? -> nothing real changes. Edit the file in `/etc/kubernetes/manifests/`; kubelet reconciles within a second.
- Walk me through the cert tree -> `ca.crt` is the cluster root. From it: `apiserver.crt` (server), `apiserver-kubelet-client.crt` (apiserver acting as client when calling kubelet `:10250`). Separate `etcd/ca.crt` tree. Separate `front-proxy-ca` for the aggregation layer. `sa.key/sa.pub` is RSA keypair (not a cert) for signing ServiceAccount JWTs.
- How does the apiserver authenticate to etcd? -> mTLS with `apiserver-etcd-client.crt`, signed by the etcd CA.

**Gotchas**: people forget that the static-pod approach is what makes upgrades safe (you swap one manifest at a time, kubelet brings up the new pod, old one stops). And that mirror pods can't be edited live - this confuses everyone the first time.

See [03-control-plane-internals.md](03-control-plane-internals.md).

---

## Q4. How does a client interact with the cluster?

**What they wanted to hear**: kubectl flow, kubeconfig, auth methods, watch streams - and the fact that the apiserver is the *only* externally-reachable component.

**60-second answer**: Clients talk HTTPS/HTTP2 to the apiserver on `:6443`. Authentication is a chain: X.509 client cert (what `admin.conf` gives you), ServiceAccount JWT (in pods), bearer tokens, OIDC for human SSO, or webhook authn. After authn the apiserver runs RBAC authorization, then admission (mutating webhooks, schema validation, validating webhooks), then writes to etcd. `kubectl apply` is either client-side (3-way merge using last-applied annotation) or server-side apply with field managers. Long-running operations - `watch`, `exec`, `port-forward`, `logs` - use a single HTTP/2 stream upgraded to WebSocket or SPDY. For exec/logs the apiserver re-dials the target node's kubelet on `:10250` and proxies streams over CRI to containerd's `runc exec`. In-cluster pods reach the apiserver via the `kubernetes.default.svc` Service (ClusterIP `10.96.0.1`), authenticated with a projected ServiceAccount token.

**Likely follow-ups**:
- What's server-side apply? -> the apiserver tracks "field managers" per field. Each manager owns a set of fields; conflicts surface as 409 unless you `--force-conflicts`. Avoids your operator and a human edit racing each other.
- Walk through a watch -> client does `LIST` to get a snapshot and a starting `resourceVersion`, then `WATCH ?resourceVersion=N` opens a long-lived HTTP/2 stream. Server emits `ADDED/MODIFIED/DELETED/BOOKMARK` events. On `410 Gone` (RV out of compaction window), client re-LISTs.
- How does `kubectl exec` actually work? -> kubectl HTTPS to apiserver `.../exec`, upgrades to WebSocket. Apiserver dials kubelet `:10250` with `apiserver-kubelet-client.crt`, kubelet calls CRI `Exec` on containerd, containerd calls `runc exec` to enter the container's namespaces.
- What's APF? -> API Priority and Fairness. Replaces `--max-requests-inflight`. FlowSchemas route requests to PriorityLevelConfigurations with concurrency shares, so a buggy informer can't starve `system:nodes`.

**Gotchas**: assuming kubectl is "thick" - it's mostly a thin REST client over generated API types. Forgetting that the watch cache means stale-by-default reads (`?resourceVersion=0`).

See [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md) and [01-architecture-overview.md](01-architecture-overview.md).

---

## Q5. How does the admin interact with the cluster?

**What they wanted to hear**: RBAC, audit, certs, etcd backup/restore, upgrades, drain - the day-2 vocabulary.

**60-second answer**: Admins use the same apiserver but with broader RBAC. They write `Role`/`ClusterRole` + `RoleBinding`/`ClusterRoleBinding` to grant least-privilege access; `cluster-admin` is reserved for break-glass. They configure audit policy (`audit.k8s.io/v1`) so every write hits a SIEM. They renew kubeadm-issued certs annually (`kubeadm certs renew all`) - or extend validity at init time. They schedule etcd snapshots (`etcdctl snapshot save`) off-cluster and rehearse restores. They drive minor-version upgrades sequentially: apiserver first, then controllers/scheduler, then kubelets node-by-node with `kubectl drain` (which respects PDBs). `kubectl debug node/<n>` gives a privileged shell on a node when SSH is locked down.

**Likely follow-ups**:
- What does `kubectl drain` do internally? -> taints the node `unschedulable:NoSchedule`, then calls the eviction API for each pod (`/eviction`). Eviction respects PDBs - apiserver returns 429 until enough pods are healthy.
- Walk me through an etcd restore. -> stop apiservers (move static pod manifests aside), `etcdctl snapshot restore` to a new data dir, point the etcd manifest at it, start one member, then add the others via `etcdctl member add`.
- What's the version-skew policy? -> kubelet/kube-proxy can be up to 3 minors behind apiserver. controller-manager/scheduler 1 behind. kubectl ±1. Can't skip minors when upgrading apiserver.
- What is leader election? -> controller-manager and scheduler (and operators) acquire a `Lease` object in `kube-system`. Only the holder reconciles. On failure another pod takes over within `LeaseDuration - RenewDeadline`.

**Gotchas**: forgetting that audit logs are not on by default. Treating `cluster-admin` as the default for ServiceAccounts. Not testing the restore.

See [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md).

---

## Q6. systemctl / systemd commands you'd use to operate K8s

**What they wanted to hear**: kubelet and containerd are the only systemd units; everything else is a pod. journalctl is your friend.

**60-second answer**: On any node, two units matter: `kubelet.service` and `containerd.service`. `systemctl status kubelet` tells you if the agent is alive; `journalctl -u kubelet -f` is where 90% of node debugging happens. The kubelet config sits in `/var/lib/kubelet/config.yaml` plus a kubeadm drop-in at `/etc/systemd/system/kubelet.service.d/10-kubeadm.conf`. After editing units, `systemctl daemon-reload` is mandatory before `systemctl restart kubelet`. For runtime issues I'd hit `crictl ps`, `crictl logs`, `crictl inspect` against containerd's socket. On the control plane, the components are static pods, not systemd units - you debug them via `crictl ps | grep apiserver`, `crictl logs <id>`, or `kubectl logs -n kube-system kube-apiserver-<node>` once the apiserver is up. `systemd-cgls` and `systemd-cgtop` show the cgroup tree for resource debugging.

**Likely follow-ups**:
- How does kubelet get its config? -> drop-in unit + `--config=/var/lib/kubelet/config.yaml` + the env-file `/var/lib/kubelet/kubeadm-flags.env`.
- How do you change kubelet args safely? -> edit the drop-in, `daemon-reload`, `restart`. Or for cluster-wide changes use `KubeletConfiguration` via `kubeadm upgrade node phase kubelet-config`.
- Why is `daemon-reload` needed? -> systemd reads units once at parse time and caches them. Without reload it serves stale unit content.
- What about the apiserver? Is there an apiserver.service? -> No. It's a static pod. Restart by editing or `mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp` and back.

See [02-on-prem-setup.md](02-on-prem-setup.md) and [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md).

---

## Q7. How does Kubernetes use cgroups?

**What they wanted to hear**: kubelet sets cgroups via the systemd driver; QoS class maps to cgroup limits; OOM and eviction are different.

**60-second answer**: Each pod gets a parent cgroup, each container its own child. kubelet uses the **systemd cgroup driver** (must match containerd's `SystemdCgroup=true`). On cgroup v2: `requests.cpu` becomes `cpu.weight`, `limits.cpu` becomes `cpu.max` (CFS bandwidth - "this much quota per 100ms period"), `limits.memory` becomes `memory.max`. Pods are classified into QoS: **Guaranteed** (`requests==limits` for both CPU and memory) get OOM score adjust -997; **Burstable** get an intermediate score; **BestEffort** (no requests/limits) get +1000 - kernel kills them first. The kubelet's eviction manager watches `memory.available`, `nodefs.available`, `imagefs.available` and proactively evicts in QoS order *before* the kernel OOMs anyone, setting `MemoryPressure`/`DiskPressure` Node conditions and adding taints so the scheduler stops sending more pods. `systemReserved` and `kubeReserved` carve off resources for kernel/system daemons + kubelet/runtime, so pods can't starve them.

**Likely follow-ups**:
- What's CFS throttling? -> CPU bandwidth controller: each 100ms period, container gets `quota` CPU-time, then sleeps. Bursty workloads (JVM GC) get throttled even when their average is low. Mitigations: set requests but no limits, or set limits high enough to absorb bursts, or pin CPUs with CPUManager static policy.
- What's the OOM flow? -> exceeding `memory.max` triggers cgroup OOM killer; picks heaviest user; SIGKILL; container restarts; kubelet records `lastState.terminated.reason=OOMKilled`.
- Why systemd driver and not cgroupfs? -> systemd is PID 1 and manages cgroups. If kubelet uses `cgroupfs`, both write to `/sys/fs/cgroup` and fight; pods break.
- cgroups v1 vs v2? -> v2 is unified hierarchy, single cgroup per process; v1 has per-controller hierarchies. K8s 1.25+ prefers v2.

**Gotchas**: thinking PriorityClass affects CPU contention - it doesn't (that's `cpu.weight`). Setting `limits.cpu` blindly when you actually wanted just `requests`.

See [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md).

---

## Q8. How does DNS work in Kubernetes end-to-end?

**What they wanted to hear**: CoreDNS as a Deployment, the `ndots:5` behavior, and ideally NodeLocal DNSCache as the production answer.

**60-second answer**: CoreDNS runs as a Deployment in `kube-system`, fronted by a `kube-dns` Service at `10.96.0.10`. Kubelet writes pod `/etc/resolv.conf` with `nameserver 10.96.0.10`, search domains `<ns>.svc.cluster.local svc.cluster.local cluster.local`, and `options ndots:5`. The `kubernetes` plugin in CoreDNS watches Services and EndpointSlices and serves A/SRV/PTR for `<svc>.<ns>.svc.cluster.local`. Anything else is forwarded upstream via `forward . /etc/resolv.conf`. The `ndots:5` gotcha is that any name with fewer than 5 dots gets every search domain tried first - so `google.com` causes 4 NXDOMAINs before the real lookup. At scale this kills CoreDNS and fills conntrack. The fix is **NodeLocal DNSCache**: a DaemonSet listening on `169.254.20.10` on each node, serving cached answers and forwarding misses to CoreDNS over TCP (which bypasses conntrack via NOTRACK rules). For headless services CoreDNS returns one A record per ready endpoint, and StatefulSet pods get individual `pod-0.svc.ns.svc.cluster.local` records.

**Likely follow-ups**:
- Why ndots:5? -> so short Service names like `nginx` and `nginx.default` resolve via search-domain expansion. Tradeoff is the NXDOMAIN storm for external names.
- How would you mitigate? -> NodeLocal DNSCache, lower ndots per pod via `dnsConfig`, or use FQDNs with trailing dot.
- The "5-second DNS timeout" classic? -> Linux conntrack race for parallel A+AAAA UDP queries. NodeLocal sends queries over TCP to CoreDNS, sidestepping conntrack.
- Pods with `hostNetwork: true` can't resolve cluster names - why? -> default `dnsPolicy` is wrong for hostNet; set `ClusterFirstWithHostNet`.
- CoreDNS in CrashLoopBackOff with "loop detected"? -> CoreDNS forwarded to itself (host's `/etc/resolv.conf` had `127.0.0.53` from systemd-resolved). Forward to explicit upstreams instead.

See [09-dns-in-kubernetes.md](09-dns-in-kubernetes.md).

---

## Q9. How does an external load balancer learn the node IPs?

**What they wanted to hear**: in cloud, the cloud-controller-manager service controller does it; on-prem, you run MetalLB or kube-vip or a vendor controller for F5/Citrix.

**60-second answer**: In cloud, when you create a `Service` of type `LoadBalancer`, the **service controller** (inside cloud-controller-manager) watches Service objects, calls the cloud LB API to provision an LB, and registers all node IPs as targets on the NodePort. It also watches Node events to add/remove targets, and uses the kube-proxy healthz `:10256` plus, for `externalTrafficPolicy: Local`, the local-endpoint healthz to decide which nodes are eligible. On-prem there's no cloud API, so you run **MetalLB** in two modes: **L2** (the speaker DaemonSet runs leader election per VIP, and the leader sends gratuitous ARP/NDP - simple, but one node owns the VIP at a time) or **BGP** (every speaker peers BGP with the ToR router and advertises the VIP as `/32` next-hop=node-IP, so the router does ECMP across all nodes - true L3 load-balancing with sub-second failover). For hardware LBs (F5, Citrix, AVI), a vendor controller runs in-cluster, watches Services and EndpointSlices, and pushes config to the appliance over its REST/SOAP API.

**Likely follow-ups**:
- Difference between MetalLB L2 and BGP? -> L2 needs pods on a flat broadcast domain; only one owner; bandwidth limited to one node. BGP scales properly, needs network team to peer.
- What's `externalTrafficPolicy: Local`? -> only nodes with a local backend pod accept LB traffic. Preserves client source IP (no SNAT). Needs LB health-checks pointed at kube-proxy `:10256` so unhealthy nodes are dropped.
- What if I want the real client IP? -> ETP=Local, or PROXY protocol on the LB, or DSR (Direct Server Return) with Cilium.
- How does MetalLB BGP advertise both ETP=Cluster and ETP=Local? -> `Cluster` advertises from all speakers; `Local` only from speakers on nodes with local pods.
- kube-vip vs MetalLB? -> kube-vip can also provide the apiserver VIP; single binary; common on edge. MetalLB is purpose-built for service LBs.

**Gotchas**: forgetting that on-prem `LoadBalancer` Services stay `Pending` forever without MetalLB. Forgetting that ETP=Cluster SNATs - logs show node IP, not client IP.

See [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md).

---

## Q10. How does pod-to-pod communication happen?

**What they wanted to hear**: 3 networking rules; netns + veth + bridge/route; encapsulation vs BGP for cross-node.

**60-second answer**: Kubernetes mandates flat L3: every pod has its own IP, pods reach pods without NAT, nodes reach pods without NAT. The CNI plugin makes that true. On pod creation, kubelet calls CRI which runs the CNI ADD: a veth pair is created, one end goes into the pod's network namespace as `eth0`, the other end stays on the host - either bridged into a Linux bridge (Flannel) or as a /32 host-route (Calico routed mode). Same-node pod-to-pod traffic stays in the host's kernel: through veth, through bridge or routing table, through the other veth, into the destination pod. Cross-node: either **encapsulate** (VXLAN UDP/4789, Geneve UDP/6081, or IPIP) - the original packet is wrapped in a node-to-node packet, decapsulated on the other side - or **route natively** via BGP, where each node advertises its pod CIDR to the fabric and the routers carry pod-IP packets unwrapped (zero overhead, but needs L3 fabric and BGP peering). Cilium replaces this with eBPF programs at `tc` and `cgroup/connect` hooks, doing socket-level rewriting before packets hit the wire.

**Likely follow-ups**:
- Walk me through a packet from pod A on node X to pod B on node Y with VXLAN. -> A's kernel routes 10.244.2.7 via vxlan device. Encap with outer IP src=node X dst=node Y, UDP/4789, VNI. Hits node Y's vxlan device, decap, route to caliXYZ veth, into pod B's eth0.
- Pod outbound to internet? -> SNAT/MASQUERADE on the host's POSTROUTING rule, src rewritten to node IP. Reply un-NAT'd via conntrack.
- What's the MTU gotcha? -> pod MTU must be ~50 bytes below underlay MTU (1500-50=1450 for VXLAN), otherwise fragmentation kills perf.
- How does the host learn routes to remote pod CIDRs? -> CNI's job: BGP (Calico/Cilium native), or kube-controller-manager's route-controller (in cloud), or via the encap plane (VXLAN tunnel routes).
- What if I want zero overhead? -> BGP mode: no encap, just L3 routing. Needs ToR peering.

See [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md).

---

## Q11. Component-by-component: what does each binary do?

**What they wanted to hear**: a precise inventory of control plane and worker components and their data flows.

**60-second answer**:

| Plane | Component | Role |
|-------|-----------|------|
| Control | kube-apiserver | REST/gRPC front door. Only thing that talks to etcd. Runs authn/authz/admission/storage. |
| Control | etcd | Strongly-consistent KV store via Raft. MVCC. The single source of truth. |
| Control | kube-scheduler | Watches unscheduled pods. Runs the scheduling framework. PATCHes `pod.spec.nodeName`. |
| Control | kube-controller-manager | One binary, ~30 controllers (Deployment, ReplicaSet, Endpoints, EndpointSlice, Node lifecycle, GC, ServiceAccount, etc.). Leader-elected. |
| Control | cloud-controller-manager | Cloud-specific node/route/service controllers. Off on bare metal. |
| Worker | kubelet | The agent. Watches pods for its node, drives CRI to run them. Reports NodeStatus + NodeLease. Runs probes, eviction, image GC. |
| Worker | container runtime (containerd) | Speaks CRI. Pulls images, runs OCI bundles via runc. |
| Worker | kube-proxy | Implements Services. Programs iptables/ipvs/nftables rules from EndpointSlices. |
| Worker | CNI agent (calico-node / cilium-agent) | DaemonSet. Programs routes, iptables/eBPF, BGP, NetworkPolicy. |
| Worker | DNS (CoreDNS) | Cluster DNS Deployment. Watches Services + EndpointSlices, serves DNS. |
| Worker | NodeLocal DNSCache | DaemonSet. Per-node DNS cache at 169.254.20.10. |

**Likely follow-ups**:
- Which binaries are stateful? -> only etcd. Everything else is stateless and resumes from etcd.
- How does scheduler "know" the cluster state? -> shared informer cache (LIST+WATCH on the apiserver). Same as every other controller.
- What if controller-manager dies? -> nothing degrades immediately - everything in steady state stays. A standby gets the lease within seconds.
- What if etcd loses quorum? -> reads can still come from apiserver watch caches; writes fail. Cluster goes read-only until quorum is restored.

See [03-control-plane-internals.md](03-control-plane-internals.md) and [04-worker-plane-internals.md](04-worker-plane-internals.md).

---

## Q12. Differences between CNIs (Calico vs Cilium vs Flannel)?

**What they wanted to hear**: feature-and-architecture comparison plus when to pick which.

**60-second answer**: **Flannel** is the minimal CNI - VXLAN by default, IPAM via host-local from kube-controller-manager's per-node `/24`, no NetworkPolicy. Good for labs, not production. **Calico** is the production default for on-prem - per-node `calico-node` agent runs Felix (iptables/eBPF programmer) and BIRD (BGP), supports BGP/IPIP/VXLAN/WireGuard, Typha for watch fanout at scale (>50 nodes), rich NetworkPolicy plus Calico's own GlobalNetworkPolicy with ordered tiers. **Cilium** is eBPF-native - identity-based policy (label-based, not IP-based, so policy doesn't churn when pods are recreated), kube-proxy replacement using `cgroup/connect` BPF hooks for socket-level service redirect, Hubble for L3/L4/L7 observability for free, ClusterMesh for multi-cluster service federation, supports L7 policies (HTTP method, gRPC). For most on-prem clusters today: Calico if you want stable+understood, Cilium if you want max performance and observability and your kernel is recent enough.

**Likely follow-ups**:
- Why does Cilium scale better? -> eBPF service redirect at socket connect time has O(1) lookup in a per-CPU hash map; iptables-mode kube-proxy is O(n) rule traversal and hits real wall-clock issues around 5k Services with frequent updates.
- What's Typha? -> a CRD watch-cache + multiplexer between calico-node DaemonSet pods and the apiserver. Without it, 1000 nodes = 1000 watch streams - apiserver melts.
- Calico BGP topologies? -> full mesh up to ~100 nodes; route reflectors above that, or peer all nodes with ToR switches (preferred at large scale).
- What does "identity" mean in Cilium? -> a numeric ID derived from the set of labels on a pod. Policy is enforced against identities, so an updated pod IP doesn't require any iptables churn.
- Multus? -> meta-CNI for multiple interfaces per pod (telco/NFV). Delegates to a default CNI plus NetworkAttachmentDefinitions.

See [07-cni-deep-dive.md](07-cni-deep-dive.md).

---

## Q13. Taints and tolerations: when and why?

**What they wanted to hear**: the *direction* of the relationship (taint repels, toleration permits) and concrete use cases.

**60-second answer**: A **taint on a node** says "I repel pods unless they tolerate me"; a **toleration on a pod** says "I'm willing to tolerate this taint". Three effects: `NoSchedule` (block new pods), `PreferNoSchedule` (soft hint), `NoExecute` (also evict already-running pods that don't tolerate, with optional `tolerationSeconds` grace). Used for: **dedicated nodes** (taint GPU nodes with `nvidia.com/gpu=true:NoSchedule`, only GPU workloads tolerate, prevents squatting); **drain workflow** (`kubectl drain` adds `node.kubernetes.io/unschedulable:NoSchedule` and evicts pods); **mixed runtimes** (taint Kata nodes, tolerate from sensitive pods); **node lifecycle** - the node-controller automatically adds `not-ready:NoExecute` and `unreachable:NoExecute` when a node fails, with default 300s tolerations on every pod (so pods aren't evicted instantly during a transient blip). Anti-affinity is the *opposite* problem: that's pod-to-pod spread, not node-to-pod repulsion.

**Likely follow-ups**:
- Built-in taints? -> `not-ready`, `unreachable`, `disk-pressure`, `memory-pressure`, `pid-pressure`, `network-unavailable`, `unschedulable`, `node-role.kubernetes.io/control-plane` (added by kubeadm), `cloudprovider/uninitialized`.
- Difference between nodeAffinity and taints? -> nodeAffinity is the pod *choosing* nodes ("I want these"). Taints are nodes *rejecting* pods ("you can't come unless you tolerate"). Often paired: taint a node + nodeAffinity to require the matching label.
- What is `tolerationSeconds`? -> only meaningful for `NoExecute`. After taint applied, pod has that long before being evicted. Default 300s for not-ready/unreachable.
- Topology spread vs anti-affinity? -> Topology spread is more scalable and expressive (`maxSkew`, `whenUnsatisfiable`). Anti-affinity is O(pods*nodes) per scheduling decision.

See [10-scheduling-taints-affinity.md](10-scheduling-taints-affinity.md).

---

## Q14. What are operators and how do they work?

**What they wanted to hear**: CRD + controller pattern. Reconcile loop. controller-runtime/Kubebuilder. Webhooks.

**60-second answer**: An operator is a controller specialized for an application's domain - it teaches Kubernetes how to operate Postgres, Kafka, Cassandra, etc. It's just two things: a **CRD** (a new kind in the apiserver, stored in etcd) and a **controller** that watches that CRD and reconciles desired state. The controller pattern is level-triggered (not edge): on each event you LIST current state, compute the diff to desired, take actions, update status. Most operators are written with `controller-runtime`/Kubebuilder in Go - it gives you a manager (with leader election via `Lease`), shared informer cache, work queue with rate limiting, owner-reference-driven re-queues. You add **finalizers** for cleanup before deletion, **owner references** for garbage collection of children, and use the `/status` subresource so users and your operator don't fight over fields. For policy you add **admission webhooks**: mutating (sidecar injection, defaulting) or validating (block bad configs). Modern alternative: CEL-based `ValidatingAdmissionPolicy` (1.30+), no webhook server needed.

**Likely follow-ups**:
- What's the lifecycle of a finalizer? -> on delete, apiserver sets `deletionTimestamp` but doesn't remove the object. Controller does cleanup, removes its finalizer; once all are gone, GC removes the object.
- Reconcile vs event handler? -> reconcile is idempotent; you don't process events sequentially, you converge to desired state from current state.
- Owner references and cascade? -> child objects point to owner via `ownerReferences[].controller=true`. Default cascade is "background" - delete owner, GC cleans children async. "Foreground" waits for children first.
- API aggregation vs CRD? -> CRD is "tell apiserver about a new type". Aggregation is "run a separate apiserver and have main apiserver proxy to it" - used by metrics-server, custom-metrics. Aggregation is heavier; CRD is preferred unless you really need custom storage.
- Webhook gotcha? -> if your webhook is down and `failurePolicy: Fail`, *every* matching API write blocks. Use `namespaceSelector` to exempt `kube-system`.

See [11-operators-crds-controllers.md](11-operators-crds-controllers.md).

---

## Q15. Transport layer for control plane and worker plane

**What they wanted to hear**: mTLS, gRPC for etcd, HTTPS/HTTP2 for everything else, Unix sockets for kubelet's local plugins, separate CA trees.

**60-second answer**: All control-plane traffic is HTTPS/HTTP2 with mTLS. The cert tree splits into 4: cluster CA (`ca.crt`) signs `apiserver.crt` (server), `apiserver-kubelet-client.crt` (apiserver as client to kubelet `:10250`), and per-node `kubelet-client.crt` in group `system:nodes`. Etcd has its own separate CA (`etcd/ca.crt`) signing server, peer, and apiserver-as-client certs - apiserver-etcd traffic is gRPC over TLS. Aggregation layer has a third CA (`front-proxy-ca`) for the apiserver to sign requests to aggregated apiservers (header-based with `--requestheader-client-ca-file`). And `sa.key/sa.pub` is an RSA keypair (not a cert) that signs ServiceAccount JWTs. On the worker plane, kubelet uses Unix-socket gRPC to local plugins: CRI to containerd at `/run/containerd/containerd.sock`, CSI drivers at `/var/lib/kubelet/plugins/<driver>/csi.sock`, device plugins at `/var/lib/kubelet/device-plugins/`. kube-proxy talks netlink to the kernel for iptables/ipvs. In-cluster pods reach the apiserver via the `kubernetes.default.svc` Service with a projected SA token. Long-running streams (watch, exec, port-forward, logs) ride single HTTP/2 connections, with WebSocket/SPDY upgrades for stdin/stdout multiplexing.

**Likely follow-ups**:
- Why does aggregation use a separate CA? -> the main apiserver acts as a client to aggregated apiservers and impersonates the original user via headers (`X-Remote-User`). Aggregated servers trust those headers only when signed by the front-proxy CA - otherwise anyone could forge headers.
- How does `kubectl exec` get to containerd? -> kubectl HTTPS apiserver, apiserver dials kubelet:10250 with mTLS, kubelet calls CRI Exec gRPC, containerd does runc exec into container's namespaces.
- What's the projected SA token vs the legacy one? -> projected: short-lived (1h), audience-bound, refreshed by kubelet, no Secret needed. Legacy: long-lived, sat in a Secret, well-known leakage path.
- Why is etcd traffic gRPC and not HTTP? -> etcd v3's API is gRPC-native; gives streaming Watches, batching, more efficient than v2's HTTP/JSON.
- What changes with hosted control planes? -> apiserver runs as a Pod in the management cluster; its `:6443` is exposed via a Service+Ingress to workers. Same TLS, just one more hop.

See [03-control-plane-internals.md](03-control-plane-internals.md) and [04-worker-plane-internals.md](04-worker-plane-internals.md).

---

# Likely follow-up questions for the same round

These are the next-level questions interviewers ask after you nail the basics. Worth being ready for.

---

## Q16. Walk me through what happens when etcd loses quorum.

**Crisp answer**: writes start failing immediately because the leader can't replicate to a majority. Reads can still come from apiserver watch caches, so most clients still seem to work. New connections that need quorum reads (no `resourceVersion=0`) fail. To recover: restore quorum (bring back a member) - cluster heals automatically. If you've lost too many members permanently, restore a single member from `etcdctl snapshot save`, start it as a fresh single-member cluster (`--force-new-cluster`), then add the others. Always test this in a lab.

**Gotcha**: don't restart all etcd members "to fix it" - you'll usually make it worse. Diagnose first: `etcdctl endpoint status --cluster -w table`.

---

## Q17. How does kube-proxy update rules without dropping traffic during a Service change?

**Crisp answer**: iptables-mode kube-proxy uses `iptables-restore --noflush` which atomically swaps in the new ruleset. Existing connections (tracked in conntrack) keep flowing because conntrack has the original DNAT translation cached. New connections see the new rules. ipvs-mode is even smoother - per-rule add/remove. The visible glitch is during *bulk* changes (huge churn) where rule programming itself takes time.

---

## Q18. Difference between `Endpoints` and `EndpointSlices`?

**Crisp answer**: `Endpoints` is a single cluster object per Service listing every backend - O(N) on every change, fan-out from one big object kills apiserver at scale. `EndpointSlices` (default since 1.21) shards endpoints into multiple slices (default 100 endpoints per slice) - updates only touch the affected slice. Slices also carry per-endpoint zone, nodeName, hostname, plus separate `ready/serving/terminating` conditions, enabling graceful-shutdown traffic and topology-aware routing.

---

## Q19. Why is swap disabled on Kubernetes nodes (and what changed in 1.30)?

**Crisp answer**: historically kubelet refused to start with swap on, because swap breaks the QoS/eviction model: the kernel transparently moves "memory" to disk, breaking the assumption that `memory.max` controls actual memory pressure. Eviction thresholds become meaningless. From 1.30, swap support is configurable via `KubeletConfiguration.failSwapOn=false` and the `NodeSwap` feature gate (beta). It's opt-in, mostly useful for non-cluster-critical workloads on memory-constrained nodes.

---

## Q20. How does container image pulling actually work?

**Crisp answer**: kubelet calls CRI `PullImage` on containerd. Containerd resolves the registry from the image reference, looks up auth from `imagePullSecrets` (decoded base64 dockerconfig in a Secret), HEAD-s the manifest, pulls the image manifest, then layer blobs in parallel. Images are content-addressable by digest; a tag is just a pointer. Layer extraction happens once per blob (deduplicated across pods). Default snapshotter is overlayfs - layers stack as upper/lower dirs, container rootfs is the merge. Image GC kicks in when imagefs is >85% full. `IfNotPresent` skips the pull if the image (by tag) is already cached - which is why `:latest` is dangerous (no re-pull guarantees).

---

## Q21. NetworkPolicy enforcement - who and how?

**Crisp answer**: `NetworkPolicy` is a contract; the **CNI** enforces it (Flannel: silently ignored - no enforcement; Calico: Felix programs iptables or eBPF; Cilium: eBPF identity-based). Default policy is "all allowed" until at least one policy applies to a pod, then "default deny" for the matching ingress/egress directions. Policies are namespace-scoped, OR-ed within a direction. Important: NetworkPolicy targets pods by labels - IPs are fluid - and the `from` field can name namespaces, pods, or ipBlocks (for external addresses).

---

## Q22. StatefulSet ordering and headless service DNS - what's the relationship?

**Crisp answer**: StatefulSet pods are named `<sts>-<ordinal>` (`web-0`, `web-1`, ...). They're created in order, deleted in reverse, and you don't get `web-1` until `web-0` is Running and Ready. The StatefulSet must have a `serviceName` referring to a *headless* Service (`clusterIP: None`). CoreDNS then publishes per-pod DNS records: `web-0.<svc>.<ns>.svc.cluster.local` resolves to that pod's IP. This stable DNS name is what makes peer discovery in distributed systems (Cassandra, Kafka, etcd-operator) work after restarts.

---

## Q23. HPA / VPA / metrics flow.

**Crisp answer**: metrics-server runs as an aggregated apiserver under `metrics.k8s.io`. It scrapes kubelet `:10250/metrics/resource` (cAdvisor-derived CPU/memory). HPA controller watches `metrics.k8s.io/v1beta1/pods/<pod>` (or external metrics via Prometheus adapter under `external.metrics.k8s.io`), computes `desiredReplicas = ceil(currentReplicas * currentMetric / targetMetric)`, scales the Deployment via the `scale` subresource. VPA does requests/limits adjustment instead of replicas - more invasive (recreates pods to apply). Both depend on metrics-server being healthy and on `requests` being set on containers.

---

## Q24. What is the `Lease` object and why does it matter?

**Crisp answer**: `coordination.k8s.io/Lease` is a small object with a holder identity and renewal time, backed by etcd's lease primitive. Two big uses: **node heartbeats** (kubelet renews `kube-node-lease/<node>` every 10s; node-controller declares NotReady on expiry) - replaces the much heavier full NodeStatus update; and **leader election** for controller-manager, scheduler, and any operator using client-go's leaderelection package. Implemented as optimistic update with TTL: the holder writes itself, then refreshes; on failure another candidate writes itself.

---

## Q25. What is `kubectl cordon` vs `drain` vs `uncordon`?

**Crisp answer**: `cordon` adds the `node.kubernetes.io/unschedulable:NoSchedule` taint and sets `spec.unschedulable=true` - new pods stop landing, existing keep running. `drain` does cordon + calls the eviction API for each pod (respecting PDBs, with `--ignore-daemonsets` typical). `uncordon` removes the taint. Use cordon+drain for node maintenance; uncordon when ready.

---

## Q26. What's a sidecar (and what changed in 1.29)?

**Crisp answer**: a sidecar is a helper container running in the same pod (sharing network and IPC namespaces). Pre-1.29, it was just "another container" - which broke Jobs (the sidecar would never terminate) and was tricky for startup ordering. From 1.29 (beta in 1.29, stable in 1.33+), `initContainers[].restartPolicy=Always` makes it a *true sidecar*: starts before main containers (init order), runs alongside them, and is terminated *after* the main containers exit so it doesn't block Job completion. Used by Istio, vault-agent, log shippers.

---

## Q27. How does `kubectl port-forward` work?

**Crisp answer**: kubectl opens a local listener on `127.0.0.1:<port>`. When you connect, kubectl makes an HTTPS request to apiserver `.../portforward`, upgrading to a SPDY (legacy) or WebSocket stream. Apiserver re-dials kubelet `:10250/portForward/<podns>/<podname>`. Kubelet asks CRI for a streaming endpoint to the pod's network namespace, then bridges your local TCP bytes through. Useful for one-off debugging without exposing a Service. Note: it goes through the **apiserver** - it's not a direct connection to the node, so apiserver capacity matters.

---

## Q28. Two interview classics I'd expect from this round:

**"Why must `kubernetes.default.svc.cluster.local` always resolve from inside any pod?"**

Because in-cluster clients (operators, CI runners, kubelet's own probes that hit apiserver) need to find the apiserver without configuration. The Service `kubernetes` in `default` ns has a fixed ClusterIP (first usable IP of the service CIDR, usually `10.96.0.1`); CoreDNS serves it; pods get the matching SA token to authenticate. Kill that and your cluster's automation breaks.

**"You're observing high CPU on kube-apiserver - how do you investigate?"**

Steps: 1) `kubectl get --raw /metrics | grep apiserver_request` to find the noisy clients (which UA, which resource, which verb). 2) Check APF: `apiserver_flowcontrol_*` - any priority levels saturated? 3) Count active watches: `apiserver_longrunning_gauge`. 4) Look at etcd: `etcd_disk_wal_fsync_duration_seconds`, `etcd_server_proposals_pending`. 5) Check for hot loops - operators reconciling on every event of every kind. 6) Throttle bad clients via FlowSchemas if needed. 7) If etcd is the bottleneck, defrag, then consider scaling vertically (etcd hates horizontal scaling).

---

## What "what they wanted to hear" really means at DEShaw-tier interviews

Three things, in order:

1. **Layer separation** - know which component does what and don't conflate them. (Scheduler doesn't run pods. kube-proxy doesn't carry traffic. CNI doesn't do Services.)
2. **Failure modes** - what breaks when X dies, and how the system recovers. (etcd quorum loss, kubelet crash, CNI down, leader election failover.)
3. **Linux primitives** - they want to hear netns, veth, cgroups, iptables/ipvs, SPDY/WebSocket, gRPC, mTLS. Not "K8s magic".

If you said "Kubernetes does this for you" anywhere in the round, that's likely where you lost them. Senior interviewers want the layer below.

