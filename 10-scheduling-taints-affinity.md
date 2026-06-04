# 10 — Scheduling, Taints, and Affinity

`kube-scheduler` is small but conceptually deep. Recap from [03-control-plane-internals.md](03-control-plane-internals.md):

> The scheduler does **only** one thing: it writes `pod.spec.nodeName` (via the `Binding` subresource). The kubelet on that node does the rest.

This chapter goes deeper on:

1. The scheduling framework extension points.
2. Taints / tolerations.
3. Node affinity, pod affinity / anti-affinity.
4. Topology spread constraints.
5. PriorityClass + preemption.
6. PodDisruptionBudget (which the eviction API consults).

---

## The scheduling framework

Each unscheduled pod goes through the framework once, with one node selected at the end:

```mermaid
flowchart LR
  Q[Active Queue] --> QSort[QueueSort]
  QSort --> PFil[PreFilter]
  PFil --> Fil[Filter - per node]
  Fil --> PostFil[PostFilter - if no nodes pass]
  Fil --> PSc[PreScore]
  PSc --> Sc[Score - per node]
  Sc --> Norm[NormalizeScore]
  Norm --> R[Reserve]
  R --> Per[Permit]
  Per --> PreB[PreBind]
  PreB --> B[Bind]
  B --> PostB[PostBind]
```

| Extension point | What it's for | Notable plugins |
|-----------------|---------------|-----------------|
| QueueSort | Pop order from active queue | `PrioritySort` (priority desc, then timestamp) |
| PreFilter | Compute & cache state needed by Filter | `NodeResourcesFit`, `InterPodAffinity`, `PodTopologySpread`, `VolumeBinding` |
| Filter | Hard predicates on each node | `NodeName`, `NodeUnschedulable`, `NodeAffinity`, `NodePorts`, `NodeResourcesFit`, `VolumeBinding`, `VolumeRestrictions`, `VolumeZone`, `EBSLimits/GCEPD/Azure`, `TaintToleration`, `InterPodAffinity`, `PodTopologySpread` |
| PostFilter | Last chance after Filter says "no node" | `DefaultPreemption` (evict lower-priority pods) |
| PreScore / Score / NormalizeScore | Soft preferences | `NodeResourcesFit`(LeastAllocated/MostAllocated/RequestedToCapacityRatio), `ImageLocality`, `InterPodAffinity`, `NodeAffinity`(preferred), `PodTopologySpread`(soft), `TaintToleration`(soft), `NodeResourcesBalancedAllocation` |
| Reserve | Atomically reserve resources on candidate node | `VolumeBinding` (assume PVC bind) |
| Permit | Wait/Allow/Deny — for batch / coscheduling | (custom) |
| PreBind | Last-mile actions before binding | `VolumeBinding` (actually binds the PVC) |
| Bind | The actual `POST .../binding` | `DefaultBinder` |
| PostBind | Cleanup, telemetry | (custom) |

### Filter vs Score in plain English

- **Filter**: "Is this node *capable* of running the pod?" Yes/no.
- **Score**: "Among capable nodes, which is *best*?" 0–100, weighted sum.

### Extension via plugin profile

Configure with `KubeSchedulerConfiguration`:

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: default-scheduler
    plugins:
      score:
        disabled: [ { name: NodeResourcesBalancedAllocation } ]
        enabled:  [ { name: NodeResourcesFit, weight: 5 } ]
    pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: MostAllocated   # bin-packing instead of spreading
```

`MostAllocated` packs onto fewer nodes (cluster autoscaler can scale down). `LeastAllocated` spreads (default; better for resilience).

---

## Taints and tolerations

A **taint** on a node says "I repel pods unless they tolerate me". A **toleration** on a pod says "I'm willing to be scheduled on nodes with this taint".

Effects:

| Effect | When applied | Meaning |
|--------|--------------|---------|
| `NoSchedule` | At schedule time | Don't schedule new pods that don't tolerate. Existing pods stay. |
| `PreferNoSchedule` | Soft hint | Try not to schedule, but allowed. |
| `NoExecute` | At any time | Don't schedule **and** evict already-running pods that don't tolerate. Tolerations can carry `tolerationSeconds` to delay eviction. |

### Built-in taints (added by node-controller automatically)

| Taint | Effect | When |
|-------|--------|------|
| `node.kubernetes.io/not-ready` | NoExecute | When kubelet hasn't reported Ready |
| `node.kubernetes.io/unreachable` | NoExecute | When kubelet's Lease expired |
| `node.kubernetes.io/disk-pressure` | NoSchedule | Eviction manager set DiskPressure |
| `node.kubernetes.io/memory-pressure` | NoSchedule | MemoryPressure condition |
| `node.kubernetes.io/pid-pressure` | NoSchedule | PIDPressure condition |
| `node.kubernetes.io/network-unavailable` | NoSchedule | NetworkUnavailable condition |
| `node.kubernetes.io/unschedulable` | NoSchedule | When `kubectl cordon` was run |
| `node.cloudprovider.kubernetes.io/uninitialized` | NoSchedule | Set by kubelet at startup, removed by CCM |
| `node-role.kubernetes.io/control-plane` | NoSchedule | Set by kubeadm on CP nodes |

Default tolerations (built-in to all pods unless overridden):

- `not-ready` and `unreachable` for 300 s (give the network 5 minutes before evicting). DaemonSet pods get longer.

### Use-cases

- **Dedicated GPU nodes**: taint with `nvidia.com/gpu=true:NoSchedule`. Only GPU workloads tolerate. Prevents non-GPU pods from squatting on expensive nodes.
- **Drain a node**: `kubectl drain <node>` adds `unschedulable:NoSchedule` and evicts pods (respecting PDBs).
- **Mixed runtimes**: taint Kata nodes with `runtime=kata:NoSchedule` and add toleration to pods that need VM isolation.

### Example

```yaml
spec:
  tolerations:
    - key: nvidia.com/gpu
      operator: Equal
      value: "true"
      effect: NoSchedule
    - key: node.kubernetes.io/not-ready
      operator: Exists
      effect: NoExecute
      tolerationSeconds: 30      # evict me 30s after node becomes NotReady
```

---

## Node affinity / anti-affinity

Replaces the older `nodeSelector`. Two flavors:

- **`requiredDuringSchedulingIgnoredDuringExecution`** — hard at schedule time; not re-checked after.
- **`preferredDuringSchedulingIgnoredDuringExecution`** — soft, scoring weight.

There's no `RequiredDuringExecution` because Kubernetes doesn't yet evict pods when a node label changes mid-run (that's `TaintBasedEvictions`'s territory if you really need it).

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: [us-east-1a, us-east-1b]
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 50
          preference:
            matchExpressions:
              - key: instance-type
                operator: In
                values: [m5.xlarge]
```

Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.

---

## Pod affinity / anti-affinity

"Schedule me **near** (or **far from**) other pods that match these labels, within this topology domain."

`topologyKey` is the node label that defines the topology (e.g. `kubernetes.io/hostname` for "same node", `topology.kubernetes.io/zone` for "same zone").

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels: { app: web }
          topologyKey: kubernetes.io/hostname
```

Means: "do not place me on a node that already runs a pod with label `app=web`". Used everywhere for HA — guarantees replicas of the same Deployment land on different hosts.

### Common patterns

- **Spread replicas across nodes**: `requiredDuringSchedulingIgnored... podAntiAffinity ... topologyKey: kubernetes.io/hostname`.
- **Spread across zones**: same with `topologyKey: topology.kubernetes.io/zone`.
- **Co-locate cache + app**: `podAffinity ... topologyKey: kubernetes.io/hostname`.

### Performance gotcha

Required pod affinity is **expensive at scale** — it's O(pods × nodes) per scheduling decision. Use `preferred` if possible, or use `PodTopologySpread` (next).

---

## Pod Topology Spread Constraints

Modern, scalable replacement for many pod-affinity patterns. Express "spread N pods across K topology buckets evenly":

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule    # or ScheduleAnyway
      labelSelector:
        matchLabels: { app: web }
      minDomains: 3                        # 1.27+
      matchLabelKeys: [pod-template-hash]   # 1.27+ (different ReplicaSets count separately)
```

`maxSkew: 1` means "no zone can have more than 1 extra pod compared to the least-loaded zone". `DoNotSchedule` is hard; `ScheduleAnyway` is soft.

Cluster-default constraints (set in scheduler config) make this implicit for every workload — common pattern.

---

## PriorityClass and preemption

`PriorityClass` is a CRD that maps a name to an integer:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: high-priority }
value: 1000000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Critical system pods"
```

A pod refers to it via `spec.priorityClassName`. Two effects:

1. **QueueSort**: higher priority comes first off the active queue.
2. **Preemption** (`DefaultPreemption` plugin in `PostFilter`): if no node fits, find a candidate node where evicting some lower-priority pods would make room, and evict them. Preemption respects PDBs.

Built-in classes:
- `system-cluster-critical` (2000000000) — for control plane add-ons.
- `system-node-critical` (2000001000) — for kubelet-essential pods (CNI agent).

Setting `preemptionPolicy: Never` on a high-priority pod means "I'm important but don't kill anyone for me".

### How preemption picks victims

1. Find nodes where, *if you remove enough lower-priority pods*, the high-priority pod would fit.
2. Among those, pick the one whose victim list has:
   - Highest priority (don't kill more important pods).
   - Fewest victims.
   - Most recent victims (younger pods first).
3. Send graceful eviction (`pod.deletionTimestamp` set, `terminationGracePeriodSeconds` honored).

This is a hard interview gotcha: PriorityClass is *not* CPU priority, it's scheduling/eviction priority. It does nothing about runtime CPU contention (that's `cpu.weight` cgroup, see [13](13-systemd-cgroups-runtime.md)).

---

## PodDisruptionBudget (PDB)

A budget on **voluntary** disruptions (drain, eviction API). Doesn't apply to involuntary (node crash).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: web-pdb }
spec:
  minAvailable: 2          # or maxUnavailable: 1
  selector: { matchLabels: { app: web } }
```

When `kubectl drain` or any caller hits `eviction.k8s.io/v1`, the apiserver checks PDB and 429s if eviction would violate the budget. Caller retries until enough pods are healthy.

Used by:
- `kubectl drain` (during upgrades).
- `cluster-autoscaler` scale-down.
- Preemption.
- Custom controllers via the eviction API.

PDB is the single thing that makes rolling upgrades safe. **Always set one** for stateful/critical workloads.

---

## Static / mirror pod scheduling

Static pods (control plane components from `/etc/kubernetes/manifests/`) bypass the scheduler entirely — kubelet just runs them. The mirror pod in the apiserver has `spec.nodeName` already set. Scheduler ignores them.

That's why you can bootstrap a cluster with no scheduler running yet: the control plane is static pods, the scheduler arrives later.

---

## DaemonSet scheduling

DaemonSet pods are scheduled by the **DaemonSet controller** itself, not the kube-scheduler (until 1.18, then the work moved into the scheduler with a special `DaemonSet` enabled flag). Either way, DaemonSet pods get tolerations for *every* built-in taint by default — so a DaemonSet runs on every node, including unhealthy ones (which is what you want for monitoring agents).

---

## When pods are unschedulable

`kubectl describe pod` events tell you why:

```
0/5 nodes are available:
  3 node(s) didn't match Pod's node affinity/selector,
  1 node(s) had untolerated taint {key1=val1: NoSchedule},
  1 Insufficient cpu
```

Each Filter plugin contributes a counter. If you see `1 node(s) had volume node affinity conflict`, that's `VolumeBinding`'s zone-affinity check.

---

## Putting taints, tolerations, and PDBs together: the upgrade flow

1. `kubectl drain node1` — adds `unschedulable:NoSchedule`, evicts pods (`eviction.k8s.io`).
2. Each pod's deletion is gated by its PDB (apiserver returns 429 until safe).
3. Pod gets graceful termination (preStop, then SIGTERM, then `terminationGracePeriodSeconds`).
4. ReplicaSet controller notices a pod is gone, creates a new one.
5. Scheduler places the new pod on a different node (because `unschedulable` taint).
6. Once node is empty, do the OS upgrade / kubeadm upgrade.
7. `kubectl uncordon node1` — taint removed, scheduler considers it again.

Same pattern for cluster-autoscaler scale-down, just automated.

---

## Cross-references

- Scheduler internals (the binary): [03-control-plane-internals.md](03-control-plane-internals.md)
- Eviction (kubelet-driven, separate from PDB-driven): [04-worker-plane-internals.md](04-worker-plane-internals.md)
- QoS classes (Guaranteed/Burstable/BestEffort): [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md)
