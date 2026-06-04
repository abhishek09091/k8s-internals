# 12 — Client and Admin Interactions

Two perspectives on the same apiserver:

- **Client / developer**: `kubectl`, ServiceAccount tokens in pods, kubeconfig.
- **Admin**: RBAC, audit, certs, etcd backup, upgrades.

---

## kubeconfig

A YAML file (default `~/.kube/config`) with three sections joined by named **contexts**:

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: prod
    cluster:
      server: https://10.0.0.10:6443
      certificate-authority-data: <base64 ca.crt>
users:
  - name: alice
    user:
      client-certificate-data: <base64 alice.crt>
      client-key-data: <base64 alice.key>
contexts:
  - name: alice@prod
    context: { cluster: prod, user: alice, namespace: default }
current-context: alice@prod
```

`KUBECONFIG=/path/a:/path/b kubectl get pods` merges multiple files. Common pattern: `~/.kube/configs/cluster1`, `~/.kube/configs/cluster2`, with `KUBECONFIG` listing all.

`kubectl config` commands:

```bash
kubectl config get-contexts
kubectl config use-context alice@prod
kubectl config set-context --current --namespace=mynamespace
kubectl config view --minify --raw       # show only current context, decoded
```

---

## Authentication methods

The apiserver tries each configured authenticator in order:

### 1. Client X.509 cert

What kubeadm gives you in `admin.conf`. CN = username, O = group.

- `system:masters` group is hardcoded as `cluster-admin` — **don't issue user certs in `system:masters`** in production. Make a normal user with explicit RoleBindings.
- Cert renewal: `kubeadm certs renew all` regenerates control-plane and admin certs (1-year default expiry — gotcha).

### 2. ServiceAccount tokens

Pods authenticate via JWTs signed with `sa.key`.

**Old way** (pre-1.24): each SA had a paired Secret of type `kubernetes.io/service-account-token` with a long-lived JWT. The token was mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`.

**New way** (BoundSAToken, default since 1.24): tokens are **projected**, **short-lived** (1 hour by default), **audience-bound**, and refreshed automatically by kubelet. The pod manifest gets:

```yaml
volumes:
  - name: kube-api-access-xxxx
    projected:
      sources:
        - serviceAccountToken: { path: token, expirationSeconds: 3607, audience: api }
        - configMap: { name: kube-root-ca.crt, items: [{key: ca.crt, path: ca.crt}] }
        - downwardAPI: { items: [{path: namespace, fieldRef: {fieldPath: metadata.namespace}}] }
```

Why: long-lived tokens leak. Short tokens with audiences fix the "this token is valid for X but I can also use it elsewhere" problem.

You can ask for new audience-scoped tokens via `TokenRequest`:

```bash
kubectl create token my-sa --audience=vault --duration=15m
```

### 3. OpenID Connect (OIDC)

For human SSO. Configure the apiserver:

```
--oidc-issuer-url=https://my-idp.example.com
--oidc-client-id=kubernetes
--oidc-username-claim=email
--oidc-groups-claim=groups
```

User authenticates against IdP (Dex, Okta, Keycloak, Google, Azure AD), gets an `id_token` (JWT). kubectl sends it in `Authorization: Bearer ...`. The apiserver verifies the signature against the IdP's JWKS.

kubeconfig pattern (using `kubelogin` / `oidc-login`):

```yaml
users:
  - name: alice
    user:
      exec:
        apiVersion: client.authentication.k8s.io/v1beta1
        command: kubectl-oidc_login
        args: [get-token, ...]
```

### 4. Webhook token authn

`--authentication-token-webhook-config-file=...`. Apiserver sends the token to your webhook, which returns user info. Used by SaaS K8s providers to integrate with corporate IAM.

### 5. Bootstrap tokens

A short-lived token format used by `kubeadm join` for kubelets to authenticate themselves and request a real client cert. Token is in `bootstrap.kubernetes.io/token` Secret.

### 6. Anonymous

`system:anonymous` / `system:unauthenticated`. Default `--anonymous-auth=true`. Disable in production unless you have a specific reason.

---

## kubectl flow under the hood

Take `kubectl apply -f deployment.yaml`:

1. **Discovery**: GET `/openapi/v3` and `/api`, `/apis` to learn what kinds exist (cached in `~/.kube/cache/discovery/`).
2. **Decode YAML** locally.
3. **Three-way merge / server-side apply**:
   - **Client-side apply** (legacy): kubectl computes a patch by comparing local manifest, last-applied annotation, and live state. PATCH `application/strategic-merge-patch`.
   - **Server-side apply** (`kubectl apply --server-side`): kubectl PUTs a `Patch` with `Content-Type: application/apply-patch+yaml`. The apiserver maintains *field managers* — who owns which field. Conflicts get rejected unless `--force-conflicts`.
4. Send to apiserver, get response.

Server-side apply is the future; it's how controllers should write objects (so `kubectl edit` doesn't fight your operator over fields).

### `kubectl get/describe/edit/exec/port-forward/logs/proxy`

| Command | What it does |
|---------|--------------|
| `get` | LIST or GET (depending on args). `-w` keeps a watch open. |
| `describe` | GET + GET related events + format human-readable. |
| `edit` | GET, open `$EDITOR`, PATCH the diff. |
| `exec` | HTTPS to apiserver `.../exec`, upgrades to WebSocket (or SPDY); apiserver re-dials kubelet `:10250`; kubelet uses CRI Exec. |
| `port-forward` | Same as exec but proxies arbitrary TCP. |
| `logs` | HTTPS to apiserver `.../log`; apiserver dials kubelet `/containerLogs/...`; kubelet streams the container log file. |
| `proxy` | Local HTTP proxy on `:8001`; great for poking at apiserver paths without managing TLS. |
| `cp` | tar via `exec`. |
| `debug` | Spin up an ephemeral container in a running pod, or a debug pod on a node. |

### Pod's view of the apiserver

In-cluster client uses:

- `kubernetes.default.svc.cluster.local` (CoreDNS resolves to ClusterIP `10.96.0.1`).
- ClusterIP DNAT'd by kube-proxy to one of the apiserver pod IPs (or to the host IPs if apiserver runs as a static pod with hostNetwork).
- Auth: projected SA token (JWT), CA at `kube-root-ca.crt`.

Convenience env vars in pods:

```
KUBERNETES_SERVICE_HOST=10.96.0.1
KUBERNETES_SERVICE_PORT=443
```

---

## RBAC

Four resources:

- `Role` — namespace-scoped.
- `ClusterRole` — cluster-scoped (or namespace-scoped via `RoleBinding`).
- `RoleBinding` — bind a Role/ClusterRole to subjects in a namespace.
- `ClusterRoleBinding` — bind a ClusterRole to subjects, cluster-wide.

Subjects: `User`, `Group`, `ServiceAccount`.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { namespace: app1, name: pod-reader }
rules:
  - apiGroups: [""]
    resources: [pods, pods/log]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { namespace: app1, name: pod-reader-binding }
subjects:
  - kind: User
    name: alice
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Aggregated ClusterRoles

The default roles (`view`, `edit`, `admin`, `cluster-admin`) are **aggregated** — they pick up rules from any ClusterRole with the right label. So when you install a Helm chart that adds CRDs, the `view` role automatically gets read access if the chart labels its rule contributor:

```yaml
metadata:
  labels:
    rbac.authorization.k8s.io/aggregate-to-view: "true"
```

### Common RBAC tools

```bash
kubectl auth can-i list pods --as alice                 # check
kubectl auth can-i create deployments -n app1 --as alice
kubectl auth can-i '*' '*' --as alice                   # cluster-admin?
kubectl auth whoami                                     # 1.27+
```

For ServiceAccount RBAC: the user is `system:serviceaccount:<ns>:<name>`, group includes `system:serviceaccounts:<ns>` and `system:authenticated`.

### Anti-patterns

- Don't bind a ServiceAccount to `cluster-admin` "just to make it work". Use the principle of least privilege.
- Avoid wildcards (`*`) in production.
- Don't share the `default` SA between workloads — each Deployment should have its own SA with explicit roles.

---

## Audit

The apiserver can log every request to a file or webhook. Configure `--audit-policy-file` and `--audit-log-path`:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
  - level: None
    nonResourceURLs: ["/healthz*", "/version", "/swagger*"]
  - level: Metadata
    resources: [{group: "", resources: [secrets, configmaps]}]   # don't log Secret content!
  - level: Request
    verbs: [create, update, delete, patch]
  - level: Metadata    # default
```

Levels:
- `None` — drop.
- `Metadata` — request line + user, no body.
- `Request` — body of request, no response body.
- `RequestResponse` — both bodies (largest).

Audit logs are mandatory for SOC2 / FedRAMP / etc. Forward to SIEM.

---

## Cert renewal

```bash
kubeadm certs check-expiration       # see all cert expiries
kubeadm certs renew all              # renew all
systemctl restart kubelet            # then restart static pod components
```

The kubelet's *own* client cert auto-renews if `--rotate-certificates=true` (default in modern kubeadm). It's stored under `/var/lib/kubelet/pki/`.

The default 1-year expiry is configurable: pass `--certificate-validity-period` to `kubeadm init`. Many on-prem teams set 5 or 10 years to avoid the renewal scramble.

Don't forget the **front-proxy** certs and **etcd** certs — `renew all` covers them.

---

## etcd backup and restore

### Backup (do this from a CronJob)

```bash
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save /var/backups/etcd-$(date +%FT%T).db

ETCDCTL_API=3 etcdctl snapshot status /var/backups/etcd-*.db   # verify
```

Encrypt and ship to off-cluster storage (S3, MinIO).

### Restore (single-member, point-in-time)

1. Stop the apiserver and etcd static pods on every CP node (`mv /etc/kubernetes/manifests/etcd.yaml /tmp/`).
2. On the rescue node, restore the snapshot:

```bash
etcdctl snapshot restore /var/backups/etcd-2026-05-23.db \
  --name etcd-1 \
  --initial-cluster etcd-1=https://10.0.0.11:2380 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-advertise-peer-urls https://10.0.0.11:2380 \
  --data-dir /var/lib/etcd-restore
```

3. Update the etcd static pod manifest to point at `/var/lib/etcd-restore`.
4. Move the static pod manifest back; kubelet starts a single-member etcd.
5. Bring back apiservers; verify cluster health.
6. Re-add the other etcd members one by one (`etcdctl member add`, then start their static pods).

A pinch test: do this in a lab once a quarter. Real outages are not the time to learn.

---

## Upgrades

Three components: kubeadm itself, control plane, then kubelet on each node.

```bash
# on a CP node
sudo apt-get update
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.31.x
sudo apt-mark hold kubeadm
kubeadm upgrade plan                  # shows what will change
sudo kubeadm upgrade apply v1.31.x

# upgrade kubelet on each node:
kubectl drain <node> --ignore-daemonsets
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.31.x kubectl=1.31.x
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon <node>
```

### Version skew policy

| Component | Allowed skew vs apiserver |
|-----------|---------------------------|
| kube-apiserver | n/a (it's the reference) |
| kube-controller-manager, kube-scheduler, cloud-controller-manager | -1 (one minor older) |
| kubelet, kube-proxy | -3 (three minors older) |
| kubectl | ±1 |

So you upgrade in this order: apiserver → controllers/scheduler → kubelets → kubectl on operator workstations.

You **cannot** skip minors. From 1.28 you go to 1.29, then 1.30, then 1.31. Each step you carry forward apiserver storage migrations.

---

## Operator-side tooling for safer changes

- **kubectl diff -f manifest.yaml** — server dry-run, shows what will change.
- **kubectl apply --dry-run=server** — same idea, no diff.
- **kubectl apply --server-side --field-manager=mytool** — own your fields explicitly.
- **`kubectl wait --for=condition=Ready pod/foo`** — block until reconciled.
- **`kubectl debug node/<node> -it --image=ubuntu`** — get a privileged shell on a node (chroot to host).

---

## Cross-references

- Static pod manifests for the control plane: [02-on-prem-setup.md](02-on-prem-setup.md), [03-control-plane-internals.md](03-control-plane-internals.md)
- exec / port-forward transport details: [03-control-plane-internals.md](03-control-plane-internals.md) → "Transport"
- Webhook / RBAC interaction (the `kube-system` exclusion): [11-operators-crds-controllers.md](11-operators-crds-controllers.md)
