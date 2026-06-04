# 04 — Worker Plane Internals

A worker node runs three persistent processes:

- **kubelet** — the agent that turns PodSpecs into running containers.
- **container runtime** — `containerd` (or `CRI-O`) talking the CRI gRPC API.
- **kube-proxy** — programs iptables / ipvs / nftables to implement Services. (Skipped if you use Cilium's kube-proxy replacement.)

Plus per-node DaemonSets you'll always see: a **CNI agent** (e.g. `calico-node`, `cilium-agent`, `kube-multus-ds`), monitoring agents, log shippers.

---

## kubelet

### Lifecycle and inputs

kubelet has three pod sources:

1. **API server** (the main one) — watches Pods where `spec.nodeName == myself`.
2. **Static pods** from `/etc/kubernetes/manifests/` (file watcher). The control plane is bootstrapped this way.
3. **HTTP** (rare) — `--pod-manifest-url`. Used sometimes for self-bootstrap.

The kubelet **owns** the local state of the node — even if you `kubectl delete pod`, the kubelet on the target node is the one that actually stops the container.

### syncLoop and pod workers

```mermaid
flowchart LR
  Sources[3 pod sources] --> SL[syncLoop]
  SL --> PW1[pod worker pod1]
  SL --> PW2[pod worker pod2]
  SL --> PW3[pod worker pod3]
  PW1 --> CRI[CRI gRPC]
  PW2 --> CRI
  PW3 --> CRI
  CRI --> Containerd
  Containerd --> Runc[runc/containerd-shim]
```

- The `syncLoop` is a single goroutine reacting to events: from sources, from PLEG, from probe results, from housekeeping ticks (every 2 s by default).
- Each pod gets its own `podWorker` goroutine. So pods are processed in parallel; one slow pod can't starve another.
- For each desired pod, `syncPod` computes the diff between desired and actual and calls CRI to converge.

### PLEG — Pod Lifecycle Event Generator

The CRI doesn't push events to kubelet. Instead, kubelet **polls** the runtime (`ListPodSandbox`, `ListContainers`) every 1 s and computes what changed since last time. Generated events feed `syncLoop`.

If PLEG can't relist within 3 minutes, kubelet marks the node `NotReady` with `PLEG is not healthy`. Common cause: containerd is wedged. Fix: `systemctl restart containerd` (kubelet will recover).

In 1.27+, the **Evented PLEG** option lets the runtime push CRI events instead of poll, reducing CPU and improving responsiveness.

### Status updates: NodeStatus + Lease heartbeat

Two heartbeat mechanisms:

- **NodeStatus**: periodic full status update (every `--node-status-update-frequency`, default 10 s). Heavy — full Node object.
- **NodeLease** (since 1.13): a tiny `Lease` object in `kube-node-lease` updated frequently (every 10 s by default). Cheap.

The node controller marks a node `NotReady` after the Lease expires (default 40 s grace). NodeStatus only gets pushed if it actually changed (every 5 min as a sanity push).

### Eviction manager

Watches host-level resources and evicts pods when thresholds cross. Defaults:

- `memory.available<100Mi`
- `nodefs.available<10%`
- `nodefs.inodesFree<5%`
- `imagefs.available<15%`

Hard thresholds → immediate kill. Soft thresholds with grace period → graceful kill.

Eviction order:

1. `BestEffort` pods first (no requests).
2. Then `Burstable` whose usage exceeds requests.
3. Then `Burstable` whose usage is under requests.
4. `Guaranteed` last.

Inside a tier, sort by `priorityClass`, then by usage above requests.

### Image GC and container GC

- **Image GC** kicks in when imagefs is above `--image-gc-high-threshold` (default 85%) and stops at `--image-gc-low-threshold` (default 80%). LRU. This is what reclaims old container images. Don't confuse with eviction.
- **Container GC** removes dead container instances older than `--minimum-container-ttl-duration`.

### Volume manager

Two-phase volume mounting:

1. **Attach** (cluster-level): the `attach-detach-controller` calls CSI `ControllerPublishVolume` to attach a volume to the right node. Some CSI drivers don't need this (e.g. local).
2. **Mount** (kubelet-local): kubelet calls CSI `NodeStageVolume` (global mount) → `NodePublishVolume` (bind-mount into the pod's volume dir) → kubelet bind-mounts that into the container.

CSI drivers run as DaemonSets; kubelet talks to them via Unix sockets in `/var/lib/kubelet/plugins/`.

### Static pods, mirror pods

Each static pod gets a **mirror pod** in the apiserver — a read-only Pod that reflects the static pod's state. So `kubectl get pods -n kube-system kube-apiserver-cp1` works even though apiserver isn't actually scheduling itself; kubelet is just reporting it. Mirror pod names end with the node name suffix.

Useful debugging: `cat /etc/kubernetes/manifests/kube-apiserver.yaml`.

### CRI calls per pod startup

For a single new pod, kubelet does roughly:

1. `RunPodSandbox` — create the **pod sandbox** (the pause container + its network namespace).
2. CNI `ADD` runs as part of sandbox creation (containerd invokes `/opt/cni/bin/<plugin>` with the sandbox's netns). CNI assigns IP, plumbs veth.
3. For each container in the pod:
   - `PullImage` (if not cached).
   - `CreateContainer`.
   - `StartContainer`.
4. Ongoing: `ListPodSandbox` + `ListContainers` (PLEG poll), `Exec` on probes.

On pod delete:

5. `StopContainer` on each container (with grace period).
6. `RemoveContainer`.
7. `StopPodSandbox` — CNI `DEL` runs here (releases IP, removes veth).
8. `RemovePodSandbox`.

### Probes

Kubelet executes probes locally. Three kinds × three implementations:

| Probe | Effect | Methods |
|-------|--------|---------|
| `livenessProbe` | Restart container if fails | `httpGet`, `tcpSocket`, `exec`, `grpc` |
| `readinessProbe` | Mark pod NotReady (removed from Service endpoints) | same |
| `startupProbe` | Disables liveness/readiness until success (long-startup apps) | same |

`exec` probes shell out via CRI `Exec`, which is expensive at scale — prefer `httpGet`.

---

## CRI — Container Runtime Interface

A gRPC API in `/run/containerd/containerd.sock` (or `/var/run/crio/crio.sock`). Two services:

- **RuntimeService**: `RunPodSandbox`, `StopPodSandbox`, `CreateContainer`, `StartContainer`, `StopContainer`, `RemoveContainer`, `ListContainers`, `ContainerStatus`, `ExecSync`, `Exec`, `Attach`, `PortForward`, `UpdateContainerResources`, `ContainerStats`, `Status`, `Version`.
- **ImageService**: `ListImages`, `ImageStatus`, `PullImage`, `RemoveImage`, `ImageFsInfo`.

Test it directly with `crictl`:

```bash
crictl pods                            # ListPodSandbox
crictl ps -a                           # ListContainers
crictl logs <containerID>
crictl inspect <containerID>
crictl exec -it <containerID> sh
crictl pull docker.io/library/nginx:latest
```

`crictl` is invaluable for "is this kubelet's fault or containerd's fault" debugging.

### containerd architecture

```mermaid
flowchart LR
  Kubelet --> CRIPlug[CRI plugin in containerd]
  CRIPlug --> Containerd[containerd]
  Containerd --> Shim[containerd-shim-runc-v2 per pod]
  Shim --> Runc[runc]
  Runc --> Container[container PID]
```

- One `containerd-shim` per **container** (well, per container in modern shims). The shim survives even if `containerd` itself restarts — that's how a kubelet/containerd update doesn't kill running pods.
- The shim is the parent of the container's init PID, so it can read the exit code and forward signals.
- runc actually creates the namespaces and execs the entry point.

---

## OCI runtime: runc

What runc actually does for a single container, in pseudocode:

```c
// Allocate namespaces (clone3 in modern kernels)
clone3(CLONE_NEWPID|CLONE_NEWNET|CLONE_NEWNS|CLONE_NEWUTS|CLONE_NEWIPC|CLONE_NEWUSER|CLONE_NEWCGROUP);

// Pivot root into the container's rootfs
pivot_root("/path/to/rootfs", "/path/to/rootfs/.old");

// Drop capabilities to a minimal set
capset(...);

// Apply seccomp filter (BPF program)
seccomp(SECCOMP_SET_MODE_FILTER, ...);

// Apply AppArmor / SELinux profile
write("/proc/self/attr/exec", "container_t");

// Move PID into target cgroup
write("/sys/fs/cgroup/.../cgroup.procs", pid);

// Exec entry point
execve("/bin/sh", argv, envp);
```

The OCI **bundle** is a directory with:
- `config.json` — namespaces, mounts, hooks, capabilities, resources.
- `rootfs/` — the unpacked image filesystem.

### Pause container

The first container in every pod is the **pause container** (`registry.k8s.io/pause:3.x`). It:

- Holds the pod's **network namespace** and **IPC namespace**, so they survive even if app containers restart.
- Reaps zombie processes (PID 1 duty when the pod shares a PID namespace).

`pause` is ~700 KB statically linked C, sleeps in `pause(2)`. That's it.

### Alternative runtimes

- **gVisor (`runsc`)** — implements a user-space kernel for syscalls. Much stronger isolation; ~20% performance hit. Used for multi-tenant SaaS.
- **Kata Containers** — runs each pod in a tiny VM (Cloud Hypervisor / QEMU). VM-grade isolation, slower start.
- **Firecracker** — AWS's microVM. Used by Lambda, Fargate.

You select these per-pod via `RuntimeClass`:

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
---
apiVersion: v1
kind: Pod
spec:
  runtimeClassName: gvisor
```

containerd matches `handler: runsc` to a configured runtime in `/etc/containerd/config.toml`.

---

## kube-proxy

Implements Services. Watches `Service` and `EndpointSlice` resources, and programs the kernel.

Three modes:

### iptables (default)

For each Service, kube-proxy writes rules in the `nat` table:

```
KUBE-SERVICES (top-level chain) → KUBE-SVC-<hash> → KUBE-SEP-<hash> → DNAT to pod IP
```

Random selection across endpoints uses `statistic --mode random --probability` rules.

Pros: well-understood, stable.
Cons: O(n) rule traversal per packet; with 10k Services and 50k endpoints, latency spikes and rule programming is slow.

### ipvs

Uses Linux IPVS (kernel-level L4 load balancer with a hash table — O(1) lookup). Better at scale (tens of thousands of services).

Each Service becomes an IPVS virtual service (VIP:port → real servers). Schedulers: `rr` (round robin), `lc` (least connection), `sh` (source hash, gives session affinity), etc.

Required modules: `ip_vs`, `ip_vs_rr`, `ip_vs_wrr`, `ip_vs_sh`, `nf_conntrack`. Load via `/etc/modules-load.d/`.

### nftables

New mode (1.29 alpha, 1.31 GA). Replaces iptables backend with nftables. Faster rule programming for big clusters; iptables is being deprecated kernel-side.

### Why kube-proxy DNATs into pod IPs

Service ClusterIPs are **virtual** — they don't exist on any interface. A packet to `10.96.x.y:80` hits kube-proxy's iptables rule, gets DNAT'd to a real pod IP (e.g. `10.244.1.4:8080`), conntrack records the translation, and replies are un-DNAT'd on the way back.

Hairpin: when a pod tries to reach its own Service and lands on itself, you need `--masquerade-all` or hairpin SNAT to avoid breaking source IP.

### Cilium kube-proxy replacement

Cilium does this in eBPF directly in the socket layer (`cgroup/connect`, `cgroup/sendmsg`, `tc ingress`). No iptables involved. Per-CPU hash maps. Massive scaling gains, plus richer policy (L7) capability.

---

## Per-node Unix-domain sockets

The kubelet talks to several plugins through Unix sockets in `/var/lib/kubelet/plugins_registry/` (and historically `/var/lib/kubelet/device-plugins/`):

- **CRI** — `/run/containerd/containerd.sock`
- **CSI drivers** — each registers `/var/lib/kubelet/plugins/<driver>/csi.sock`
- **Device plugins** — GPU, FPGA, SR-IOV, RDMA. Each registers a socket; kubelet does `ListAndWatch` to learn devices, then `Allocate` per pod.

The plugin registration protocol is itself gRPC: a tiny socket where the plugin says "I'm a CSI/device plugin v1, my real socket is here".

### Device plugin example: NVIDIA GPUs

`nvidia-device-plugin` DaemonSet:
1. Discovers GPUs via `nvml`.
2. Registers `nvidia.com/gpu` resource with kubelet.
3. Pods request `resources.limits.nvidia.com/gpu: 1`.
4. Scheduler treats this like CPU/memory.
5. On bind, kubelet calls device plugin `Allocate` → returns env vars + device files to mount.

---

## Transport (worker plane)

| From | To | Transport |
|------|----|-----------|
| kubelet | apiserver `:6443` | HTTPS (client cert in `kubelet.conf`) |
| kubelet | containerd | gRPC over Unix socket `/run/containerd/containerd.sock` |
| kubelet | CSI driver | gRPC over Unix socket `/var/lib/kubelet/plugins/<driver>/csi.sock` |
| kubelet | device plugin | gRPC over Unix socket `/var/lib/kubelet/device-plugins/<plugin>.sock` |
| kubelet | local cAdvisor | in-process |
| kubelet | metrics-server (when scraped) | HTTPS `:10250/metrics/resource` |
| kube-proxy | apiserver | HTTPS watch |
| kube-proxy | kernel | netlink (iptables/ipvs/nftables) |
| apiserver | kubelet | HTTPS `:10250` (exec/logs/portforward) |
| Pods | apiserver | HTTPS via `kubernetes.default.svc` (kube-proxy DNATs to apiserver) with projected SA token |

---

## Putting it together — what "running a pod" actually entails

1. apiserver writes Pod with `spec.nodeName=nodeX`.
2. kubelet on nodeX (watching its own pods) sees ADDED.
3. kubelet calls CRI `RunPodSandbox`:
   - containerd creates a pause container with new netns.
   - containerd invokes CNI `ADD` for `/etc/cni/net.d/10-calico.conflist` (or whichever).
   - CNI plugin: creates veth pair, one end in pod netns, other end in host's bridge / cilium device. Allocates IP from IPAM. Returns IP.
4. kubelet calls CRI `PullImage` (parallel up to `--registry-pull-qps`).
5. For each container: `CreateContainer` (containerd makes OCI bundle, applies cgroup), `StartContainer` (containerd-shim execs runc).
6. kubelet starts probes.
7. kubelet patches `pod.status.podIP` and `Ready=true`.
8. Endpoints/EndpointSlice controller adds the pod IP to the Service's slice.
9. All kube-proxies on all nodes program a new DNAT rule.
10. Now the pod is reachable via Service.

---

## Cross-references

- Networking deeper (veth, namespaces): [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md)
- CNI internals: [07-cni-deep-dive.md](07-cni-deep-dive.md)
- Service / kube-proxy modes deeper: [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
- cgroups, QoS, OOM mechanics: [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md)
