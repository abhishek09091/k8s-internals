# 13 — systemd, cgroups, and Runtimes

The Linux substrate underneath kubelet. This is the "internals of the worker node" answer that DEShaw-style interviewers want.

---

## systemd units involved

```mermaid
flowchart LR
  systemd --> kubelet[kubelet.service]
  systemd --> containerd[containerd.service]
  containerd --> shim1[containerd-shim - per container]
  shim1 --> runc[runc create]
  runc --> Container[Container PID]
  kubelet -->|CRI gRPC| containerd
```

### kubelet.service

```bash
systemctl cat kubelet
```

Two files:
- `/lib/systemd/system/kubelet.service` — the package-shipped unit.
- `/etc/systemd/system/kubelet.service.d/10-kubeadm.conf` — kubeadm's drop-in (kubeconfig paths, config file path).

Plus `/var/lib/kubelet/config.yaml` — the kubelet **configuration** (everything that's not a CLI flag now lives here):

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
clusterDNS:
  - 10.96.0.10
clusterDomain: cluster.local
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
runtimeRequestTimeout: 5m
serializeImagePulls: false
maxPods: 110
evictionHard:
  memory.available: "100Mi"
  nodefs.available: "10%"
  imagefs.available: "15%"
systemReserved: { cpu: "500m", memory: "1Gi" }
kubeReserved:   { cpu: "500m", memory: "1Gi" }
enforceNodeAllocatable: [pods]
```

### containerd.service

```bash
systemctl cat containerd
```

Pulls in `/etc/containerd/config.toml`. Critical settings (recap from [02-on-prem-setup.md](02-on-prem-setup.md)):

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"
```

### Useful commands

```bash
systemctl status kubelet
systemctl restart kubelet
systemctl daemon-reload                  # after editing unit files
journalctl -u kubelet -f
journalctl -u kubelet --since "5 min ago" --no-pager
systemd-cgls                             # cgroup tree
systemd-cgtop                            # top-like view of cgroups
```

---

## cgroup v1 vs v2

### v1 (legacy)

- Multiple hierarchies, one per controller (`cpu`, `memory`, `pids`, `cpuset`, `blkio`, `devices`, ...).
- A process can be in different cgroups in different hierarchies.
- Mounted under `/sys/fs/cgroup/cpu/`, `/sys/fs/cgroup/memory/`, etc.

### v2 (unified)

- Single hierarchy. A process is in exactly one cgroup, which has all enabled controllers.
- Mounted at `/sys/fs/cgroup/`.
- Simpler model, better resource isolation guarantees, supports rich io.weight, memory.high pressure stalls, cgroup-level OOM (no more "global OOM kills the wrong thing").
- Required for many modern features: PSI (pressure stall info), eBPF-based resource accounting.

Check which one you're on:

```bash
stat -fc %T /sys/fs/cgroup/
# cgroup2fs = v2; tmpfs = v1 hybrid
```

Modern Kubernetes (1.25+) **prefers v2**. RHEL 9 / Ubuntu 22.04+ default to v2.

### cgroup driver: `systemd` vs `cgroupfs`

Two ways to interact with cgroups:

- **`cgroupfs`** — write directly to `/sys/fs/cgroup/.../cgroup.procs` (pre-systemd style).
- **`systemd`** — ask systemd to create scopes/slices, which manage cgroups for you.

When systemd is the init system (everywhere modern Linux), **only one of them should be writing to cgroups**. If kubelet uses `cgroupfs` and systemd uses `systemd`, they'll fight: systemd reorganizes, kubelet's writes vanish, pods fail.

**Rule**: kubelet `cgroupDriver: systemd` **must equal** containerd `SystemdCgroup = true`. This is the single most common Day-1 misconfiguration.

---

## Resource enforcement: how requests / limits become cgroup settings

For a pod with `requests.cpu=200m, limits.cpu=500m, requests.memory=256Mi, limits.memory=512Mi`:

| K8s field | cgroup v2 | cgroup v1 |
|-----------|-----------|-----------|
| `requests.cpu` | `cpu.weight` (relative shares) | `cpu.shares` |
| `limits.cpu` | `cpu.max` (`quota period`) | `cpu.cfs_quota_us` / `cpu.cfs_period_us` |
| `requests.memory` | (informational; used for QoS) | (informational) |
| `limits.memory` | `memory.max` | `memory.limit_in_bytes` |
| `--memory-swap` | `memory.swap.max` | `memory.swap.limit_in_bytes` |

Mapping on v2:
- `cpu.weight` = `requests.cpu * 1024 / 100` (roughly — kubelet computes shares).
- `cpu.max` = `<quota> 100000` where `quota = limits.cpu * 100000`.

So `200m / 500m`:
- `cpu.weight = 20` (arbitrary units, relative).
- `cpu.max = 50000 100000` (50ms per 100ms = 0.5 CPU).

### CPU throttling

When a container exceeds `limits.cpu`, the **CFS bandwidth controller** throttles it: at the start of each 100ms period, it gets `quota` CPU-time, then sleeps until the next period.

This is the source of the famous "CPU throttling" pain. A bursty workload (like a JVM doing GC) hits the throttle even when the *average* CPU is well under the limit. Mitigations:
- Don't set CPU limits at all (just requests) — controversial but valid for trusted multi-tenant.
- Set limits much higher than average usage to absorb bursts.
- Use cgroup v2 + `CPUManager` static policy to pin pods to dedicated cores (no contention, no throttling).

### Memory limits and OOM

Hitting `memory.max` triggers the **cgroup OOM killer**:
- Picks a process inside the cgroup (the heaviest user, by `oom_score_adj` + RSS).
- Kills it with SIGKILL.
- Container restarts (kubelet sees exit + sets `lastState.terminated.reason=OOMKilled`).

If the pod has `limits.memory` and you exceed it, the *container* is killed. If the **node** as a whole runs out (despite limits), the global OOM killer fires — kubelet's eviction manager tries to prevent this by evicting earlier (next section).

---

## QoS classes — how Kubernetes scores pods for OOM and eviction

Each pod is automatically classified:

| Class | Condition |
|-------|-----------|
| **Guaranteed** | Every container has `requests == limits` for both CPU and memory |
| **Burstable** | At least one request set, but not Guaranteed |
| **BestEffort** | No requests or limits set |

QoS controls:

- **OOM score adjust** on processes:
  - Guaranteed: `-997` (kernel preferentially spares them).
  - Burstable: `min(1000 - 1000*requestRatio, 999)` (worse for those using lots over their request).
  - BestEffort: `1000` (kernel kills them first).
- **Eviction order** (kubelet eviction manager): BestEffort → Burstable → Guaranteed.

Practical: critical workloads should be **Guaranteed**. Background batch should be **BestEffort** so it gets sacrificed first under pressure.

### `systemReserved` and `kubeReserved`

The kubelet partitions node memory like:

```
[ kernel + system processes ] + [ kubelet + container runtime ] + [ Pods ]
        systemReserved              kubeReserved              allocatable
```

`enforceNodeAllocatable: [pods]` sets a hard cgroup at the parent of all pods, so pods can't eat into system/kube reservation. Without this, a runaway pod can OOM the kubelet itself — bad day.

---

## Eviction manager (kubelet)

Watches host signals and proactively evicts pods before the kernel OOM-kills.

Default thresholds (recap from [04-worker-plane-internals.md](04-worker-plane-internals.md)):

- `memory.available<100Mi`
- `nodefs.available<10%`
- `nodefs.inodesFree<5%`
- `imagefs.available<15%`

Kubelet sets a `MemoryPressure` / `DiskPressure` / `PIDPressure` Node condition. The node-controller adds a corresponding taint (`memory-pressure:NoSchedule`), which keeps new pods away.

Eviction order under MemoryPressure:
1. BestEffort pods, sorted by usage (highest first).
2. Burstable pods using more than their request, sorted by `usage / request` excess.
3. Burstable using less than their request — only as last resort.
4. Guaranteed only after everything else has gone (rare).

### Soft vs hard

- **Hard threshold** → immediate kill (no graceful termination).
- **Soft threshold** → graceful kill within `evictionMaxPodGracePeriod`.

---

## Static pods — bootstrapping with no apiserver

`/etc/kubernetes/manifests/*.yaml` is watched by kubelet. Any file dropped there becomes a pod. This is how kubeadm bootstraps the control plane *before* there's an apiserver to schedule against.

How:
1. kubelet starts.
2. Reads manifests directory; for each, runs the pod via CRI.
3. Once apiserver is up (it's one of the static pods), kubelet creates a *mirror pod* in the API for visibility.
4. Editing the file triggers kubelet to reconcile (apply the new spec).

`kubectl edit pod kube-apiserver-cp1` does **nothing** to the actual apiserver — you'd be editing the mirror pod, which kubelet will revert. To actually change the static pod, edit `/etc/kubernetes/manifests/kube-apiserver.yaml`.

---

## runc internals (one more time)

When containerd-shim invokes runc:

1. Reads OCI bundle: `config.json` + `rootfs/`.
2. `clone3()` with namespace flags:
   - `CLONE_NEWPID` — own PID namespace (this process becomes PID 1 inside).
   - `CLONE_NEWNET` — own netns (or join the pod's netns from pause).
   - `CLONE_NEWNS` — own mount namespace.
   - `CLONE_NEWUTS` — own hostname.
   - `CLONE_NEWIPC` — own SysV IPC.
   - `CLONE_NEWUSER` — own UID mapping (if rootless).
   - `CLONE_NEWCGROUP` — own cgroup namespace (so /sys/fs/cgroup view is rooted).
3. **`pivot_root`** to swap the rootfs.
4. Set up mounts: `/proc`, `/sys` (read-only or masked), `/dev` (devtmpfs), tmpfs for `/tmp`, /run, etc.
5. **`prctl(PR_SET_NO_NEW_PRIVS, 1)`** — forbids gaining privileges via setuid binaries.
6. Drop **capabilities** to a minimal set (e.g. `CAP_NET_BIND_SERVICE` if needed).
7. Apply **seccomp** filter (BPF program white/blacklist of syscalls).
8. Apply **AppArmor** or **SELinux** profile (`/proc/self/attr/exec`).
9. Move the new PID into the target cgroup (`/sys/fs/cgroup/.../cgroup.procs`).
10. `execve()` the entrypoint.

Pause container is the only one that does steps 1+ for the full set of namespaces; subsequent containers in the pod **share** the network and IPC namespaces (and optionally PID).

### `containerd-shim`

- One shim per container. Lives in its own cgroup so it can still reap the container if containerd restarts.
- Forwards stdin/stdout/stderr (FIFOs).
- Records exit code; tells containerd asynchronously.
- Survives daemon upgrade — that's why you can update containerd without killing pods.

---

## Alternative runtimes via `RuntimeClass`

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata: { name: gvisor }
handler: runsc
---
apiVersion: v1
kind: Pod
spec:
  runtimeClassName: gvisor
```

containerd config:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```

### gVisor (`runsc`)

A **userspace kernel** that intercepts syscalls. Pretends to be Linux to the container, runs them itself in Go-implemented kernel logic. Container can't directly hit the host kernel, drastically shrinking attack surface.

Cost: ~5–20% performance hit; some niche syscalls are slow or unsupported.

### Kata Containers

Each pod runs in a **microVM** (QEMU or Cloud Hypervisor). Container processes are inside a Linux VM, isolated from the host kernel. VM-level isolation. Boot time ~1s.

### Firecracker

AWS's microVM monitor. ~125ms boot, ~5MB memory overhead. Used by Lambda + Fargate. There's a containerd plugin (`firecracker-containerd`) but it's less common in stock K8s than gVisor or Kata.

### When to use what

| Need | Pick |
|------|------|
| Default | runc |
| Multi-tenant where you don't fully trust the workload | gVisor |
| Strong isolation (e.g. customer-supplied images, FaaS) | Kata or Firecracker |
| Hardware enclaves (SGX/TDX) | Confidential containers (Kata + TEE) |

---

## CPU pinning and NUMA

For HPC / low-latency workloads:

- **CPUManager static policy** — pins Guaranteed pods (with integer CPU requests) to specific cores via `cpuset`. Set kubelet `--cpu-manager-policy=static`. Reserves CPUs from the system shared pool.
- **TopologyManager** — coordinates CPUManager + DeviceManager + MemoryManager so a pod's CPU, GPU, and memory are on the same NUMA node. Set `--topology-manager-policy=single-numa-node`.
- **HugePages** — pods request `hugepages-2Mi` or `hugepages-1Gi` resource; kubelet ensures the host has them allocated.

These are advanced — most workloads don't need them, but DEShaw-style HPC questions might dig here.

---

## Quick mental model: from `kubectl create pod` to running

```mermaid
flowchart TB
  apply[kubectl create pod] --> api[apiserver write to etcd]
  api --> sched[scheduler binds nodeName]
  sched --> kubelet[kubelet on target sees pod]
  kubelet --> CRI[CRI RunPodSandbox]
  CRI --> CNI[CNI plugin ADD]
  CRI --> containerd
  containerd --> shim[containerd-shim]
  shim --> runc[runc create]
  runc --> ns[namespaces, cgroups, capabilities, seccomp]
  ns --> exec[execve entrypoint]
```

Each arrow is a clear separation of concerns. Failure at any point is debuggable from the layer above and below — that's the value of the spec-driven design.

---

## Cross-references

- kubelet's syncLoop and PLEG: [04-worker-plane-internals.md](04-worker-plane-internals.md)
- QoS / eviction in scheduling context: [10-scheduling-taints-affinity.md](10-scheduling-taints-affinity.md)
- On-prem systemd unit setup: [02-on-prem-setup.md](02-on-prem-setup.md)
