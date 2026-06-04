# 02 — On-Prem Cluster Setup (kubeadm, HA, systemd)

This chapter answers the interview question: **"How would you set up a Kubernetes cluster on-prem from scratch?"**

The answer has 6 stages:

1. **Hardware / network plan**
2. **OS prep** (kernel modules, sysctl, swap, cgroups v2, NTP)
3. **Container runtime** (containerd + runc)
4. **kubeadm** install (control plane init + worker join)
5. **HA control plane** (VIP via keepalived + haproxy, or kube-vip)
6. **Add-ons** (CNI, CoreDNS, ingress, MetalLB, storage, monitoring)

---

## 1. Hardware and network plan

| Role | Count | Notes |
|------|-------|-------|
| Control plane | 3 (or 5) | Odd number for etcd quorum. CPU ≥ 4, RAM ≥ 8 GB, SSD for etcd. |
| etcd (external) | 3 (optional) | Only if you want to decouple etcd from apiserver hosts. |
| Workers | 3+ | Sized for your workloads. |
| Load balancer | 2 | Active/passive VIP for the apiserver, e.g. keepalived + haproxy. |

Networking:

- **Static IPs**, hostnames in DNS or `/etc/hosts`.
- **NTP** (chronyd) on every node — etcd is allergic to clock skew.
- **Firewall ports** — open between nodes:

| Port | Component | Direction |
|------|-----------|-----------|
| 6443 | kube-apiserver | clients & nodes → CP |
| 2379-2380 | etcd client + peer | CP ↔ CP |
| 10250 | kubelet | apiserver → all nodes |
| 10256 | kube-proxy healthz | LB → nodes |
| 10257 | kube-controller-manager (HTTPS metrics) | local |
| 10259 | kube-scheduler (HTTPS metrics) | local |
| 30000-32767 | NodePort range | external → nodes |
| 4789 | VXLAN (Flannel/Calico VXLAN) | node ↔ node |
| 179 | BGP (Calico BGP / MetalLB BGP) | node ↔ ToR router |

Subnets to pick **before** install:

- **Pod CIDR**: e.g. `10.244.0.0/16` (must not collide with anything routable).
- **Service CIDR**: e.g. `10.96.0.0/12` (apiserver picks `kubernetes.default` as `.1`, CoreDNS as `.10`).
- Each node gets a `/24` chunk of the pod CIDR (configurable; with Cilium IPAM you can do per-pool ranges instead).

---

## 2. OS preparation (Ubuntu 22.04 / RHEL 9)

### Disable swap

kubelet refused to start with swap on until 1.28; from 1.30 swap is *opt-in* (alpha → beta). Default: still off.

```bash
sudo swapoff -a
sudo sed -i.bak '/ swap / s/^/#/' /etc/fstab
```

### Load kernel modules at boot

```bash
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
```

Why:

- `overlay` — overlayfs is the default snapshotter for containerd images.
- `br_netfilter` — exposes bridged traffic to iptables (needed for kube-proxy to see pod traffic on the bridge).

### sysctl

```bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
fs.inotify.max_user_instances = 8192
fs.inotify.max_user_watches = 524288
net.netfilter.nf_conntrack_max = 1000000
EOF
sudo sysctl --system
```

Why each one:

- `bridge-nf-call-iptables` → Linux bridge passes packets through iptables hooks; without this, kube-proxy DNAT rules won't apply to bridge traffic (Flannel/Calico bridge mode broken).
- `ip_forward` → enables routing between netns-veth and the upstream NIC.
- `inotify.max_user_*` → kubelet watches log files via inotify; default limits run out on busy nodes.
- `nf_conntrack_max` → kube-proxy iptables relies on conntrack; default `262144` is too low for 200+ pods/node.

### Cgroups v2

Modern kubernetes (1.25+) prefers cgroups v2.

Verify:

```bash
stat -fc %T /sys/fs/cgroup/
# expect: cgroup2fs (v2), or tmpfs (v1 hybrid)
```

If still v1, on Ubuntu 22+:

```bash
sudo grubby --update-kernel=ALL --args="systemd.unified_cgroup_hierarchy=1"   # RHEL
# Ubuntu:
echo 'GRUB_CMDLINE_LINUX="systemd.unified_cgroup_hierarchy=1"' | sudo tee -a /etc/default/grub
sudo update-grub && sudo reboot
```

After reboot, `/sys/fs/cgroup/cgroup.controllers` should list `cpu memory io pids ...`.

### SELinux / AppArmor

- RHEL: leave SELinux *enforcing*. Modern container runtimes have correct policies. Some old guides say "set permissive" — don't.
- Ubuntu: AppArmor is fine; containerd ships profiles.

### NTP

```bash
sudo apt install -y chrony
sudo systemctl enable --now chrony
chronyc tracking      # confirm sync, < 50ms skew is healthy
```

---

## 3. Container runtime: containerd + runc

```bash
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
```

**Critical edit** — set the systemd cgroup driver:

```toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

This **must match** the kubelet's cgroup driver (which kubeadm sets to `systemd` by default in 1.22+). Mismatched drivers → pods stuck `CreateContainerError`.

Also set the **pause image** to match what kubeadm expects:

```toml
[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"
```

```bash
sudo systemctl enable --now containerd
sudo systemctl status containerd
```

Verify:

```bash
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock info | head -20
```

`crictl` is the CRI test client — it talks the same gRPC the kubelet talks. Useful when kubelet is misbehaving.

Quick `crictl` config so you don't pass the endpoint every time:

```bash
sudo tee /etc/crictl.yaml <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
EOF
```

---

## 4. Install kubeadm, kubelet, kubectl

Pin a specific minor (don't follow `latest` — version skew between control plane and kubelet is bounded).

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl     # don't auto-upgrade
sudo systemctl enable --now kubelet
```

The kubelet will be in a crash loop until `kubeadm init` (or `kubeadm join`) gives it a config — that's expected.

### The kubelet systemd unit

```bash
systemctl cat kubelet
```

You'll see:

```ini
# /lib/systemd/system/kubelet.service
[Unit]
Description=kubelet: The Kubernetes Node Agent
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/kubelet
Restart=always
StartLimitInterval=0
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Plus a kubeadm drop-in:

```ini
# /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf"
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
EnvironmentFile=-/var/lib/kubelet/kubeadm-flags.env
EnvironmentFile=-/etc/default/kubelet
ExecStart=
ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
```

The `ExecStart=` line that's empty is a systemd trick to *clear* the previous one before redefining it — common gotcha when patching.

After any change:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
sudo journalctl -u kubelet -f       # the most-used debugging command on day one
```

---

## 5. HA control plane

### 5a. The VIP

You need one IP that always points to a healthy apiserver. Two common patterns:

**Pattern A: keepalived + haproxy on the CP nodes themselves**

Two layers:

- **keepalived** does VRRP between the 3 control plane nodes — one is master, holds the VIP (`10.0.0.10`) on its interface.
- **haproxy** on every CP node listens on `:8443` (or the VIP's `:6443`) and round-robins TCP to the 3 apiservers on `:6443`.

Why both? VRRP gives you fast failover of the IP itself; haproxy gives you load balancing across all 3 apiservers (so you're not pinning all traffic to one). Health-check backends with `option httpchk GET /healthz`.

**Pattern B: kube-vip**

A single static pod on each CP node. Does VRRP/ARP and L4 load balancing in one binary. Modern, kubeadm-friendly. Recommended for greenfield.

```yaml
# /etc/kubernetes/manifests/kube-vip.yaml — created BEFORE kubeadm init
apiVersion: v1
kind: Pod
metadata:
  name: kube-vip
  namespace: kube-system
spec:
  ...   # see kube-vip docs; runs ARP+haproxy
```

### 5b. kubeadm init on the first CP node

```bash
sudo kubeadm init \
  --control-plane-endpoint "10.0.0.10:6443" \
  --upload-certs \
  --pod-network-cidr "10.244.0.0/16" \
  --service-cidr "10.96.0.0/12" \
  --apiserver-advertise-address "10.0.0.11"
```

What `kubeadm init` does, in order:

1. **Preflight checks** — kernel modules, swap, ports, runtime version.
2. **Generate certs** in `/etc/kubernetes/pki/`:
   - `ca.crt/key` (cluster root CA)
   - `apiserver.crt/key` (with SANs for VIP + node IP + `kubernetes.default.svc`)
   - `apiserver-kubelet-client.crt/key` (for apiserver → kubelet)
   - `front-proxy-ca` and `front-proxy-client` (aggregation layer)
   - `etcd/ca`, `etcd/server`, `etcd/peer`, `etcd/healthcheck-client`
   - `sa.pub/key` (ServiceAccount JWT signing key — RSA, **not** a cert)
3. **Generate kubeconfigs** in `/etc/kubernetes/`: `admin.conf`, `kubelet.conf`, `controller-manager.conf`, `scheduler.conf`.
4. **Write static pod manifests** to `/etc/kubernetes/manifests/`:
   - `etcd.yaml`
   - `kube-apiserver.yaml`
   - `kube-controller-manager.yaml`
   - `kube-scheduler.yaml`
5. **kubelet picks up static pods** — within ~10 s, etcd then apiserver come up. The control plane is bootstrapping itself as static pods on its own kubelet.
6. **Mark the node** as a control plane (label + taint `node-role.kubernetes.io/control-plane:NoSchedule`).
7. **Install `kube-proxy` and CoreDNS** as Deployments (after the API is up).
8. **Print join commands** for other CP nodes and workers.

The `--upload-certs` flag uploads the CA cert/key into a TTL'd `Secret` so other CP nodes can pull them with `--certificate-key`.

### 5c. Join the other CP nodes

```bash
sudo kubeadm join 10.0.0.10:6443 \
  --token <bootstrap-token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <key-from-init>
```

Each CP node becomes a new etcd member (stacked etcd) and runs its own apiserver/controller-manager/scheduler.

### 5d. Join workers

```bash
sudo kubeadm join 10.0.0.10:6443 \
  --token <bootstrap-token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

A worker `kubeadm join` does:

1. TLS bootstrap (the kubelet uses the bootstrap token to request its own client cert from the apiserver via `certificates.k8s.io`).
2. Writes `/etc/kubernetes/kubelet.conf` (the long-lived kubeconfig).
3. Starts kubelet → kubelet registers a Node object → CoreDNS / CNI etc. pods can land.

### 5e. Get the kubeconfig

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes
# nodes will be NotReady until you install a CNI
```

---

## 6. Add-ons

### 6a. CNI (pick one)

**Calico** (most common on-prem default):

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

**Cilium** (eBPF, can replace kube-proxy):

```bash
cilium install --version 1.15.0 --set kubeProxyReplacement=true
```

After CNI is installed, nodes go to `Ready`, and CoreDNS pods (which were `Pending` because there was no pod network) start.

See [07-cni-deep-dive.md](07-cni-deep-dive.md) for what each one does internally.

### 6b. MetalLB (LoadBalancer for on-prem)

Without a cloud provider, `Service type: LoadBalancer` stays `pending` forever. MetalLB fixes that.

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.0/config/manifests/metallb-native.yaml
# then create an IPAddressPool and L2Advertisement (or BGPAdvertisement)
```

See [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md) for L2 vs BGP and how external clients learn the IP.

### 6c. Ingress controller

Pick one of: ingress-nginx, HAProxy ingress, Traefik, Contour. Install via Helm; expose its Service as `LoadBalancer` (MetalLB picks an IP) or `NodePort`.

### 6d. Storage

On-prem you usually want:

- **local-path-provisioner** for non-replicated test workloads.
- **Rook-Ceph** or **Longhorn** for replicated block/file storage.
- **NFS subdir provisioner** for legacy NFS exports.

All of these are CSI drivers — `kubectl get csidrivers` to see what's installed.

### 6e. Monitoring / logging

- **kube-prometheus-stack** Helm chart — Prometheus + Grafana + node-exporter + kube-state-metrics + alertmanager.
- **Loki** or **EFK** for logs.
- **metrics-server** is a separate, smaller component, required for HPA and `kubectl top`. Install it explicitly:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

---

## Verifying everything works

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get cs                       # componentstatuses (deprecated but still useful)
kubectl get --raw='/readyz?verbose'  # detailed control plane health
kubectl get --raw='/livez?verbose'

# from inside the cluster:
kubectl run busybox --rm -it --image=busybox -- sh
# / # nslookup kubernetes.default.svc.cluster.local
# / # wget -qO- http://nginx.default.svc.cluster.local
```

---

## Common day-1 failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| kubelet keeps crashing after `kubeadm init` | Cgroup driver mismatch | `SystemdCgroup = true` in containerd, restart containerd, restart kubelet |
| `failed to get sandbox image "registry.k8s.io/pause:3.X"` | Air-gapped / wrong pause image | Pre-pull, set `sandbox_image` in containerd config |
| Nodes stuck `NotReady` | No CNI | `kubectl apply` Calico/Cilium |
| CoreDNS in `CrashLoopBackOff` with "loop" detected | CoreDNS pointed at itself via host's `/etc/resolv.conf` | Configure `forward . /etc/resolv.conf` upstream resolvers explicitly |
| `bootstrap-kubelet.conf` doesn't exist | Trying to start kubelet before `kubeadm init`/`join` | Expected; ignore until kubeadm runs |
| `etcd has no leader` after reboot | Clock skew | chrony, then restart etcd pods |

We expand failure modes in [15-troubleshooting-cheatsheet.md](15-troubleshooting-cheatsheet.md).

---

## Cheat-sheet of systemd / systemctl commands you'll actually use

```bash
# kubelet lifecycle
systemctl status kubelet
systemctl restart kubelet
journalctl -u kubelet -f
journalctl -u kubelet --since "10 min ago"

# containerd
systemctl status containerd
journalctl -u containerd -f

# After editing any unit drop-in
systemctl daemon-reload

# Show effective config of the kubelet unit
systemctl cat kubelet

# Check what static pods are running (kubelet's own list)
ls /etc/kubernetes/manifests/
crictl pods | grep -E 'etcd|kube-apiserver|kube-controller|kube-scheduler'
```

---

## Cross-references

- Why these systemd / cgroup choices: [13-systemd-cgroups-runtime.md](13-systemd-cgroups-runtime.md)
- What's actually inside the static pods you just created: [03-control-plane-internals.md](03-control-plane-internals.md)
- How clusters are auto-provisioned for many customers: [05-cluster-provisioning-for-customers.md](05-cluster-provisioning-for-customers.md)
- LoadBalancer IPs without a cloud provider: [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
