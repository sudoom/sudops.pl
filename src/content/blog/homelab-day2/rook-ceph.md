---
title: 'Rook-Ceph: Replicated NVMe Storage on Three Nodes'
description: 'Rook-Ceph on a 3-node bare-metal OKD cluster: OpenShift SCCs, host networking on the 10G backnet, the CSI-on-SDN trap, and where it ended up.'
date: 2026-12-10
tags: ['homelab', 'okd', 'kubernetes', 'ceph', 'rook', 'storage', 'gitops']
authors: ['vd']
order: 4
---


[ArgoCD](/blog/homelab-day2/bootstrap) deploys, [cert-manager](/blog/homelab-day2/cert-manager) handles TLS, and the [storage network](/blog/homelab-day2/storage-network) gives every node a 10GbE path on VLAN 10. The last piece of Day 2 is storage: a replicated block pool on the NVMe drives, so everything that comes after it has somewhere to put data.

This post is the build, including the first thing that broke. Rook-Ceph on three nodes that are also the control plane has no spare capacity to hide mistakes in.

:::note[Versions]
I built this on Rook v1.19.3 with Ceph Squid 19.2.3, and the config blocks below show that build's settings in today's chart layout. The cluster now runs Rook v1.21.1 and Ceph Tentacle 20.2.5. [Where it ended up](#rook-ceph-where-it-ended-up) says what changed. The upgrade has its own post, coming soon.
:::

## Hardware

Three identical nodes, each control plane and worker at once. The OKD console shows 16 cores and about 125 GiB of RAM per node. Each has one NVMe drive for Ceph (500 GB PNY CS1030 consumer drives at the time, since swapped for Samsung PM9A1; 476.9 GiB each as Ceph sees them) and an OS disk on a different bus. Replication runs over the storage network from the previous post:

| Node | Frontend IP (1G) | Storage IP (10G, VLAN 10) |
|---|---|---|
| node4.okd.sudops.pl | 192.168.1.7 | 192.168.10.2 |
| node5.okd.sudops.pl | 192.168.1.8 | 192.168.10.3 |
| node6.okd.sudops.pl | 192.168.1.9 | 192.168.10.4 |

![OKD Nodes table: three control-plane and worker nodes, 16 cores and 125.5 GiB each](./day2-ceph-nodes.png)

Why Ceph at all, and not a NAS with Longhorn or a TrueNAS box, is in the [storage design post](/blog/homelab-design/storage): this is a hyperconverged build, so storage lives on the same nodes as the workloads. That design has two tiers. This post builds the first one, a replicated NVMe pool. The HDD tier comes later, in the Storage series.

## Sync-wave layout

Everything goes through ArgoCD with the [app-of-apps pattern](/blog/homelab-day2/bootstrap) and sync waves. The order that matters:

```
Wave 0  →  Node labels (failure domains), kubelet config
Wave 1  →  Rook-Ceph operator
Wave 2  →  Storage network (NMState NNCPs)
Wave 3  →  CephCluster, toolbox, block pool, StorageClass, dashboard Route
Wave 5+ →  everything that wants a PVC
```

The operator has to be running before a CephCluster can exist, and the StorageClass has to exist before anything asks for a PVC. In the build I describe here, the pool and StorageClass were their own app one wave later. They live in the cluster chart now.

## The operator, and OpenShift's SCCs

The operator is the official `rook-ceph` Helm chart as a subchart. Three values on top of the defaults:

```yaml
# components/operators/rook-ceph/values.yaml
rook-ceph:
  # OpenShift requires privileged hostPath access
  hostpathRequiresPrivileged: true
  # Operator on host network; also sets allowHostNetwork on the rook-ceph SCC
  useOperatorHostNetwork: true
  monitoring:
    enabled: true
```

Two values are for OpenShift. The third turns on metrics. The namespace gets privileged pod-security labels, plus one that is easy to miss:

```yaml
# components/operators/rook-ceph/templates/namespace.yaml
metadata:
  name: rook-ceph
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/warn: privileged
    openshift.io/cluster-monitoring: "true"
```

`openshift.io/cluster-monitoring: "true"` is what makes OpenShift's Prometheus scrape ServiceMonitors in the namespace. Without it, the Ceph metrics go nowhere. It was there from day one, so the cluster's built-in Prometheus scraped Ceph from the first week.

### Pod security labels are not enough

The labels let pods *ask* for privileged contexts. On OpenShift each ServiceAccount also needs RBAC access to a SecurityContextConstraint. The Rook chart ships its own `rook-ceph` SCC and binds it to the accounts it manages: the operator, OSDs, mgr and so on.

It misses two. The `default` account in `rook-ceph` (the CSI plugin pods Rook creates use it) and `rook-ceph-tools`, the toolbox, which runs on host networking. They need a binding of their own:

```yaml
# components/operators/rook-ceph/templates/scc-rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: rook-ceph-scc-extra
rules:
  - apiGroups: ["security.openshift.io"]
    resources: ["securitycontextconstraints"]
    resourceNames: ["rook-ceph"]
    verbs: ["use"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: rook-ceph-scc-extra
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: rook-ceph-scc-extra
subjects:
  - kind: ServiceAccount
    name: default
    namespace: rook-ceph
  - kind: ServiceAccount
    name: rook-ceph-tools
    namespace: rook-ceph
```

Without it the toolbox sits in `CreateContainerConfigError` and the CSI plugin pods fail with `unable to validate against any security context constraint`. The toolbox error doesn't mention SCC at all, which is why it cost me time. My first attempts at this were custom SCCs of my own. Deleting them and using the ones the chart ships was the fix.

## The CephCluster on the 10G backnet

The CephCluster CR is where the network decisions live. There were two of them.

### Where the daemons live

Rook offers three options:

- **Pod network**, the default. Every Ceph daemon gets a pod IP and Ceph traffic runs on the OVN SDN with everything else. The 10G VLAN from the last post would sit unused. It is the easy start, and every pod, CSI included, can reach every daemon.
- **Host networking.** Daemons bind to node IPs, so they can sit on the 10G interface directly. No extra CNI, nothing between Ceph and the NIC. The catch: whatever talks to Ceph has to reach those node IPs.
- **Multus.** Ceph gets a dedicated network attachment, which is built for isolation and multi-tenant setups. Here it would put Ceph on the same 10G NIC through macvlan, and the host kernel, which is the RBD client, would need bolting back onto that network.

I picked host networking. I did try Multus later; that's its own post in the Storage series.

### One network or two

Ceph knows two networks. The *public* network is for clients: they talk to the mons, the mgrs and the front side of the OSDs. The *cluster* network is optional and carries only OSD-to-OSD traffic: replication, recovery and heartbeats.

A second network looks like free bandwidth for replication. The [Ceph network docs](https://docs.ceph.com/en/latest/rados/configuration/network-config-ref/) are less keen. With a cluster network, OSDs heartbeat on both networks and report a peer down if either fails. So a broken cluster network next to a working public one gives you OSDs that flap, marked down and up again. Their advice is to skip it unless you need the bandwidth.

I didn't need it. Only one of the two 10G ports is in use, so a second subnet would share the same NIC and add nothing but a second thing to break. My first values put both ranges on the same subnet, which in practice is one network on 10G. That bought one fast lane for clients and replication, no flapping mode, and Ceph data kept off the 1G front network. The nodes' primary IP is on the 1G frontend, so Rook's `network.addressRanges` pins Ceph to the backnet:

```yaml
# components/storage/ceph-cluster/templates/cephcluster.yaml (rendered)
network:
  provider: host
  addressRanges:
    public:
      - "192.168.10.0/24"   # 10G storage backnet
    cluster:
      - "192.168.10.0/24"
```

(This chart was later replaced by upstream's `rook-ceph-cluster` wrapper. More on that at the end.)

The cluster came up healthy, three mons and three OSDs. The dashboard showed the OSD addresses I wanted:

![OSD table in the Ceph dashboard: three NVMe OSDs, public and cluster addresses on 192.168.10.x](./day2-ceph-osds.png)

It looked right for two weeks, and it was wrong in a way I only found when provisioning started hanging.

### The trap: CSI clients live on the SDN

Creating a PVC makes the `csi-rbdplugin` controller pod call `CreateVolume`. That pod is a regular pod on the OVN software-defined network (`hostNetwork: false`). To create an RBD image it asks the mons for the OSD map, then connects to the OSDs at the addresses in that map.

The OSDs bind on `public_network`, which I had set to `192.168.10.0/24`. A pod on the SDN has no route to that subnet. It reaches the mons, because those happened to advertise on `192.168.1.x`, and then hangs forever trying to reach an OSD.

<!-- DIAGRAM: day2-ceph-csi-trap.png (ASCII sketch, redraw in Excalidraw; three panels stacked, BEFORE / FIRST FIX / NOW)

  BEFORE (the trap)
  ┌─ OVN SDN (pod network) ───────────────────────────────────────────────────┐
  │  [CSI controller pod]                                                     │
  └───┬───────────────────────────────┬───────────────────────────────────────┘
      │ ok                            │ ✗ no route to 192.168.10.0/24
  ┌───▼─ node4 / node5 / node6 ───────┴───────────────────────────────────────┐
  │ 1G  192.168.1.0/24 (grey)   [mon a/b/c] (advertised here)                 │
  │ 10G 192.168.10.0/24 VLAN 10 (thick teal)                                  │
  │     [osd.0] [osd.1] [osd.2]    [toolbox, hostNetwork] ══► OSDs  ok        │
  └───────────────────────────────────────────────────────────────────────────┘

  FIRST FIX
  ┌─ OVN SDN (pod network) ───────────────────────────────────────────────────┐
  │  [CSI controller pod]                                                     │
  └───┬───────────────────────────────────────────────────────────────────────┘
      │ ok, capped ~118 MB/s (1G)
  ┌───▼─ node4 / node5 / node6 ───────────────────────────────────────────────┐
  │ 1G  192.168.1.0/24 (grey)   [mon a/b/c]   [OSD public side]               │
  │ 10G 192.168.10.0/24 VLAN 10 (thick teal)                                  │
  │     [osd.0] ══ [osd.1] ══ [osd.2]   cluster network (replication), 10G    │
  └───────────────────────────────────────────────────────────────────────────┘

  NOW
  ┌─ node4 / node5 / node6 ───────────────────────────────────────────────────┐
  │ 1G  192.168.1.0/24 (grey)   [mon a/b/c]  ──► clients (thin, "map only")   │
  │                                                                           │
  │ [CSI controller pod]  hostNetwork: true, pod IP = node IP                 │
  │        ║ green                                                            │
  │        ▼                                                                  │
  │ 10G 192.168.10.0/24 VLAN 10 (thick teal) ═════════════════════════════════│
  │     [osd.0] [osd.1] [osd.2]   OSD public + cluster on the same lane       │
  └───────────────────────────────────────────────────────────────────────────┘
  Corner caption: "no Multus, no second NIC"

  Colours: ok = green arrow, ✗ = red X, 10G = thick teal, 1G = grey.
-->

What I saw was this:

```
ProvisioningFailed  rpc error: code = DeadlineExceeded desc = context deadline exceeded
ProvisioningFailed  rpc error: code = Aborted desc = an operation with the given Volume ID ... already exists
```

The second message sent me the wrong way. It looks like a CSI bug. It is the plugin's in-memory tracking saying "the previous `CreateVolume` for this ID is still running, I won't start another one". The first call never finished because TCP to `192.168.10.4:6800` timed out. I restarted CSI pods for a while, which is the documented answer to that error, before I understood the problem was below the CSI layer.

### Diagnosing it

Two commands made it obvious. The same operation, once from the toolbox and once from a CSI pod:

```bash
# From the toolbox pod (hostNetwork: true, so it has the 10G interface)
oc -n rook-ceph exec deploy/rook-ceph-tools -- rbd ls -p nvme-replicated
# returns instantly

# From the CSI plugin pod (SDN only)
oc -n rook-ceph exec rook-ceph.rbd.csi.ceph.com-ctrlplugin-... -c csi-rbdplugin -- \
  rbd ls -p nvme-replicated -m <mons> --id csi-rbd-provisioner.1 --key=<key> --debug-ms 1
# hangs, with:
#   conn(... v2:192.168.10.4:6800 ...) tick see no progress in more than 10000000 us
```

The toolbox is on the host network and reaches everything. The CSI pod reaches the mons and nothing else. `--debug-ms 1` was the most useful flag in this whole exercise: it prints the exact `v2:IP:PORT` the client is stuck on, and the IP was a `192.168.10.x` address the pod had no route to.

### The first fix: public network on the 1G front

The OSDs are reachable from the SDN if their public side is on a subnet the SDN can reach. That's the frontend:

```yaml
# components/storage/ceph-cluster/templates/cephcluster.yaml (rendered)
network:
  provider: host
  addressRanges:
    public:
      - "192.168.1.0/24"   # SDN-reachable, but only 1G
    cluster:
      - "192.168.10.0/24"  # OSD-to-OSD replication stays on 10G
```

Rook updates the Ceph config when you commit this, but it does **not** roll the daemons. The mons already advertised on `192.168.1.x`, so they were fine. The OSDs kept their old bind addresses until I restarted them, one at a time, waiting for `HEALTH_OK` in between:

```bash
for i in 0 1 2; do
  oc -n rook-ceph delete pod -l app=rook-ceph-osd,osd=$i
  until oc -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s | grep -q HEALTH_OK; do sleep 5; done
done
```

After that `ceph osd metadata` showed the new front address:

```
"front_addr": "[v2:192.168.1.7:6800/...,v1:192.168.1.7:6801/...]"
```

PVC bound, pod mounted, life was good. It also made public and cluster two different subnets, exactly the two-network setup the Ceph docs warn about. On paper, every client write now crosses a 1G NIC, which tops out around 118 MB/s. Replication stays on the 10G backnet, so recovery isn't affected.

I'm keeping this stage on purpose. It is the cluster as it ran for a while, and a later post in the Storage series benchmarks it properly. I'm not going to claim here how much the 1G link actually cost, because I measured that later and the answer wasn't what I expected.

:::note[Why not fix it properly right away?]
The textbook answer is Multus: give the CSI pods a second NIC on the storage network and move `public_network` back to the backnet. That is a real migration, with its own pitfalls, and I tried it. For now the point is the diagnosis: ask "who talks to the OSDs?" before picking the public subnet.
:::

## Failure domains, device names and resources

### Failure domains

Each node gets a topology label from a small chart in wave 0:

```yaml
# components/cluster-config/node-labels/values.yaml
nodes:
  - hostname: node4.okd.sudops.pl
    labels:
      topology.kubernetes.io/zone: fd-a
  - hostname: node5.okd.sudops.pl
    labels:
      topology.kubernetes.io/zone: fd-b
  - hostname: node6.okd.sudops.pl
    labels:
      topology.kubernetes.io/zone: fd-c
```

The pool uses `failureDomain: host`, with `size: 3` (`min_size: 2` comes from `osd_pool_default_min_size` in the cluster config). Ceph puts one replica on each node. With one node per zone, host and zone are the same thing here. One node can go down and the pool stays up in degraded mode, which is the point of the whole design.

### Positional device names

One OSD per node, and I named the device by its slot:

```yaml
# components/storage/rook-ceph-cluster/values.yaml
storage:
  useAllNodes: false
  useAllDevices: false
  nodes:
    - name: "node4.okd.sudops.pl"
      devices:
        - name: "/dev/nvme0n1"
    - name: "node5.okd.sudops.pl"
      devices:
        - name: "/dev/nvme0n1"
    - name: "node6.okd.sudops.pl"
      devices:
        - name: "/dev/nvme0n1"
```

I started with `/dev/disk/by-id/nvme-...`, which is the usual advice. It is keyed off the drive's serial, so it survives `nvme0` and `nvme1` swapping at boot. It also names one physical drive, so it changes the moment I replace that drive, and then values.yaml needs an edit.

Here every node has exactly one NVMe slot, and the OS lives on a different bus. So `/dev/nvme0n1` is always the right device. A replacement needs no change in Git. If a node ever gets two NVMe drives, the assumption breaks and I go back to by-id. For now positional is the smaller blast radius.

### Resources for small nodes

Three nodes with everything on them, so Ceph can't take whatever it likes:

```yaml
# components/storage/rook-ceph-cluster/values.yaml
resources:
  mon:
    requests: { cpu: "500m", memory: "1Gi" }
    limits: { memory: "2Gi" }
  mgr:
    requests: { cpu: "500m", memory: "512Mi" }
    limits: { memory: "1Gi" }
  osd:
    requests: { cpu: "1", memory: "5Gi" }
    limits: { memory: "6Gi" }
```

I also set `osd_memory_target` to 4 GiB, the floor I would accept for NVMe OSDs. Lower values mean more cache eviction and latency spikes. Ceph 19 defaults to 4 GiB anyway, so that line is gone from the values now.

The part that matters more is protecting the node itself. I reserve 3 GiB for the system with a `KubeletConfig`, so pods can't take the memory the kubelet, CRI-O and OVN need:

```yaml
# components/cluster-config/kubelet-config/templates/system-reserved.yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: system-reserved-increase
spec:
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/master: ""
  kubeletConfig:
    systemReserved:
      memory: "3Gi"
```

The `master` pool covers all three nodes, because they are control plane and worker. Applying it rolls the nodes one at a time through the Machine Config Operator, about ten minutes of churn the first time.

## Storage: one NVMe pool, replica 3

One pool, one default StorageClass:

```yaml
# components/storage/rook-ceph-cluster/values.yaml
cephBlockPools:
  - name: nvme-replicated
    spec:
      failureDomain: host
      deviceClass: nvme
      replicated:
        size: 3
        requireSafeReplicaSize: true
    storageClass:
      enabled: true
      name: ceph-nvme-block
      isDefault: true
      reclaimPolicy: Delete
      allowVolumeExpansion: true
      parameters:
        imageFormat: "2"
        imageFeatures: layering
        csi.storage.k8s.io/fstype: ext4
```

`deviceClass: nvme` ties the pool to the NVMe OSDs. That matters later when other drive types join the cluster. Making `ceph-nvme-block` the default means a PVC without a `storageClassName` lands on Ceph. I picked ext4 over XFS because it is simpler to debug and resize, and for my workloads there is no difference I can measure. (The block above is trimmed. The real StorageClass also lists the CSI secret names.) The design post called it `ceph-block-fast`. I named it after the device class instead, so a second class would get a matching name.

<!-- DIAGRAM: day2-ceph-layout.png (ASCII sketch, redraw in Excalidraw)

  ┌─ node4 (fd-a) ──────┐  ┌─ node5 (fd-b) ──────┐  ┌─ node6 (fd-c) ──────┐
  │ 192.168.10.2        │  │ 192.168.10.3        │  │ 192.168.10.4        │
  │ [mon-a]             │  │ [mon-b]             │  │ [mon-c]             │
  │ [osd.0]             │  │ [osd.1]             │  │ [osd.2]             │
  │  /dev/nvme0n1       │  │  /dev/nvme0n1       │  │  /dev/nvme0n1       │
  └────────▲────────────┘  └────────▲────────────┘  └────────▲────────────┘
  (plus 2 mgrs: active + standby, on any two nodes)
  ═════════╪════ 10G storage network, VLAN 10 (replication) ═╪═════════════
           │ replica               │ replica                 │ replica
  ┌────────┴───────────────────────┴─────────────────────────┴────────────┐
  │ CephBlockPool nvme-replicated                                         │
  │ size 3 · min_size 2 · failureDomain host · deviceClass nvme           │
  └───────────────────────────────────┬───────────────────────────────────┘
                                      │
                 ┌────────────────────┴─────────────────────────┐
                 │ StorageClass ceph-nvme-block (default, ext4) │
                 └─────────┬────────────────────────┬───────────┘
                           ▼                        ▼
                        [ PVC ]  ───────►  [ Pod ]
-->

## The dashboard

The Ceph dashboard runs on plain HTTP port 8080 inside the cluster, with TLS ended at the OpenShift router. A Route exposes it, and the wildcard certificate from the cert-manager post means no browser warning:

```yaml
# components/storage/rook-ceph-cluster/templates/dashboard-route.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: ceph-dashboard
  namespace: rook-ceph
spec:
  host: ceph.apps.okd.sudops.pl
  to:
    kind: Service
    name: rook-ceph-mgr-dashboard
  port:
    targetPort: http-dashboard
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

Edge termination is the one that works. I tried passthrough with the dashboard's own self-signed certificate (a browser exception every time) and re-encrypt (more moving parts than the problem deserves), and landed on plain edge. `insecureEdgeTerminationPolicy: Redirect` quietly upgrades `http://` to `https://`.

This is the cluster as I first built it, a few minutes after the dashboard came up:

![Ceph dashboard on a fresh cluster: Ceph 19.2.3 Squid, 3 hosts, 3 monitors, 3 OSDs, 2 pools, health OK](./day2-ceph-dashboard.png)

Alerts and Grafana came a few weeks later. They're in the Observability series.

## Checking it works

After anything that touches the network or the CSI drivers, I run two checks:

1. A throwaway PVC on the default StorageClass binds, and a pod mounts it. I delete both afterwards.
2. `ceph status` in the toolbox says `HEALTH_OK` with 3 OSDs up and in.

## Where it ended up

The cluster you'd build from my repo today is not the one above. About a month after the first build, after the Multus attempt (rolled back, its own post in the Storage series), I tore Rook down and rebuilt it from Git alone, as a test that the repo is the whole truth. The CephCluster now comes from upstream's `rook-ceph-cluster` chart, wrapped in `components/storage/rook-ceph-cluster/`.

**Host networking with address ranges, on the backnet again.** The first fix is gone. Both ranges are `192.168.10.0/24` again, so it's back to one network:

```yaml
# components/storage/rook-ceph-cluster/values.yaml
network:
  provider: host
  addressRanges:
    public:
      - "192.168.10.0/24"
    cluster:
      - "192.168.10.0/24"
  connections:
    requireMsgr2: true
```

`addressRanges` is not optional. Without it, Rook uses the node IP the kubelet registered, the 1G frontend address, and OSD traffic lands on the 1G NIC. With it, the OSDs bind to the interface with an address in the range. The mons still advertise the 1G address, which is fine: they only hand out the cluster map.

**The CSI controller on the host network.** The trap was that the controller pods sit on the SDN, so the fix that stuck moves them off it. With `hostNetwork: true` the controller has the node's IP and reaches the backnet directly. Since Rook 1.20 the CSI Driver comes from a separate chart, `ceph-csi-drivers`:

```yaml
# components/operators/rook-ceph/values.yaml
ceph-csi-drivers:
  drivers:
    rbd:
      controllerPlugin:
        # The OSDs bind the storage backnet (192.168.10.0/24). A ctrlplugin on
        # the pod network cannot reach them and every CreateVolume hangs.
        hostNetwork: true
        replicas: 2
```

The node plugin, which mounts volumes, was always on the host network, which is why mounts worked while provisioning didn't. In Rook 1.19 the operator setting (`CSI_ENABLE_HOST_NETWORK`) never reached the controller, so a small chart patched the Driver until the 1.20 upgrade. OVN-Kubernetes `routingViaHost: true` doesn't help: a pod can then reach a backnet address on its own node, but not on another.

**`requireMsgr2: true`.** Clients get the mons' v2 port, 3300, and new kernel RBD mappings use msgr2. Mappings made earlier keep the old protocol until they're remapped.

**Three bootstrap Jobs.** A rebuild should need no hand-typed `ceph` commands, so the chart sets Ceph's own internal state with idempotent Jobs once the cluster is up:

- **CSI caps.** On one rebuild `csi-rbd-provisioner` came up without its `osd` cap: mon auth worked, every write hung with the same "operation already exists" symptom. I never found the cause. The Job restates the full caps with `ceph auth caps`.
- **`pg_num` floor.** A new pool starts with one placement group and the autoscaler didn't raise it. The Job sets the NVMe pool to 128 if it is lower. Why 128 is in a later post.
- **`.mgr` CRUSH rule.** Ceph creates its `.mgr` pool on the default rule, which targets every drive type. With a second device class that puts manager PGs on the wrong drives, so the Job pins `.mgr` to the NVMe rule.

They look like clutter, and they are what lets the cluster rebuild itself.

### What a write actually does

A pod writes to a file. Its volume is a bind mount of an ext4 filesystem on `/dev/rbdN`, which the CSI node plugin mapped on the host when the volume was staged. The kernel RBD client on the node does the I/O, from the host network stack. **The pod's network is never on the storage path**: a volume is a mount, not a socket. That's why "pods can't reach 192.168.10.x" doesn't matter for RBD volumes. It matters for a pod that talks to storage itself, like an S3 client.

<!-- DIAGRAM: day2-ceph-write-path.png (ASCII sketch, redraw in Excalidraw)

 node5
 ┌───────────────┐
 │ pod           │  write("/data/x")      no pod network involved
 │ (OVN netns)   │
 └──────┬────────┘
        │ bind mount
        ▼
 ┌───────────────┐
 │ ext4 /dev/rbd0│  node5 kernel, mapped by csi-rbdplugin (hostNetwork)
 │ krbd/libceph  │  CRUSH: object → PG → primary OSD (computed locally)
 └──┬─────────┬──┘
    │ (1)     │ (2)        host network stack, not OVN
    ▼         ▼
 1G front   10G backnet 192.168.10.3 (VLAN 10)
    │          │
    ▼          │ (2) client write → primary OSD (msgr2)
 mons a/b/c    ▼
 192.168.1.7/8/9   ┌──────────────┐
 (map only)        │ primary OSD  │ e.g. osd.0 on node4, 192.168.10.2
                   └──┬────────┬──┘
                      │ (3)    │ (3)  replication, same backnet
                      ▼        ▼
                 replica    replica
                 node5      node6
                      └─ ack ──┘
                           ──► primary acks the client after 3 copies ──► write() returns

  Colours: (1) thin grey (1G), (2) and (3) thick teal (10G).
-->

Three kinds of traffic:

1. **Control.** The client keeps a session to one mon (msgr2, port 3300) for the cluster map and its updates. A few KB, over the 1G front network, since the mons are on 192.168.1.7/8/9.
2. **Data.** The client works out placement itself with CRUSH: object, placement group, primary OSD. No lookup. It sends the write to the primary over 10G.
3. **Replication.** The primary forwards the write to the two replica OSDs over the same backnet, and acks the client once every copy in the acting set (normally all three) is committed.

A read is only step 2, from the primary back to the client.

There is no "node5 pod, node6 PV". An RBD image is cut into 4 MiB objects spread across the pool's PGs, so every PV lives on all three nodes, and each OSD is primary for about a third of it.

| | Best case | Typical |
|---|---|---|
| Read | primary is local | 10G hop to a remote primary |
| Write | primary is local, plus 2 parallel 10G replications | 10G hop to the primary, plus 2 replications |

With size 3 on 3 hosts, every write crosses 10G. And because public and cluster share one subnet, steps 2 and 3 share the same NIC.

If a node's backnet NIC goes down, its OSDs are marked down and every RBD pod on it hangs. The 1G front network isn't harmless either: the mons live there, so when it blipped once, Ceph lost quorum and marked every OSD down until it came back.

Since every node holds a full copy, every read could be local. The kernel client can do that with `read_from_replica=localize`, which Ceph CSI calls read affinity and Rook turns on with `csi.readAffinity` in the CephCluster spec. It's not enabled here, and I haven't tested it on this Rook and kernel version yet.

## Lessons

1. **`public_network` is a question about clients, not bandwidth.** I picked the fastest network "because more bandwidth is better". CSI pods are clients of the cluster too. If the SDN can't reach the public network, provisioning dies with a misleading error. Before choosing the subnet, ask who talks to the OSDs.
2. **Host networking changes how you debug.** Daemons have node IPs, not pod IPs, so you debug from the node more than from the pod. `--debug-ms 1` tells you which `v2:IP:PORT` a client is stuck on, and that one line solved the whole CSI problem.
3. **Rook updates the config and does not restart daemons for a network change.** The config changes at the next reconcile, and mons and OSDs keep their old addresses until restarted. Roll them by hand, one at a time, and wait for `HEALTH_OK` between each.
4. **Isolating the storage network has a price.** A separate VLAN is worth the effort with three replicas. Just plan for the CSI pods up front: either give them a route, or put them on the host network.
5. **Don't trim upstream scripts you don't understand.** My first toolbox was a cut-down copy of upstream's, and I cut out the step that writes the keyring; the toolbox couldn't authenticate until I put it back. Today I use upstream's toolbox as is.

Day 2 ends here. The cluster has a GitOps pipeline, trusted certificates, a storage network and replicated block storage. That is a platform I can put workloads on.
