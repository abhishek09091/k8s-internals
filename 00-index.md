# Kubernetes Internals — Interview + Operator Notes

A multi-file deep-dive aimed at two audiences at once:

1. **Interview-grade**: senior systems / SRE / platform interviews (DEShaw, HFTs, hyperscalers). What they want is *internals* — Linux primitives, transport, consensus, failure modes — not tutorials.
2. **Operator/SRE-grade**: actually bringing up and running an on-prem cluster. Real `systemctl`, `kubeadm`, `containerd`, CNI, MetalLB commands.

These notes assume you already know what a Pod, Deployment, Service, and ConfigMap are. We start one level below.

---

## Reading order

| # | File | Read if... |
|---|------|------------|
| 01 | [01-architecture-overview.md](01-architecture-overview.md) | You want the big picture: which component talks to which, and what happens when you `kubectl apply`. |
| 02 | [02-on-prem-setup.md](02-on-prem-setup.md) | You need to bring up a cluster on bare metal (kubeadm, HA, certs, systemd units). |
| 03 | [03-control-plane-internals.md](03-control-plane-internals.md) | Deep-dive into apiserver, etcd, scheduler, controller-manager. |
| 04 | [04-worker-plane-internals.md](04-worker-plane-internals.md) | Deep-dive into kubelet, CRI, runc, kube-proxy, CSI/device plugin. |
| 05 | [05-cluster-provisioning-for-customers.md](05-cluster-provisioning-for-customers.md) | "How is a cluster created when a customer requests one?" Cluster API, hosted control planes, multi-tenancy. |
| 06 | [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md) | Linux netns, veth, bridges, packet path with VXLAN. |
| 07 | [07-cni-deep-dive.md](07-cni-deep-dive.md) | CNI spec, Calico vs Cilium vs Flannel internals. |
| 08 | [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md) | ClusterIP/NodePort/LoadBalancer, kube-proxy modes, MetalLB L2/BGP, externalTrafficPolicy. |
| 09 | [09-dns-in-kubernetes.md](09-dns-in-kubernetes.md) | CoreDNS, ndots gotcha, NodeLocal DNSCache. |
| 10 | [10-scheduling-taints-affinity.md](10-scheduling-taints-affinity.md) | Scheduling framework, taints, affinity, topology spread, preemption. |
| 11 | [11-operators-crds-controllers.md](11-operators-crds-controllers.md) | Controller pattern, CRDs, webhooks, operator authoring. |
| 12 | [12-client-and-admin-interactions.md](12-client-and-admin-interactions.md) | kubeconfig, RBAC, audit, exec/port-forward tunneling, upgrades, etcd backup. |
| 13 | [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md) | systemd units, cgroup v1/v2, QoS→cgroup mapping, OOM, runc, gVisor/Kata. |
| 14 | [14-deshaw-interview-qa.md](14-deshaw-interview-qa.md) | Every question from your round, with "what they wanted to hear" + follow-ups. |
| 15 | [15-troubleshooting-cheatsheet.md](15-troubleshooting-cheatsheet.md) | Pending / CrashLoopBackOff / NotReady / DNS-failure runbooks. |

---

## "1 hour before the interview" cheat path

Read in this order, skim only:

1. `14-deshaw-interview-qa.md` — your round, mapped.
2. `01-architecture-overview.md` — request flow diagram.
3. `03-control-plane-internals.md` — etcd raft, scheduler framework, transport tree.
4. `04-worker-plane-internals.md` — kubelet syncLoop, CRI, kube-proxy modes.
5. `08-services-and-loadbalancing.md` — MetalLB section (the LB-IP question).
6. `06-pod-to-pod-networking.md` — packet path diagram.

That's about 90 minutes of dense reading and covers ~80% of what gets asked.

---

## Glossary

| Term | Meaning |
|------|---------|
| **API server** | `kube-apiserver`, REST/gRPC front-door; the **only** thing that talks to etcd. |
| **etcd** | Strongly consistent (Raft) KV store; sole source of truth. |
| **Controller manager** | `kube-controller-manager`, runs ~30 controllers in one binary. |
| **Scheduler** | `kube-scheduler`, decides `pod.spec.nodeName`. Nothing more. |
| **Cloud controller manager** | `cloud-controller-manager`, the cloud-specific bits (LB provisioning, node lifecycle). |
| **kubelet** | Per-node agent; turns PodSpecs into running containers via CRI. |
| **kube-proxy** | Per-node agent; programs iptables/ipvs/nftables to implement Services. |
| **CRI** | Container Runtime Interface (gRPC); kubelet ↔ containerd/CRI-O. |
| **OCI** | Open Container Initiative; runtime spec implemented by `runc`. |
| **CNI** | Container Network Interface; spec for the network plugin (Calico, Cilium, Flannel). |
| **CSI** | Container Storage Interface; spec for storage drivers. |
| **Static pod** | Pod manifest in `/etc/kubernetes/manifests/` watched directly by kubelet, not via apiserver. Used to bootstrap the control plane. |
| **CoreDNS** | The cluster DNS server (Deployment + Service `kube-dns`). |
| **CRD** | CustomResourceDefinition; user-defined API type stored in etcd via apiserver. |
| **Operator** | A controller that knows a specific app's domain (Postgres, Kafka). CRD + controller. |
| **Lease** | `coordination.k8s.io/Lease`, short-lived TTL'd object used for leader election and node heartbeats. |
| **Pause container** | Tiny container that holds the pod's network namespace and lives parent-of-all-containers in the pod. |
| **PLEG** | Pod Lifecycle Event Generator inside kubelet; relists containers from CRI and emits events. |
| **Informer** | Client-go cache + watch loop; controllers watch the apiserver via informers. |
| **APF** | API Priority and Fairness; replaces the old max-inflight; fairness queueing in the apiserver. |

---

## Conventions in these notes

- Code that exists in upstream Kubernetes is referenced by package; I don't paste source unless the line is the answer.
- Commands assume Ubuntu 22.04 / RHEL 9 unless noted.
- Versions: Kubernetes 1.30+, containerd 1.7+, etcd 3.5+. I call out where 1.29/1.30 changed behavior.
- "Worker plane" and "data plane" are used interchangeably.
