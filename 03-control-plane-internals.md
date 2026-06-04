# 03 — Control Plane Internals

The control plane has 5 binaries (4 mandatory, 1 optional in cloud):

| Binary | Role | State? |
|--------|------|--------|
| `kube-apiserver` | The only thing that talks to etcd. REST/gRPC front door. | Stateless |
| `etcd` | Source of truth. Raft, MVCC. | **Stateful** — the only stateful component |
| `kube-scheduler` | Picks a node for each unscheduled pod. | Stateless (informer cache only) |
| `kube-controller-manager` | Bag of ~30 controllers in one process. | Stateless |
| `cloud-controller-manager` | Cloud-specific (LB, node, route). On-prem: not used. | Stateless |

All of them ship as **static pods** under `/etc/kubernetes/manifests/` on each control plane node when you use kubeadm.

---

## kube-apiserver

### What it actually does

A stateless HTTP/2 + gRPC server that exposes:

```
/api/v1                        # core API group (pods, services, ...)
/apis/<group>/<version>        # all other groups (apps, batch, networking.k8s.io, custom CRDs)
/openapi/v3                    # OpenAPI schemas
/metrics                       # Prometheus
/healthz, /livez, /readyz      # health endpoints
/logs                          # apiserver own logs (off by default)
/api/v1/.../proxy              # proxy to nodes/pods/services
/api/v1/.../portforward        # SPDY/Websocket tunnel to kubelet
/api/v1/.../exec               # SPDY/Websocket tunnel to kubelet
```

For each request the apiserver runs a **handler chain**:

```mermaid
flowchart LR
  Req[HTTPS request] --> Authn[Authentication]
  Authn --> Authz[Authorization, RBAC]
  Authz --> Mut[Mutating admission]
  Mut --> Schema[Schema/OpenAPI validation]
  Schema --> Val[Validating admission]
  Val --> Persist[Storage to etcd]
  Persist --> Resp[Response]
```

### Authentication

The apiserver supports several authenticators, tried in order until one succeeds:

1. **X.509 client certs** — common name = username, organization = group. Used by `system:nodes`, `system:masters` (admin.conf), controller-manager, scheduler.
2. **ServiceAccount tokens** — JWT signed with `sa.key`. The Bound Service Account Token Volume Projection (BoundSAToken) is the modern form: short-lived, audience-scoped, projected into pods.
3. **Bearer tokens** — `--token-auth-file` (legacy, avoid).
4. **OpenID Connect (OIDC)** — for human SSO (Dex, Okta, Keycloak).
5. **Webhook token authn** — delegate to an external HTTPS service.
6. **Anonymous** — `--anonymous-auth=true` (default true, gives `system:anonymous`/`system:unauthenticated`).

Output of authn: a `user.Info` object with `name`, `uid`, `groups`, `extra`.

### Authorization

Several authorizers in a configurable chain. Default kubeadm: `Node, RBAC`.

- **Node authorizer** — only allows kubelets to read/write objects related to their own node and its pods. Hardens against compromised kubelets.
- **RBAC** — `Role/ClusterRole + RoleBinding/ClusterRoleBinding`. Verbs are `get list watch create update patch delete deletecollection`.
- **ABAC** — JSON policy file. Largely deprecated.
- **Webhook** — delegate to external service (e.g. SaaS policy engines).

### Admission

Two phases: **Mutating** (can change the object) then **Validating** (can only allow/reject).

Built-in admission plugins (a long list, configurable with `--enable-admission-plugins`):

- `NamespaceLifecycle` — block writes to terminating namespaces.
- `LimitRanger` — apply LimitRange defaults.
- `ServiceAccount` — auto-mount SA token, default to `default` SA.
- `DefaultStorageClass`.
- `ResourceQuota`.
- `PodSecurity` — replaces PodSecurityPolicy; enforces Pod Security Standards (privileged/baseline/restricted) per namespace.
- `Priority` — resolves PriorityClass to integer.
- `MutatingAdmissionWebhook` and `ValidatingAdmissionWebhook` — the extension points.

External admission webhooks are how things like **Istio sidecar injection**, **vault-agent injection**, **OPA Gatekeeper**, **Kyverno** plug in.

Newer, **CEL-based** alternatives (1.30+):

- `ValidatingAdmissionPolicy` — write CEL expressions instead of running a webhook server. Fast, in-process.
- `MutatingAdmissionPolicy` (alpha 1.30, beta 1.32) — same idea for mutations.

### API aggregation layer

When CRDs aren't enough, you can run a *separate apiserver* and have the main apiserver proxy to it. Used by `metrics.k8s.io` (metrics-server) and `custom.metrics.k8s.io`.

- The aggregated apiserver registers an `APIService` object.
- The main apiserver authenticates aggregated requests using the **front-proxy CA** — `--requestheader-client-ca-file`. The aggregated server trusts the main apiserver's `front-proxy-client.crt`.
- That's why kubeadm generates a separate `front-proxy-ca` cert tree.

### Storage layer (`registry/`)

The apiserver maps each kind to a `Storage` interface (`k8s.io/apiserver/pkg/registry/generic`). For etcd3 it batches reads via the watch cache.

`--encryption-provider-config` enables **encryption at rest**:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64>
      - identity: {}
```

For real KMS, use the `kms` provider with an external HSM or cloud KMS plugin.

### API Priority and Fairness (APF)

Per-server fairness queueing. Each request gets matched to a `FlowSchema`, which routes it to a `PriorityLevelConfiguration` with concurrency shares.

Out of the box: `system-leader-election`, `system-nodes`, `workload-high`, `workload-low`, `catch-all`, `exempt`.

Why it matters: a buggy informer doing 10k LIST/sec can no longer take down the apiserver — it'll get queued in `workload-low`.

### Watch cache

A per-resource ring buffer in front of etcd. When you do `LIST + WATCH`:

- `?resourceVersion=0` → "give me whatever is in cache, even if a hair stale" (cheap).
- No `resourceVersion` → quorum read straight to etcd (expensive).
- The cache serves watches without re-hitting etcd.

This is critical for scaling — without it, every controller's watch would land on etcd directly.

---

## etcd

### Raft, briefly

```mermaid
flowchart LR
  Client --> Leader
  Leader --AppendEntries--> Follower1
  Leader --AppendEntries--> Follower2
  Follower1 --ack--> Leader
  Follower2 --ack--> Leader
  Leader --commit + apply--> SM[State machine]
```

- One leader, the rest are followers (or rarely candidates).
- A write is **committed** when a quorum (majority) acknowledges. With 3 members, you need 2; with 5, you need 3. That's why even-numbered clusters are pointless (4 still tolerates 1 failure but doubles write latency vs 3).
- Leader heartbeats every `--heartbeat-interval` (default 100 ms).
- Election timeout `--election-timeout` (default 1000 ms). Followers start an election if no heartbeat.
- **Pre-vote** prevents disruptive elections when a partitioned member rejoins.

### WAL, snapshots, MVCC

- **WAL** (write-ahead log): every entry hits disk before ACK. This is why etcd needs **fast SSD** and gets unhappy with `fsync` latency > 10 ms. Run `etcdctl check perf` on day 1.
- **Snapshots** are taken every N entries (`--snapshot-count`, default 100k); old WAL segments can then be discarded.
- **MVCC**: every write produces a new revision; reads can be done at a specific revision (used by watch cache and `etcdctl get --rev`).
- **Compaction** by the apiserver every 5 min (`--etcd-compaction-interval`) drops old revisions. Without it, etcd grows forever.
- **Defrag** (`etcdctl defrag`) reclaims fragmented disk space *after* compaction. This locks the member while running, so do it one member at a time.

### Leases

`coordination.k8s.io/Lease` objects use etcd's **lease** primitive. A lease has a TTL; if not renewed, the key dies. Used for:

- **Node heartbeats** (`kube-node-lease/<node>`) — replaced status patches as the heartbeat in 1.13+. Reduces apiserver load by ~10x.
- **Leader election** for controller-manager, scheduler, cloud-controller-manager, and any operator that uses `client-go`'s `leaderelection` package.

### Key layout

```bash
ETCDCTL_API=3 etcdctl get / --prefix --keys-only | head
# /registry/apiregistration.k8s.io/apiservices/v1.
# /registry/clusterroles/cluster-admin
# /registry/configmaps/kube-system/coredns
# /registry/deployments/default/nginx
# /registry/leases/kube-node-lease/node1
# /registry/pods/default/nginx-...
# /registry/services/specs/default/kubernetes
```

You should never write to etcd directly in production. Reads can be useful for forensics.

### Failure modes

- **Lose quorum** (e.g. 2 of 3 nodes down) → cluster goes read-only; apiservers can list from cache but writes fail. Recovery: bring back at least one member, or do a single-member restore from snapshot.
- **Disk fills up** → mark cluster `NoSpace`, all writes fail. Run defrag.
- **Clock skew** → leader election thrashes.
- **Slow disk (`fsync` p99 > 100 ms)** → frequent leader elections, dropped heartbeats. Visible in metrics: `etcd_disk_wal_fsync_duration_seconds`.

### Snapshot + restore

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/backups/etcd-$(date +%F).db

# restore on a new (empty) host:
etcdctl snapshot restore /var/backups/etcd-2026-05-23.db \
  --data-dir /var/lib/etcd-restore \
  --name etcd-1 \
  --initial-cluster etcd-1=https://10.0.0.11:2380 \
  --initial-advertise-peer-urls https://10.0.0.11:2380
```

Then point the etcd static pod's `--data-dir` to the restored directory and restart.

### Stacked vs external etcd

- **Stacked** (kubeadm default): etcd runs as a static pod *on each control plane node*. Simpler, fewer machines.
- **External**: dedicated etcd cluster, apiservers point at it via `--etcd-servers`. Better blast-radius isolation; harder to set up.

For 3–5 node clusters, stacked is fine. For huge multi-tenant setups, external etcd lets you scale apiservers separately.

---

## kube-scheduler

The scheduler is *just* a watch loop with a fancy plugin pipeline:

1. Watch `Pods` where `spec.nodeName == ""` and `spec.schedulerName == "default-scheduler"`.
2. For each, run the **scheduling framework**.
3. Once a node is selected, write a `Binding` subresource: `POST /api/v1/namespaces/X/pods/Y/binding`.
4. The kubelet on that node sees the pod and runs it.

### Scheduling framework extension points

```mermaid
flowchart LR
  QS[QueueSort] --> PF[PreFilter] --> F[Filter] --> PF2[PostFilter]
  PF2 --> PS[PreScore] --> S[Score] --> NS[NormalizeScore]
  NS --> R[Reserve] --> P[Permit]
  P --> PB[PreBind] --> B[Bind] --> POB[PostBind]
```

Each extension point can have multiple plugins:

- **QueueSort** — order of the active queue (priority, then timestamp).
- **PreFilter / Filter** — hard predicates: does the node have enough CPU? Are tolerations satisfied? Are volumes available? PVC zones match? PodAffinity? NodeAffinity? NodePorts free?
  - Built-in filter plugins: `NodeName`, `NodeUnschedulable`, `NodeAffinity`, `NodePorts`, `NodeResourcesFit`, `VolumeBinding`, `VolumeRestrictions`, `VolumeZone`, `EBSLimits`, `GCEPDLimits`, `AzureDiskLimits`, `TaintToleration`, `InterPodAffinity`, `PodTopologySpread`.
- **PostFilter** — last chance. The default `DefaultPreemption` plugin runs here: try to evict lower-priority pods to make room.
- **PreScore / Score / NormalizeScore** — soft preferences: spread, balanced allocation, image locality, inter-pod affinity preferences. Each scoring plugin returns 0–100; framework normalizes and weighted-sums.
- **Reserve** — atomically reserve resources on the chosen node (so concurrent scheduling doesn't double-book).
- **Permit** — allow async wait (e.g. coscheduling — wait for sibling pods to be schedulable).
- **PreBind / Bind / PostBind** — last-mile: PreBind handles things like binding PVCs to PVs.

### Multiple schedulers

You can run a second scheduler binary in parallel and have pods opt in via `pod.spec.schedulerName: my-scheduler`. Common for batch (Volcano, Kueue, YuniKorn).

### Scheduler profiles

A *single* `kube-scheduler` binary can host multiple "profiles" (`schedulerName` → plugin set), so you don't need two pods.

---

## kube-controller-manager

One binary, many controllers, each its own goroutine + informer + work queue. Default list (1.30):

- `node-controller` — marks nodes `NotReady` after their `Lease` expires; evicts pods.
- `route-controller` — programs cloud routes (mostly handled by CCM now).
- `service-controller` — creates LB resources for `type: LoadBalancer` (cloud only; CCM-handled).
- `pv-controller`, `pv-binder-controller`, `attach-detach-controller` — PV lifecycle, attaches volumes via CSI.
- `replication-controller`, `replicaset-controller`, `deployment-controller`, `statefulset-controller`, `daemonset-controller`, `job-controller`, `cronjob-controller` — workload controllers.
- `endpoint-controller`, `endpointslice-controller`, `endpointslice-mirroring-controller` — populate Endpoints/EndpointSlices from Services + Pods.
- `serviceaccount-controller`, `serviceaccount-token-controller` — create default SA per ns; provision SA tokens for older clients (less needed since BoundSAToken).
- `namespace-controller` — drives namespace deletion, finalizers, GC.
- `garbage-collector` — drives `ownerReferences`-based GC. Watches everything.
- `ttl-controller` — sets `ttl` annotations on nodes for stale pod GC.
- `ttl-after-finished-controller` — cleans up Jobs after `ttlSecondsAfterFinished`.
- `resourcequota-controller`, `horizontalpodautoscaler-controller` (HPA), `disruption-controller` (PDB enforcement during evictions), `cronjob-controller`.
- `certificate-controller` — signs CSRs from kubelets.
- `node-ipam-controller`, `node-lifecycle-controller`.
- `pod-gc-controller` — GCs terminated pods past the threshold.

All run a **leader election** via a `Lease` in `kube-system/kube-controller-manager`. Only the leader's controllers tick.

### Why this matters in interviews

When someone asks "what happens if you delete a Deployment", the right answer is:

1. apiserver receives DELETE.
2. Deployment's metadata.finalizers run; ownerReferences point to its ReplicaSet(s).
3. **garbage-collector controller** notices an object whose owners are gone, deletes the ReplicaSet.
4. ReplicaSet's pods have ownerReferences to it → garbage-collector deletes pods.
5. **kubelet** notices pod deletion, calls CRI to stop containers (with `terminationGracePeriodSeconds`).

Nothing about Deployments is "magic" — it's all the GC controller plus owner refs.

---

## cloud-controller-manager (CCM)

In cloud, CCM owns the *cloud-specific* controllers, separated from KCM since 1.16:

- **node-controller** (cloud variant) — fills in instance type, zone, addresses from cloud API; marks node `Deleted` if the VM disappears.
- **service-controller** — for `Service: LoadBalancer`, calls cloud API to create an ELB/NLB/GCLB and registers nodes as targets.
- **route-controller** — for kubenet-style clusters (no CNI overlay), programs cloud VPC routes per-node pod CIDR. Modern CNIs make this irrelevant.

On-prem, you typically *don't* run CCM (or run a vendor's CCM for vSphere/OpenStack). MetalLB + Calico replace what CCM gives you in cloud.

---

## Transport layer (control plane)

Everything is HTTPS / HTTP/2 with mTLS. There are several distinct cert "trees":

```mermaid
flowchart LR
  CA[ca.crt - cluster root] --> APIServer[apiserver.crt - server]
  CA --> APItoKubelet[apiserver-kubelet-client.crt - apiserver as client to kubelets]
  CA --> KubeletServer[kubelet-server.crt - per-node]
  CA --> KubeletClient[kubelet-client.crt - per-node, system:nodes group]
  CA --> SAcerts[Controller and scheduler kubeconfig client certs]

  EtcdCA[etcd/ca.crt] --> EtcdServer[etcd/server.crt]
  EtcdCA --> EtcdPeer[etcd/peer.crt]
  EtcdCA --> EtcdClient[apiserver-etcd-client.crt]

  FrontCA[front-proxy-ca.crt] --> FrontClient[front-proxy-client.crt]

  SAkey[sa.key/sa.pub - RSA - signs ServiceAccount JWTs]
```

### Channel-by-channel

| From | To | Protocol | Auth |
|------|----|----------|------|
| kubectl / clients | apiserver `:6443` | HTTPS / HTTP2 | client cert OR bearer token OR OIDC |
| Controller-manager / scheduler | apiserver `:6443` | HTTPS | client cert (`controller-manager.conf` / `scheduler.conf`) |
| kubelet | apiserver `:6443` | HTTPS | client cert in `kubelet.conf`, group `system:nodes` |
| apiserver | kubelet `:10250` | HTTPS | apiserver presents `apiserver-kubelet-client.crt` |
| apiserver | etcd `:2379` | gRPC over TLS | `apiserver-etcd-client.crt` |
| etcd peer | etcd peer `:2380` | gRPC over TLS | `etcd/peer.crt` |
| apiserver | aggregated apiserver | HTTPS (proxy) | `front-proxy-client.crt` (header-based) |
| Webhook target | webhook server | HTTPS | apiserver as client; webhook server cert in `caBundle` |
| Pods (in-cluster client) | apiserver | HTTPS | projected SA token (JWT signed by `sa.key`) |

Note `system:nodes` group + Node authorizer: a kubelet's client cert is in CN `system:node:<nodename>` so it can only see resources for *its own* node.

### Watch is a long HTTP/2 stream

A single TCP connection multiplexes many HTTP/2 streams. Long-running streams are: `WATCH`, `EXEC`, `PORT-FORWARD`, `LOG`. Connection idle timeout matters — set apiserver `--min-request-timeout=1800` to keep watches alive ≥ 30 min, otherwise informers re-LIST too often.

### exec / port-forward / logs

These look weird but are simple:

- `kubectl exec pod -- bash` is HTTPS to apiserver, **upgraded** to SPDY (legacy) or WebSocket (modern). Apiserver re-dials kubelet on `:10250` and proxies stdin/stdout/stderr streams. Kubelet then talks CRI (`Exec`) to containerd, which uses `runc exec` to enter the container's namespaces.
- `port-forward` is the same pattern but proxies arbitrary TCP, not stdin/out.
- `logs` is HTTPS to apiserver → apiserver dials kubelet `/containerLogs/...` → kubelet reads container log file (`/var/log/containers/...`) and streams chunked HTTP.

### Why this matters

If your apiserver can't reach kubelet on `:10250` (firewall, wrong IP advertised in Node `status.addresses`), `exec` and `logs` break. Common interview gotcha: kubelet's `--node-ip` setting controls what apiserver thinks its address is.

---

## Cross-references

- How those static pods get created in the first place: [02-on-prem-setup.md](02-on-prem-setup.md) → "kubeadm init"
- Worker side: [04-worker-plane-internals.md](04-worker-plane-internals.md)
- Cert renewal, audit, RBAC: [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md)
- Webhooks (deeper): [11-operators-crds-controllers.md](11-operators-crds-controllers.md)
