# 15 - Troubleshooting Cheatsheet

A symptom-to-cause flow for the failures you'll actually see in production. Each section: how to recognize, what to check, what to fix.

---

## The first three commands, always

For any pod problem:

```bash
kubectl describe pod <pod> -n <ns>                           # events at the bottom
kubectl logs <pod> -n <ns> --previous                        # logs of the prior container if it restarted
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail   # cluster-level events
```

For any node problem:

```bash
kubectl describe node <node>
journalctl -u kubelet -f
journalctl -u containerd -f
crictl ps -a                  # all containers, including exited
crictl pods                   # all sandboxes
```

For any apiserver / etcd issue:

```bash
kubectl get --raw='/livez?verbose'
kubectl get --raw='/readyz?verbose'
crictl logs $(crictl ps --name kube-apiserver -q)
crictl logs $(crictl ps --name etcd -q)
```

---

## Pod stuck `Pending`

Means the scheduler couldn't pick a node, or it picked one and the node hasn't started the pod yet.

```bash
kubectl describe pod <pod> -n <ns>
```

Look at `Events`:

| Message | Cause | Fix |
|---------|-------|-----|
| `0/N nodes are available: N Insufficient cpu` | No node has enough CPU/memory | Lower requests, scale cluster, evict less critical pods |
| `0/N nodes are available: N node(s) didn't match Pod's node affinity/selector` | nodeSelector/nodeAffinity don't match any node label | Fix labels or affinity |
| `0/N nodes are available: N had untolerated taint` | Pod doesn't tolerate the taint | Add toleration or remove taint |
| `0/N nodes are available: N pod has unbound immediate PersistentVolumeClaims` | PVC isn't bound, no matching PV / StorageClass / volume zone | Check PVC, StorageClass, CSI driver |
| `pod has unbound immediate PersistentVolumeClaims (volume node affinity conflict)` | PVC bound to a PV in a zone the pod can't go to | Recreate PVC with right StorageClass topology |
| No events at all | Scheduler isn't running | `kubectl get pods -n kube-system | grep scheduler` |
| `default-scheduler error while running 'PreFilter'` | Plugin error | Check scheduler logs |

---

## Pod stuck `ContainerCreating`

Scheduler picked a node; kubelet can't start the container yet.

```bash
kubectl describe pod <pod> -n <ns>
journalctl -u kubelet --since "5 min ago" | grep <pod>
```

Common causes:

| Symptom | Cause | Fix |
|---------|-------|-----|
| `failed to create pod sandbox: ... cni plugin not initialized` | CNI not installed or its DaemonSet pod down on this node | `kubectl get pods -n kube-system | grep -E 'calico|cilium|flannel'` and fix |
| `failed to pull image ... unauthorized` | imagePullSecret missing/wrong | Create or fix `kubernetes.io/dockerconfigjson` Secret, reference in pod |
| `failed to pull image ... timeout` | Registry unreachable, no internet | Check network, proxy env vars |
| `MountVolume.SetUp failed for volume X: ...` | CSI driver not running, NFS server down, secret missing | `kubectl get pods -n kube-system | grep csi`, check the CSI controller logs |
| `failed to start sandbox container ... runc: container_linux.go: ... no such file` | Old containerd, corrupt image | Restart containerd, re-pull image |
| `error reserving pod ... node has insufficient capacity for ephemeral-storage` | Pod requested ephemeral-storage that node doesn't have | Lower request or use a different node |
| Stuck > 5 min, kubelet logs show `PLEG is not healthy` | containerd wedged | Restart containerd: `systemctl restart containerd` (running pods survive due to shims) |

---

## Pod in `CrashLoopBackOff`

Container starts, dies, kubelet restarts it with backoff.

```bash
kubectl logs <pod> -n <ns>                  # current attempt
kubectl logs <pod> -n <ns> --previous       # last failed attempt - usually what you want
kubectl describe pod <pod> -n <ns>          # see lastState.terminated.reason
```

| `reason` | Meaning | Investigation |
|---------|---------|---------------|
| `OOMKilled` | Hit `limits.memory` | Lower memory usage or raise limit; check QoS class |
| `Error` with exit code 1 | App crashed | Read app logs (`--previous`) |
| `Error` exit 137 | SIGKILL by kubelet (probe failed too long, or eviction) | Check liveness probe config, memory pressure |
| `Error` exit 143 | SIGTERM, app didn't exit gracefully | Implement signal handling, check `terminationGracePeriodSeconds` |
| `Completed` exit 0 (loops) | App exited cleanly but immediately | Probably running as Job-style with `restartPolicy: Always` mistakenly |
| `ContainerStatusUnknown` | Runtime fault | Check containerd logs |

Liveness probe issue checklist:
- Is the probe URL/port correct (inside the container, not the host)?
- Is `initialDelaySeconds` long enough for app cold start?
- Is `timeoutSeconds` realistic (default 1s is often too short for slow apps)?
- Is `failureThreshold` reasonable (default 3 - so 3 failed probes kill the container)?

---

## Pod `Running` but `0/1 Ready`

Readiness probe failing.

```bash
kubectl describe pod <pod>          # look at Readiness section
kubectl exec <pod> -- curl -v localhost:8080/healthz   # mimic the probe
```

If the probe target works manually but kubelet says NotReady, check:
- Probe scheme (HTTP vs HTTPS).
- Probe port - it must match the container's actual listen port.
- Probe path with redirects (kubelet doesn't follow redirects).
- For exec probes, the binary must exist in the container.

---

## Node `NotReady`

```bash
kubectl describe node <node>           # look at Conditions
ssh <node>
systemctl status kubelet
journalctl -u kubelet -f --no-pager
```

| Condition | Meaning | Fix |
|-----------|---------|-----|
| `KubeletReady=False, Lease expired` | Lease not renewed for >40s; kubelet is dead/wedged | `systemctl restart kubelet` |
| `Ready=False reason=NetworkPluginNotReady` | CNI not initialized on this node | CNI agent pod down; check `kubectl logs -n kube-system <calico-node-pod>` |
| `MemoryPressure=True` | Node running out of memory | Pods getting evicted; scale, free up |
| `DiskPressure=True` | Node nodefs/imagefs full | Image GC, free disk |
| `PIDPressure=True` | PIDs exhausted | Lower pid limits per pod, find pid leak |
| `PLEG is not healthy` (in kubelet log) | Runtime not responding within 3 min | `systemctl restart containerd` |

---

## DNS failures inside pods

```bash
kubectl run dnstest --rm -it --image=busybox:1.28 -- sh
/ # nslookup kubernetes.default.svc.cluster.local
/ # nslookup google.com
/ # cat /etc/resolv.conf
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| `nslookup` from busybox can't resolve `kubernetes.default` | CoreDNS not running, or kube-dns Service has no endpoints | `kubectl get pods -n kube-system | grep coredns`; `kubectl get endpoints -n kube-system kube-dns` |
| CoreDNS in CrashLoopBackOff with "loop" | CoreDNS forwarding to itself | Forward to explicit upstream (1.1.1.1) instead of `/etc/resolv.conf` |
| 5-second pauses in DNS | Linux conntrack race for parallel A+AAAA | Install NodeLocal DNSCache; or `single-request-reopen` in pod's resolv.conf |
| External names slow but cluster names fast | `ndots:5` causing 4 NXDOMAINs first | NodeLocal DNSCache caches negatives; or lower ndots; or use FQDN with trailing dot |
| Some pods can resolve but others can't | NetworkPolicy blocking DNS | Allow egress to `kube-system`/`kube-dns` |
| `hostNetwork: true` pod can't resolve cluster names | Wrong dnsPolicy | Set `dnsPolicy: ClusterFirstWithHostNet` |

---

## Service unreachable from pods

```bash
# Verify the Service has endpoints
kubectl get endpoints my-svc -n my-ns
kubectl get endpointslices -n my-ns -l kubernetes.io/service-name=my-svc

# From inside a pod, test the path layer by layer
kubectl run test --rm -it --image=nicolaka/netshoot -- bash
# DNS:
nslookup my-svc.my-ns.svc.cluster.local
# ClusterIP:
nc -vz <cluster-ip> 80
# Direct pod IP:
nc -vz <pod-ip> 8080
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Endpoints` is empty | No pods match the Service `selector`, or all pods are NotReady | Check pod labels and readiness |
| Endpoints has IPs but `nc cluster-ip` hangs | kube-proxy not programming rules | `kubectl logs -n kube-system <kube-proxy-pod>`; on the node `iptables -t nat -L KUBE-SERVICES` |
| `nc` to ClusterIP works but DNS doesn't | CoreDNS down or pod's resolv.conf wrong | See DNS section |
| Works from same node, not from other nodes | CNI cross-node routing broken | `kubectl get pods -n kube-system | grep <cni>`; check BGP/VXLAN |
| LoadBalancer IP `<pending>` forever | No cloud-controller-manager and no MetalLB | Install MetalLB or set up a LB controller |

---

## Pod can't reach external internet

```bash
kubectl exec <pod> -- curl -v https://google.com
# vs from the host:
curl -v https://google.com
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Could not resolve host` | DNS broken (see DNS section) | Fix CoreDNS / forwarders |
| Resolves but timeout | Outbound NAT not configured | Check kube-proxy / CNI MASQUERADE rule on host: `iptables -t nat -L POSTROUTING -n` |
| Some external IPs work, others don't | Egress NetworkPolicy too tight | Add egress rule allowing internet |
| Works from one node, not another | Node routing/firewall asymmetry | Check `ip route`, host firewall on the failing node |

---

## etcd issues

```bash
crictl logs $(crictl ps --name etcd -q)
ETCDCTL_API=3 etcdctl --endpoints https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint status --cluster -w table

ETCDCTL_API=3 etcdctl ... member list -w table
ETCDCTL_API=3 etcdctl ... endpoint health --cluster
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| `etcdserver: request timed out` from apiserver | etcd slow disk or quorum loss | Check `etcd_disk_wal_fsync_duration_seconds`; verify all members up |
| One member shows `IS LEARNER` | Pending member promotion | `etcdctl member promote <id>` once it has caught up |
| `mvcc: database space exceeded` | Compaction not running, or no defrag | `etcdctl compact <rev>` then `etcdctl defrag` (one member at a time) |
| Frequent leader elections | Disk fsync latency too high | Move etcd to SSD, reduce other disk load |
| Cannot start: `existing data in directory ...` | Mismatched member ID after restore | Wipe data dir or use `--force-new-cluster` for single-member restore |

Backup (do this routinely):

```bash
etcdctl ... snapshot save /backup/etcd-$(date +%FT%T).db
etcdctl ... snapshot status /backup/etcd-*.db -w table
```

---

## Apiserver issues

```bash
crictl logs $(crictl ps --name kube-apiserver -q) --tail 200
kubectl get --raw='/livez?verbose'
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/metrics' | grep apiserver_request_duration_seconds_bucket | head
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| All `kubectl` commands hang | apiserver down, or VIP/LB unhealthy | Check static pod, check `:6443` connectivity |
| `Unable to connect to the server: x509: certificate has expired` | Cert expired (1-year default) | `kubeadm certs renew all` then restart static pods |
| `error dialing backend: ... connection refused` (on `kubectl exec`) | Apiserver can't reach kubelet `:10250` | Check node `--node-ip`, firewall |
| Slow response to LIST | Watch cache cold, or APF queue saturated | Check `apiserver_flowcontrol_*` metrics |
| 429 Too Many Requests | APF priority level rejecting | Find offending client (User-Agent in audit log), throttle or fix |

---

## Kubelet issues

```bash
journalctl -u kubelet -f --no-pager
journalctl -u kubelet --since "10 min ago" | grep -i error
systemctl status kubelet
ps -ef | grep kubelet
```

| Symptom | Cause | Fix |
|---------|-------|-----|
| `failed to start CRI runtime: not found` | containerd not running | `systemctl start containerd` |
| `failed to set sysctl: ... is a read-only file system` | Cgroup driver mismatch | Set `SystemdCgroup=true` in containerd, restart |
| `Unable to authenticate the request due to an error: ...` | kubelet client cert expired | Check `--rotate-certificates`; `kubeadm certs renew kubelet-client` |
| `Container runtime network not ready: NetworkPluginReady=false` | CNI agent missing | Reinstall CNI |
| OOMs of kubelet itself | No `kubeReserved` set, pods using all memory | Configure `kubeReserved` and `enforceNodeAllocatable=[pods]` |

---

## CrashLoopBackOff of a control-plane static pod

This is scary but recoverable.

```bash
ssh <cp-node>
crictl ps -a --name kube-apiserver
crictl logs <id>
cat /etc/kubernetes/manifests/kube-apiserver.yaml
```

Common causes:
- Bad flag added to the manifest. Edit the manifest, kubelet reconciles.
- Corrupt cert file under `/etc/kubernetes/pki/`.
- etcd dial fails - check etcd first.

Recovery: `mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/` to stop it, fix the issue, move it back. Don't delete - it's your only copy.

---

## "I just want a shell on a node" (when SSH is locked down)

```bash
kubectl debug node/<node> -it --image=ubuntu
# inside, you're in a pod with hostPID=true and a chroot to the host:
chroot /host
# now you have a host shell
```

Or for an existing pod that's missing tools:

```bash
kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container-name>
```

---

## Cluster-wide "what's wrong" checklist

```bash
# Are control-plane components healthy?
kubectl get pods -n kube-system

# Any nodes unhealthy?
kubectl get nodes -o wide
kubectl describe nodes | grep -E 'Conditions|Pressure'

# Recent events?
kubectl get events -A --sort-by=.lastTimestamp | tail -50

# Workloads with failures?
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded

# Crashing in the last 30 min?
kubectl get pods -A -o jsonpath='{range .items[?(@.status.containerStatuses[0].restartCount>0)]}{.metadata.namespace}/{.metadata.name} restarts={.status.containerStatuses[0].restartCount}{"\n"}{end}' | sort -k2 -t= -nr | head

# Endpoint slices with no addresses?
kubectl get endpointslices -A -o jsonpath='{range .items[?(@.endpoints==null)]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
```

---

## Useful one-liners

```bash
# Top resource consumers
kubectl top pods -A --sort-by=memory | head
kubectl top nodes

# Watch all events in one namespace
kubectl get events -n my-ns --watch

# Get the pause container PID for a pod
PID=$(crictl inspect $(crictl ps -p $(crictl pods --name <pod> -q) -q) | jq '.info.pid')
sudo nsenter -t $PID -n ip a              # pod's network namespace
sudo nsenter -t $PID -n tcpdump -i eth0   # tcpdump from inside pod's netns

# Force-delete a stuck-Terminating pod
kubectl delete pod <pod> --grace-period=0 --force

# Show effective kubelet config
kubectl proxy &
curl -sS http://localhost:8001/api/v1/nodes/<node>/proxy/configz | jq .

# Decode a Secret
kubectl get secret my-secret -o jsonpath='{.data.password}' | base64 -d

# Server-dry-run an apply (see what would change)
kubectl apply --dry-run=server -f manifest.yaml
kubectl diff -f manifest.yaml

# All resources in a namespace
kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n my-ns --ignore-not-found
```

---

## Cross-references

- Detailed component internals to know what to suspect: [03-control-plane-internals.md](03-control-plane-internals.md), [04-worker-plane-internals.md](04-worker-plane-internals.md)
- DNS-specific deep dive: [09-dns-in-kubernetes.md](09-dns-in-kubernetes.md)
- Network packet path debugging: [06-pod-to-pod-networking.md](06-pod-to-pod-networking.md)
- Service path debugging: [08-services-and-loadbalancing.md](08-services-and-loadbalancing.md)
