# 11 — Operators, CRDs, and Controllers

## The controller pattern in one paragraph

A controller is a long-running process that:

1. **Observes** desired state (a CR or built-in resource) and observed state (other resources, external systems).
2. **Reconciles**: if they differ, take actions to make observed match desired.
3. **Records status** so others can react.

That's it. Every K8s primitive — Deployment, ReplicaSet, Endpoints, Job, even Namespaces — is just a controller doing this loop. Operators apply the same pattern to *applications* (Postgres, Kafka, Cassandra) by adding a CRD and a controller that knows how to operate that application.

---

## CRDs — CustomResourceDefinitions

A CRD lets you teach the apiserver a new Kind. After applying a CRD:

- `<group>/<version>/<plural>` becomes a real REST endpoint.
- Stored in etcd just like a built-in.
- RBAC works as expected.
- `kubectl get`, `kubectl describe` work.

Minimal CRD:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: kafkas.platform.example.com
spec:
  group: platform.example.com
  scope: Namespaced
  names: { plural: kafkas, singular: kafka, kind: Kafka, shortNames: [kf] }
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                version: { type: string }
                replicas: { type: integer, minimum: 1 }
              required: [version, replicas]
            status:
              type: object
              properties:
                phase: { type: string }
      subresources:
        status: {}
        scale:
          specReplicasPath: .spec.replicas
          statusReplicasPath: .status.replicas
      additionalPrinterColumns:
        - name: Version
          type: string
          jsonPath: .spec.version
        - name: Replicas
          type: integer
          jsonPath: .spec.replicas
        - name: Phase
          type: string
          jsonPath: .status.phase
```

Important fields:

- `served` vs `storage`: a CRD can serve multiple versions but only one is the *storage version* (etcd format). Conversion webhooks translate between versions on read.
- `subresources.status`: separates `/status` from the main resource. Controllers update `/status`, users update `/spec`. Without it, users can clobber status fields.
- `subresources.scale`: enables `kubectl scale` and HPA on the CR.
- `additionalPrinterColumns`: shape of `kubectl get`.
- `validation`: OpenAPI v3 schema, optional CEL `x-kubernetes-validations`.

### Versioning and conversion

When you bump from `v1alpha1` → `v1beta1` → `v1`, you must serve both `served: true` for old clients. If field shapes change, you provide a **conversion webhook**: an HTTPS service the apiserver calls to convert objects.

For backward-compatible-only changes (additive), no conversion webhook needed — `none` strategy.

### Finalizers

`metadata.finalizers: [string]`. When a user deletes an object, the apiserver sets `metadata.deletionTimestamp` and **does not actually delete** until all finalizers are gone.

This is how operators run cleanup logic before disappearance:

```go
// in your reconciler
if obj.DeletionTimestamp != nil {
    // perform external cleanup (delete cloud resources, drain Kafka topic, etc.)
    cleanup(obj)
    // remove our finalizer; apiserver then GCs the object
    controllerutil.RemoveFinalizer(obj, "kafka.example.com/finalizer")
    return ctrl.Result{}, r.Update(ctx, obj)
}
// otherwise ensure the finalizer is set
if !controllerutil.ContainsFinalizer(obj, "kafka.example.com/finalizer") {
    controllerutil.AddFinalizer(obj, "kafka.example.com/finalizer")
    return ctrl.Result{}, r.Update(ctx, obj)
}
```

Common gotcha: stuck-deleting object with a finalizer that won't release. `kubectl edit` to remove finalizers manually (after fixing the underlying issue).

### Owner references and garbage collection

`metadata.ownerReferences` declares "I'm owned by X". The garbage-collector controller deletes owned objects when their owners go away.

```yaml
ownerReferences:
  - apiVersion: apps/v1
    kind: Deployment
    name: my-deploy
    uid: 1a2b...
    controller: true       # only one "controller" owner; signals "the boss"
    blockOwnerDeletion: true
```

`blockOwnerDeletion: true` means "don't let the parent be deleted until I'm cleaned up first" — used to avoid orphans. The standard cascade rules:

- `Foreground` deletion (default for kubectl): wait for dependents to be deleted first; the owner's `metadata.finalizers` includes `foregroundDeletion`.
- `Background`: delete owner, then garbage-collector cleans up dependents async.
- `Orphan`: delete owner, leave dependents.

---

## API Aggregation Layer

When CRDs aren't powerful enough (you need custom storage, special endpoints, or a separate API server scope), use **API aggregation**:

- Run your own apiserver as a Deployment (e.g. `metrics-server`).
- Register an `APIService` object pointing the main apiserver at it.
- Main apiserver proxies requests for that group/version to your server.

Used by:
- `metrics.k8s.io` (metrics-server) — provides `kubectl top`.
- `custom.metrics.k8s.io` (Prometheus adapter) — feeds HPA.
- `apiserver.openshift.io` (OpenShift's many extensions).

Trade-off vs CRDs: more flexibility but more responsibility (TLS, HA, etcd, schema validation done by you).

---

## controller-runtime / Kubebuilder

The Go ecosystem's de facto operator SDK.

```go
type KafkaReconciler struct {
  client.Client
  Scheme *runtime.Scheme
}

func (r *KafkaReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
  var kafka platformv1.Kafka
  if err := r.Get(ctx, req.NamespacedName, &kafka); err != nil {
    return ctrl.Result{}, client.IgnoreNotFound(err)
  }

  if kafka.DeletionTimestamp != nil { return r.handleDelete(ctx, &kafka) }
  if err := r.ensureFinalizer(ctx, &kafka); err != nil { return ctrl.Result{}, err }
  if err := r.reconcileStatefulSet(ctx, &kafka); err != nil { return ctrl.Result{}, err }
  if err := r.reconcileService(ctx, &kafka); err != nil { return ctrl.Result{}, err }
  return r.updateStatus(ctx, &kafka)
}

func (r *KafkaReconciler) SetupWithManager(mgr ctrl.Manager) error {
  return ctrl.NewControllerManagedBy(mgr).
    For(&platformv1.Kafka{}).
    Owns(&appsv1.StatefulSet{}).
    Owns(&corev1.Service{}).
    Complete(r)
}
```

What's underneath:

- **Manager** — runs leader election (via `Lease`), a metrics server, and the cache.
- **Cache** — informers for every watched type. One LIST + WATCH per type, shared by all controllers in the binary.
- **Workqueue** — rate-limited per-key queue. When an event fires, the key (`namespace/name`) is queued; reconciliation is single-threaded *per key*, parallel across keys.
- **Owns** — sets up watches such that events on owned objects (StatefulSets, Services) re-queue the *owner* (Kafka).

### Leader election

Multiple operator pods can run; only the leader reconciles. Implementation: a `Lease` object in some namespace. Each pod tries to acquire it via optimistic update with a TTL. On loss / failure, another pod takes over.

```go
mgr := ctrl.NewManager(cfg, ctrl.Options{
  LeaderElection:          true,
  LeaderElectionID:        "kafka-operator-leader",
  LeaderElectionNamespace: "kafka-operator",
})
```

### Reconcile contract

- Idempotent: running it twice for the same state produces the same result.
- Level-triggered, not edge-triggered: don't rely on receiving every event; just look at current state.
- Returns `ctrl.Result{}` (done), `ctrl.Result{Requeue: true}`, or `ctrl.Result{RequeueAfter: 10*time.Second}` to ask the workqueue to come back later.

### Status reporting

Use the `/status` subresource. Common conditions pattern (`Ready`, `Reconciling`, `Degraded`):

```yaml
status:
  conditions:
    - type: Ready
      status: "True"
      lastTransitionTime: "..."
      reason: AllPartitionsAssigned
      message: ""
  observedGeneration: 7      # which spec.generation we processed
```

`observedGeneration` (compared to `metadata.generation`) lets clients tell "is the controller up to date with my latest change?" — used by `kubectl wait --for=condition=Ready`.

---

## Admission webhooks

Webhooks let you intercept any write at the apiserver and modify or reject it.

```mermaid
flowchart LR
  Client --> API[apiserver]
  API --> AuthN
  AuthN --> AuthZ
  AuthZ --> MWH[Mutating webhooks - parallel-ish]
  MWH --> Schema[Schema/OpenAPI validation]
  Schema --> VWH[Validating webhooks]
  VWH --> Persist[etcd]
```

### Mutating

The webhook receives an `AdmissionReview` JSON, returns a JSONPatch describing changes. Used by:

- **Sidecar injection** (Istio, Linkerd, Vault Agent) — adds the proxy/agent container.
- **Defaulting** that's beyond OpenAPI defaults.
- **Image pinning** — replace tag `:latest` with the digest.

### Validating

Receives the (mutated) object, returns allow/deny. Used by:

- **OPA Gatekeeper** — Rego-based policy.
- **Kyverno** — CRD-based policy.
- Custom company rules ("all Deployments must have a `team` label").

### Configuration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata: { name: my-policies }
webhooks:
  - name: enforce-labels.example.com
    clientConfig:
      service: { name: webhook-svc, namespace: default, path: /validate }
      caBundle: <base64 cert>
    rules:
      - operations: [CREATE, UPDATE]
        apiGroups: [""]
        apiVersions: [v1]
        resources: [pods]
    failurePolicy: Fail        # or Ignore
    sideEffects: None
    admissionReviewVersions: [v1]
    timeoutSeconds: 5
    namespaceSelector:
      matchExpressions:
        - { key: webhook, operator: NotIn, values: [skip] }
```

Critical fields:

- `failurePolicy: Fail` blocks writes if the webhook is down. **Be careful** — `kube-system` shouldn't go through your webhook (use `namespaceSelector` to exclude). A bad webhook can wedge the entire cluster.
- `sideEffects: None` declares that the webhook has no out-of-band effects (so dry-run works). `NoneOnDryRun` is the alternative.
- `timeoutSeconds`: keep small (1-3 s). Webhook latency is in every API write path.

### CEL-based admission policies (1.30+)

Instead of running a webhook server:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: { name: require-team-label }
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: [apps]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [deployments]
  validations:
    - expression: "has(object.metadata.labels.team)"
      message: "Deployments must have a 'team' label"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: { name: require-team-label-binding }
spec:
  policyName: require-team-label
  validationActions: [Deny]
```

Pros: no webhook server to run, no cert management, much faster. Cons: only CEL (no arbitrary code).

`MutatingAdmissionPolicy` is alpha → beta 1.32, similar idea for mutations.

---

## Real-world operators (and what they do)

| Operator | What it operates | Notable patterns |
|----------|------------------|-----------------|
| **Prometheus Operator** | Prometheus, Alertmanager | CRDs `Prometheus`, `ServiceMonitor`, `PodMonitor` — you declare what to scrape; operator generates Prometheus config |
| **cert-manager** | TLS certificates | CRDs `Issuer`, `Certificate`; renews automatically, integrates with ACME, Vault, PKI |
| **etcd-operator** (legacy) | etcd clusters | Pioneer; replaced by static pods for K8s itself |
| **Strimzi** | Kafka | Manages Kafka clusters, topics, users via CRDs |
| **PostgreSQL Operator (Zalando, CloudNativePG)** | Postgres clusters | HA, backups, failover, point-in-time-recovery |
| **OperatorHub** | Catalog of community/vendor operators | Lifecycle Manager (OLM) installs them |
| **Argo CD / Flux** | GitOps | Watches a Git repo; reconciles cluster state to repo state |

The pattern across all of them is identical — CRD + controller.

---

## When NOT to write an operator

- The thing you're managing is one of: a stateless Deployment, a Service, a ConfigMap, a Helm chart. Use those primitives.
- You only need to install something once. Use Helm or Kustomize.
- The thing has no nontrivial day-2 ops (failover, scale-up coordination, version upgrade).

Operators shine when an application has *meaningful operational complexity* that doesn't fit Deployment/StatefulSet semantics.

---

## Cross-references

- The garbage collector mechanics: [03-control-plane-internals.md](03-control-plane-internals.md)
- Webhook *transport* (cert + caBundle): [03-control-plane-internals.md](03-control-plane-internals.md) → "Transport"
- RBAC for ServiceAccounts that operators run as: [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md)
