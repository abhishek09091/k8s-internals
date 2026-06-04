# 05 — Cluster Provisioning for Customers

This is the answer to **"How is a cluster created when a customer requests one?"** — a senior-level question, because it's about the *control loop that creates control loops*.

There are four common patterns, in increasing sophistication:

1. **Manual scripts / Ansible / Terraform + kubeadm**
2. **Cluster API (CAPI)** — Kubernetes-native cluster lifecycle
3. **Hosted control planes** — Kamaji, HyperShift, vCluster
4. **Distros** — RKE2, Talos, Typhoon, k3s

---

## Pattern 1: Scripts + kubeadm (the baseline)

How small teams start:

- A Terraform module provisions VMs (vSphere, OpenStack, MAAS, Equinix Metal).
- Ansible / cloud-init runs the on-prem prep from [02-on-prem-setup.md](02-on-prem-setup.md).
- A "first node" job runs `kubeadm init`, captures the join command, and stores it in a vault.
- Subsequent nodes pull the join command and run `kubeadm join`.

Pros: simple, no extra moving parts. Pros 2: very portable.

Cons:
- Day-2 (upgrades, scale-out, repair) is bespoke.
- Drift between clusters is hard to detect.
- No good answer for "create me 200 clusters".

This is what most companies start with and outgrow at ~10 clusters.

---

## Pattern 2: Cluster API (CAPI)

The modern Kubernetes-native answer. Idea: **express clusters as CRDs in a "management cluster"**, and have controllers reconcile them into real clusters.

```mermaid
flowchart TB
  subgraph mgmt [Management Cluster - tiny, but K8s itself]
    capi[CAPI Core controllers]
    bootstrap[Bootstrap provider, e.g. CABPK kubeadm]
    cp[Control Plane provider, e.g. KubeadmControlPlane]
    infra[Infrastructure provider, e.g. CAPV vSphere, CAPM3 BareMetal, CAPA AWS]
  end

  user[Customer / platform UI] -->|"kubectl apply Cluster CRD"| mgmt
  capi -->|reconcile| infra
  infra -->|"provision VMs / bare metal"| target[New Workload Cluster]
  bootstrap -->|"render cloud-init with kubeadm join"| target
  cp -->|"manage etcd + control plane Machines"| target

  target -.kubeconfig.- mgmt
```

### CAPI core CRDs

- `Cluster` — top-level. References an `infrastructureRef` and a `controlPlaneRef`.
- `Machine` — one VM/baremetal node.
- `MachineSet` — like ReplicaSet for Machines.
- `MachineDeployment` — like Deployment for Machines (rolling node updates).
- `MachineHealthCheck` — auto-replace unhealthy Machines.
- `KubeadmConfig` / `KubeadmControlPlane` — wire kubeadm into bootstrap & CP.

### Provider components

- **Infrastructure provider** — talks to the underlying platform: vSphere (CAPV), AWS (CAPA), Azure (CAPZ), Metal3 (CAPM3, for bare metal via Ironic + IPMI/Redfish), OpenStack (CAPO).
- **Bootstrap provider** — generates cloud-init / Ignition with the right `kubeadm` commands and tokens. Default: CABPK (kubeadm).
- **Control plane provider** — manages the CP Machines, etcd membership, kubeadm orchestration. Default: KubeadmControlPlane.

### Customer-cluster creation sequence (CAPI)

```mermaid
sequenceDiagram
  autonumber
  participant U as Customer / UI
  participant M as Management cluster
  participant I as Infra provider
  participant V as VM platform / IPMI
  participant B as Bootstrap provider
  participant C as Workload cluster

  U->>M: Apply Cluster, KubeadmControlPlane, MachineDeployment
  M->>I: reconcile InfrastructureRef
  I->>V: Create VMs (or PXE-boot bare metal via Metal3 / Tinkerbell)
  V-->>I: VM IDs / IPs
  I-->>M: InfrastructureMachine.status.ready=true
  M->>B: render KubeadmConfig (cloud-init userdata + bootstrap token)
  B-->>V: cloud-init pulled by VM at first boot
  V->>V: kubeadm init (first CP) / kubeadm join
  V-->>C: control plane up
  M->>C: install CNI via ClusterResourceSet
  M->>U: kubeconfig (Secret cluster1-kubeconfig)
```

The trick: the management cluster is itself just a Kubernetes cluster running CAPI controllers. You can chain it ("clusterception").

### On-prem bare metal: Metal3 + Tinkerbell + IPMI

For *bare metal* on-prem, CAPI needs help discovering and PXE-booting machines:

- **BareMetalHost** CRD describes a server: BMC IP, credentials, MAC, hardware profile.
- **Ironic** (from OpenStack) does the actual provisioning: power on/off via IPMI/Redfish, PXE-boot, deploy OS image, sysprep.
- **Tinkerbell** is an alternative provisioner used by Equinix Metal and others.

End-to-end "customer clicks Create Cluster":

1. Customer hits provisioning API → creates `Cluster` + `Machine` CRDs.
2. CAPI tries to bind to free `BareMetalHost`s.
3. Metal3 powers them on via IPMI, PXE-boots them.
4. Ironic deploys the base OS image (Ubuntu / RHEL).
5. cloud-init runs kubeadm join with the bootstrap token from the CABPK-generated Secret.
6. Cluster is ready; CAPI installs CNI via `ClusterResourceSet`.
7. Customer downloads the kubeconfig Secret.

---

## Pattern 3: Hosted Control Planes

The realisation that **a cluster's control plane is just a few pods + an etcd**, so why not run them as workloads in another cluster?

```mermaid
flowchart TB
  subgraph hub [Management / Hub Cluster]
    apiA[Customer A apiserver - Pod]
    cmA[Customer A controller-manager - Pod]
    schedA[Customer A scheduler - Pod]
    etcdA[Customer A etcd - StatefulSet]
    apiB[Customer B apiserver - Pod]
    cmB[Customer B controller-manager - Pod]
    etcdB[Customer B etcd - StatefulSet]
  end

  subgraph customerA [Customer A workers]
    nodeA1[Node]
    nodeA2[Node]
  end
  subgraph customerB [Customer B workers]
    nodeB1[Node]
  end

  nodeA1 -->|HTTPS via LB| apiA
  nodeA2 -->|HTTPS via LB| apiA
  nodeB1 -->|HTTPS via LB| apiB
```

Implementations:

| Project | Origin | Notes |
|---------|--------|-------|
| **Kamaji** | Clastix (CNCF Sandbox) | etcd as a multi-tenant pool or per-tenant; tenant control planes are Deployments. |
| **HyperShift** | Red Hat / OpenShift | Powers ROSA. Each "HostedCluster" is a Namespace of pods. |
| **vCluster** | Loft | Lightweight virtual K8s; uses k3s/k0s; nodes are projected from the host. Best for dev/test. |
| **k0smotron** | Mirantis | Similar to Kamaji. |

Why this is great:

- **Provisioning a new cluster takes seconds**, not 10 minutes — no VMs to spin up for the CP.
- **Cost**: 100 customers × 3 CP VMs is a lot of waste; hosted CP packs them densely.
- **Upgrades**: rolling-update a Deployment vs. coordinating kubeadm.
- **Multi-tenant isolation**: the *workers* still run customer code; the CP runs in your hub. Customer compromise of a worker can't take down everyone's CP.

Trade-offs:

- The hub cluster is now a critical SPOF for everyone. Run it HA with extreme care.
- Shared etcd has noisy-neighbor risk. Kamaji can run per-tenant etcd if you need.
- Some workloads expect direct etcd access (rare) — broken.

This is what most modern SaaS K8s offerings (Anthos clusters on bare metal "managed CP", OpenShift Hosted Control Planes, Equinix-hosted, GitLab/Loft, etc.) are doing today. **If a customer cluster is provisioned in 30 seconds, it's almost certainly hosted-CP under the hood.**

---

## Pattern 4: Opinionated distros

If you don't want to bake your own:

| Distro | Notes |
|--------|-------|
| **RKE2** | Rancher's distro. Single binary, built-in CNI (Canal/Calico/Cilium). Simpler than kubeadm. |
| **k3s** | Lightweight (single Go binary, SQLite-backed by default, etcd optional). Edge / IoT. |
| **Talos** | Immutable, API-driven Linux just for K8s. No SSH, no shell. Very strong security story. |
| **Typhoon** | Terraform-first, opinionated, no agent. |
| **Kubespray** | Ansible playbook, very flexible, slow. |

These are all valid answers to "how do you set up K8s on-prem" — pick the one whose trade-offs match your team. Distros usually wrap kubeadm or replace it entirely.

---

## Multi-tenancy spectrum

When a customer says "I want a cluster", what you give them depends on isolation needs.

```mermaid
flowchart LR
  s1["Soft - shared cluster<br/>Namespace + RBAC + NetworkPolicy + ResourceQuota"] --> s2["Soft+ <br/>vCluster - virtual K8s in a Namespace"]
  s2 --> s3["Hard-ish - hosted CP<br/>shared workers, dedicated CP"]
  s3 --> s4["Hard - hosted CP + dedicated worker pool"]
  s4 --> s5["Hardest - dedicated cluster on dedicated hardware"]
```

| Level | Isolation | Cost | Use case |
|-------|-----------|------|----------|
| Namespace | Process-level (kernel) | Lowest | Internal teams, trust each other |
| vCluster | Soft API isolation, shared CP | Low | CI / preview environments |
| Hosted CP shared workers | API isolation; workers shared | Medium | SaaS multi-tenant where workloads are trusted |
| Hosted CP dedicated workers | API + worker isolation | Higher | Most SaaS K8s offerings |
| Full dedicated cluster | Everything separate | Highest | Regulated, security-paranoid |

Hard multi-tenancy on a single cluster is *almost impossible* because kernel CVEs exist. gVisor / Kata help (see [04-worker-plane-internals.md](04-worker-plane-internals.md) → "RuntimeClass"), but if a customer is paying for isolation, give them dedicated nodes at minimum.

---

## What "creating a cluster" actually involves (checklist)

For each new cluster, you must produce:

1. **Network plan** — pod CIDR (no overlap), service CIDR, node IPs, VIP for apiserver.
2. **DNS entries** — apiserver hostname must resolve from clients and from inside the cluster.
3. **Cert authorities** — every cluster has its own root CA (kubeadm generates it). Don't share CAs across clusters.
4. **Bootstrap token** — short-lived; written into Secrets and into bootstrap kubeconfig for joining nodes.
5. **kubeconfig** — handed to the customer's admin.
6. **Mandatory add-ons** — CNI, CoreDNS, MetalLB (or cloud LB controller), CSI driver.
7. **Optional add-ons** — ingress controller, metrics-server, monitoring, log shipper, policy engine.
8. **RBAC bootstrap** — pre-create namespaces, ClusterRoles, ClusterRoleBindings for the customer's team, OIDC config.
9. **Backups** — schedule etcd snapshot CronJob, Velero for cluster-resource backups.
10. **Audit + monitoring** — wire apiserver audit log to your SIEM, scrape `/metrics` to your Prometheus.

A robust provisioning system codifies all 10 as Kubernetes objects (`ClusterResourceSet` in CAPI, `Addon` CRDs, Argo CD `Application`s). That way, a new cluster looks identical to all the others.

---

## Day-2 operations after creation

Once the cluster exists:

- **Upgrades**: CAPI rolls Machines (drain old, provision new); HyperShift rolls Deployment images. Kubeadm upgrade is sequential per node.
- **Scale**: change `MachineDeployment.spec.replicas`; CAPI provisions/decommissions VMs.
- **Heal**: `MachineHealthCheck` notices `NotReady`/unreachable nodes and replaces them.
- **Backup/restore**: etcd snapshots (already covered) + Velero for application state.
- **Certificate rotation**: control plane certs auto-renew on `kubeadm upgrade`; kubelet's client cert rotates automatically (`--rotate-certificates=true`).
- **Drift detection**: GitOps (Argo CD / Flux) watching `kustomize`/`helm` manifests in a repo and reconciling.

See [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md) for the admin-side details.

---

## Cross-references

- The plumbing each new cluster needs: [02-on-prem-setup.md](02-on-prem-setup.md)
- What the static-pod control plane looks like inside: [03-control-plane-internals.md](03-control-plane-internals.md)
- Multi-tenancy with vCluster / hosted CP detail: this file
- Cert / kubeconfig handling: [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md)
