# 01 — Architecture Overview

## The mental model in one sentence

Kubernetes is a **distributed reconciler** built on top of a **strongly consistent KV store (etcd)**, where every component is either a **producer of declarative state** (you, controllers) or a **reconciler that drives observed state toward declared state** (controllers, scheduler, kubelet).

Everything else — pods, services, networking, scheduling — is just *consequences* of that idea.

---

## Control plane vs data plane

```mermaid
flowchart TB
  subgraph cp [Control Plane - the brain]
    apiserver[kube-apiserver]
    etcd[(etcd cluster<br/>Raft, 3 or 5 nodes)]
    scheduler[kube-scheduler]
    cm[kube-controller-manager]
    ccm[cloud-controller-manager<br/>optional]
    apiserver <--gRPC mTLS--> etcd
    scheduler <--HTTPS watch--> apiserver
    cm <--HTTPS watch--> apiserver
    ccm <--HTTPS watch--> apiserver
  end

  subgraph dp [Data Plane - the muscle]
    kubelet1[kubelet]
    proxy1[kube-proxy]
    cri1[containerd]
    pods1[Pods]
    kubelet1 <--gRPC unix--> cri1
    cri1 --> pods1
  end

  apiserver <--HTTPS watch--> kubelet1
  apiserver <--HTTPS watch--> proxy1
  apiserver -.HTTPS exec/logs.-> kubelet1

  user[kubectl / clients] <--HTTPS--> apiserver
```

Key invariants:

- **Only the apiserver talks to etcd.** Nothing else. Not even controllers. This is the single most important architectural rule.
- **Everything is HTTPS / HTTP2 with mTLS.** No plaintext, ever, in a healthy cluster.
- **Every component is stateless except etcd.** You can kill any control plane process and it restarts and resumes from etcd.
- **The scheduler does not place pods.** It only writes `pod.spec.nodeName`. The kubelet on that node then notices and runs the pod.
- **Watches are long-lived HTTP/2 streams** with chunked JSON / protobuf framing. Components don't poll.

---

## End-to-end flow: `kubectl apply -f deployment.yaml`

This is the canonical interview walkthrough. Memorize it.

```mermaid
sequenceDiagram
  autonumber
  participant U as kubectl
  participant API as kube-apiserver
  participant ET as etcd
  participant DC as Deployment controller
  participant RC as ReplicaSet controller
  participant SC as Scheduler
  participant KL as kubelet (node X)
  participant CR as containerd
  participant RU as runc

  U->>API: POST /apis/apps/v1/namespaces/.../deployments
  API->>API: authn (cert/token/OIDC)
  API->>API: authz (RBAC)
  API->>API: mutating admission webhooks
  API->>API: schema validation
  API->>API: validating admission webhooks
  API->>ET: txn (compare-and-set on resourceVersion)
  ET-->>API: ok (new resourceVersion)
  API-->>U: 201 Created

  Note over DC: watching Deployments
  API-->>DC: watch event ADDED
  DC->>API: create ReplicaSet
  API->>ET: write
  API-->>RC: watch event ADDED
  RC->>API: create N Pods (status: Pending, no nodeName)
  API->>ET: write

  Note over SC: watching unscheduled Pods
  API-->>SC: watch event ADDED (Pod, nodeName="")
  SC->>SC: filter + score nodes
  SC->>API: PATCH pod.spec.nodeName = nodeX (Bind subresource)
  API->>ET: write

  Note over KL: watching pods where spec.nodeName == myself
  API-->>KL: watch event ADDED
  KL->>CR: RunPodSandbox (CRI gRPC)
  CR->>RU: create pause container (network ns)
  KL->>CR: PullImage
  KL->>CR: CreateContainer + StartContainer
  CR->>RU: clone3 with namespaces, cgroups
  RU-->>CR: pid
  KL->>API: PATCH pod.status = Running
  API->>ET: write
```

What's happening at each step:

- **1–7 (admission)**: Authn → Authz → mutating webhooks (e.g. sidecar injection, defaulting) → OpenAPI/structural schema validation → validating webhooks (e.g. OPA Gatekeeper) → persist.
- **8 (etcd write)**: A transactional `Txn` with a `Compare` on the previous resource version, giving you optimistic concurrency. If two clients write the same object simultaneously, one gets `409 Conflict`.
- **10–14 (Deployment → ReplicaSet → Pods)**: Each controller is a reconcile loop watching a different resource. Deployment owns ReplicaSets; ReplicaSet owns Pods (via `ownerReferences` for GC).
- **17 (scheduler)**: It does **only** the `Bind` — `PATCH /api/v1/namespaces/X/pods/Y/binding`. The kubelet does the rest.
- **20 (kubelet)**: kubelet's `syncLoop` picks up the pod from its watch and starts the CRI dance.

---

## Watch / list / informer semantics

This is where senior interviewers love to dig.

### List + watch, not poll

A controller does:

1. `LIST /api/v1/pods?resourceVersion=0` — full snapshot, gets `resourceVersion=N`.
2. `WATCH /api/v1/pods?resourceVersion=N&allowWatchBookmarks=true` — long-lived HTTP/2 stream of `ADDED / MODIFIED / DELETED / BOOKMARK` events.
3. Maintains an in-memory cache of the resource (the **informer**).
4. On disconnect or `410 Gone` (resource version too old), re-LIST and resume.

### Why resourceVersion matters

`resourceVersion` is etcd's MVCC revision. It enables:

- **Optimistic concurrency** on writes: `PUT` with a `resourceVersion` mismatch → `409 Conflict`.
- **Resumable watches**: the apiserver can replay events from a given RV (within etcd compaction window — usually 5 min).
- **`410 Gone`**: when RV is older than the compaction watermark, you must re-LIST.

### Watch cache

The apiserver has its own watch cache in front of etcd. When a client watches, it usually reads from this cache, not from etcd directly. This dramatically reduces etcd load.

### List from cache vs quorum

- `?resourceVersion=0` → "latest in cache, possibly stale" (cheap).
- No `resourceVersion` → quorum read from etcd (expensive, strongly consistent).
- `?resourceVersion=N` → "at least as fresh as N".

### Bookmarks

`allowWatchBookmarks=true` makes apiserver periodically send a `BOOKMARK` event with the latest RV without an actual object change. This lets clients track RV cheaply so they can resume a watch even when nothing has changed.

### API Priority and Fairness (APF)

Replaced `--max-requests-inflight` since 1.20. Requests are classified by `FlowSchema` and queued by `PriorityLevelConfiguration`, so `system:nodes` (kubelets) can't be starved by a runaway loop. Important on busy clusters — a hot informer can otherwise DoS the apiserver.

---

## Storage layer: etcd

- Raft consensus, odd member count (3 or 5; 7 is rare and write-latency painful).
- Single keyspace; Kubernetes prefixes everything under `/registry/...`. Try `etcdctl get /registry/pods --prefix --keys-only`.
- Per-object encoding: protobuf (default for core types) or JSON, optionally encrypted at rest by the apiserver via `EncryptionConfiguration` (AES-CBC, AES-GCM, KMS provider).
- MVCC: every write creates a new revision; old revisions retained until compaction (default every 5 min via apiserver). Without compaction etcd grows unbounded.
- Watch streams from etcd to apiserver are gRPC bidi streams.

We dive deeper into etcd internals in `03-control-plane-internals.md`.

---

## Why Kubernetes is "eventually consistent" (operationally)

Even though etcd is strongly consistent, the *system* is eventually consistent because:

- Controllers reconcile asynchronously.
- Watches have small delays.
- kube-proxy / CNI take time to program iptables / routes after Endpoints change.
- DNS records have TTLs.

So when a pod becomes `Ready` it can still take a fraction of a second before all kube-proxies on all nodes have programmed the DNAT rule for its Service. Real-world implication: rolling updates need readiness probes + `terminationGracePeriodSeconds` + `preStop` hooks to drain cleanly. (Covered in `08-services-and-loadbalancing.md`.)

---

## What a "cluster" actually is, in one bullet

A Kubernetes cluster = an **etcd quorum** + **at least one apiserver** that uses it + the **set of nodes that have authenticated to that apiserver and are running kubelet**. Everything else (CNI, DNS, ingress) is a workload on top.

---

## Cross-references

- Control plane component internals: [03-control-plane-internals.md](03-control-plane-internals.md)
- Worker plane internals: [04-worker-plane-internals.md](04-worker-plane-internals.md)
- mTLS / transport tree: [03-control-plane-internals.md](03-control-plane-internals.md) → "Transport layer"
- How a customer's cluster is created: [05-cluster-provisioning-for-customers.md](05-cluster-provisioning-for-customers.md)
