# Multus CNI Role

Deploys [Multus CNI](https://github.com/k8snetworkplumbingwg/multus-cni) as a thick plugin DaemonSet on k3s, enabling pods to attach to multiple networks (e.g. VLAN-based secondary interfaces).

## Features

- Thick plugin DaemonSet (no file copies or symlinks on nodes)
- k3s-compatible CNI conf/bin directories (`/var/lib/rancher/k3s/agent/etc/cni/net.d`, `/var/lib/rancher/k3s/data/current/bin`)
- DHCP daemon DaemonSet for DHCP-based IPAM on secondary networks
- NetworkAttachmentDefinitions with DHCP, host-local, or static IPAM
- Idempotent convergence (safe to re-run)

## Requirements

- k3s cluster provisioned via `cluster-core.yml`
- For DHCP IPAM: a DHCP server reachable on the target VLAN

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `multus_enabled` | `false` | Enable/disable the entire multus role |
| `multus_namespace` | `kube-system` | Namespace for multus DaemonSets and RBAC |
| `multus_kubeconfig` | `/etc/rancher/k3s/k3s.yaml` | Path to kubeconfig for kubectl commands |
| `multus_image` | `ghcr.io/k8snetworkplumbingwg/multus-cni` | Multus thick plugin container image |
| `multus_version` | `v4.3.0-thick` | Multus image tag (thick plugin variant) |
| `multus_cni_config_version` | `0.3.1` | CNI config format version rendered in Multus configuration |
| `multus_cni_conf_dir` | `/var/lib/rancher/k3s/agent/etc/cni/net.d` | k3s CNI config directory |
| `multus_cni_bin_dir` | `/var/lib/rancher/k3s/data/current/bin` | k3s CNI binary directory |
| `multus_log_level` | `error` | Multus log verbosity |
| `multus_log_to_stderr` | `true` | Log to stderr instead of file |
| `multus_requests_cpu` / `multus_limits_cpu` | `100m` / `""` | Multus daemon CPU; `""` omits the limit to avoid burst throttling (QoS becomes Burstable) |
| `multus_requests_memory` / `multus_limits_memory` | `128Mi` / `256Mi` | Multus daemon memory |
| `multus_dhcp_daemon_enabled` | `true` | Deploy DHCP daemon DaemonSet |
| `multus_dhcp_daemon_requests_cpu` / `multus_dhcp_daemon_limits_cpu` | `10m` / `100m` | DHCP daemon CPU; `""` omits the limit |
| `multus_dhcp_daemon_requests_memory` / `multus_dhcp_daemon_limits_memory` | `32Mi` / `64Mi` | DHCP daemon memory |
| `multus_dhcp_daemon_image` | `alpine:3` | Container image for DHCP daemon initContainer and main container (requires shell + wget) |
| `multus_cni_plugins_version` | `v1.9.1` | CNI plugins release version — initContainer downloads tarball from GitHub |
| `multus_vlan_networks` | `[]` | List of VLAN network definitions (see below) |

## Reviewing CNI Config Version Updates

`multus_cni_config_version` is a CNI **specification** version, not a Multus,
CNI library, or CNI plugins release version. Before changing it:

- Confirm selected version is a published CNI spec version and is supported by
  the deployed `multus-shim` and k3s/containerd runtime. CNI spec 1.1.0 adds
  the `STATUS` command, so verify plugin support when using that spec or newer.
- Check the shim's supported spec versions, not just its CNI library version.
  Multus `v4.3.2-thick` [pins CNI library `v1.3.0`](https://github.com/k8snetworkplumbingwg/multus-cni/blob/v4.3.2/go.mod),
  whose supported spec versions end at `1.1.0`. The shim accepts `STATUS` for
  configs at `1.1.0` or newer only when it supports the configured version.
  See the [shim dispatcher](https://github.com/containernetworking/cni/blob/v1.3.0/pkg/skel/skel.go#L315-L336)
  and [supported versions](https://github.com/containernetworking/cni/blob/v1.3.0/pkg/version/version.go#L25-L39).
- After applying the Multus role, verify generated `cniVersion` on every node
  in `00-multus.conf`, plus the Multus daemon ConfigMap and any
  NetworkAttachmentDefinitions.
- Confirm every node returns `Ready`, then check Kubernetes events and kubelet
  logs for `NetworkPluginNotReady` or CNI `STATUS` errors.

This cluster validated `1.1.0`. `1.1.2` is a CNI library release number, not a
supported spec version for this shim. Configuring it caused
`plugin version does not allow STATUS` and left all nodes `NotReady`; do not
assume a higher number is compatible.

## VLAN Network Definitions

Each entry in `multus_vlan_networks` creates a `NetworkAttachmentDefinition`:

```yaml
multus_vlan_networks:
  - name: storage-vlan        # NAD resource name
    namespace: default        # Kubernetes namespace (default: default)
    interface: eth0           # Host interface for macvlan
    vlan_id: 100             # VLAN tag (optional, omit for untagged)
    ipam_type: dhcp          # dhcp | host-local | static (default: dhcp)

  # Example
  - name: iot-vlan
    # Must match an interface that exists on every target node.
    # Using ens18 (same NIC as kube_vip_interface) avoids "Link not found" from macvlan.
    interface: ens18
    # Leave vlan_id unset unless the host already has a matching VLAN subinterface (e.g. ens18.10).
    ipam_type: dhcp          # dhcp (default) | host-local | static
```

### IPAM Types

#### DHCP (default)

Delegates IP assignment to an existing DHCP server on the VLAN. Requires the DHCP daemon DaemonSet (`multus_dhcp_daemon_enabled: true`).

```yaml
multus_vlan_networks:
  - name: mgmt-net
    interface: eth0
    vlan_id: 10
    ipam_type: dhcp
```

**How it works**: The DHCP daemon runs on every node and proxies DHCP requests from pods to the external DHCP server on the attached VLAN. No additional pod-level configuration is needed.

The host does not need to run a DHCP client or have its own IP address on that VLAN. Its interface must be up and able to pass DHCP traffic to a reachable DHCP server; the pod receives its own lease.

#### Host-local

Assigns IPs from a node-local subnet range. Requires `cidr`; `gateway` is optional.

```yaml
multus_vlan_networks:
  - name: storage-net
    interface: eth0
    vlan_id: 100
    ipam_type: host-local
    cidr: 10.10.100.0/24
    gateway: 10.10.100.1
```

#### Static

Assigns a fixed IP address. Requires `cidr`; `gateway` is optional.

```yaml
multus_vlan_networks:
  - name: fixed-ip-net
    interface: eth1
    vlan_id: 200
    ipam_type: static
    cidr: 10.10.200.5/24
    gateway: 10.10.200.1
```

## DHCP Daemon

The DHCP daemon DaemonSet runs the CNI `dhcp` binary on each node. It listens on a UNIX socket (`/run/cni/dhcp.sock`) and proxies DHCP requests from pods that use `"ipam": {"type": "dhcp"}` in their NetworkAttachmentDefinition to the external DHCP server on the VLAN.

The `dhcp` binary is **not bundled with k3s**. This role deploys a DaemonSet with an **initContainer** that downloads the binary from the [containernetworking/plugins](https://github.com/containernetworking/plugins/releases) GitHub release (pinned to `multus_cni_plugins_version`), extracts only the `dhcp` binary, and installs it into the k3s CNI bin dir. **Ansible does NOT install any binaries on nodes** — the entire lifecycle is managed by the DaemonSet (per R-016).

The daemon uses `alpine:3` by default since the initContainer requires `wget` and `tar` to download and extract the tarball.

### Enabling/Disabling

```yaml
# Enable (default) — deploys the DaemonSet
multus_dhcp_daemon_enabled: true

# Disable — removes the DaemonSet if previously deployed
multus_dhcp_daemon_enabled: false
```

Setting `multus_dhcp_daemon_enabled: false` and re-running the playbook will cleanly remove the DaemonSet. This is useful if all your VLAN networks use host-local or static IPAM.

### Prerequisites for DHCP

- A DHCP server must be reachable on the VLAN network
- The host interface (e.g. `eth0.100`) must be able to pass DHCP traffic
- VLAN interfaces should already exist on the host (typically configured outside this role)

## Usage

### Enable multus in group_vars

```yaml
# ansible/group_vars/all/multus.yml (or inventory group_vars)
multus_enabled: true

multus_vlan_networks:
  - name: iot-vlan
    # Must match an interface that exists on every target node.
    # Using ens18 (same NIC as kube_vip_interface) avoids "Link not found" from macvlan.
    interface: ens18
    # Leave vlan_id unset unless the host already has a matching VLAN subinterface (e.g. ens18.10).
    ipam_type: dhcp          # dhcp (default) | host-local | static
  - name: iot-vlan-2
    interface: eth0
    vlan_id: 50
    ipam_type: dhcp
  - name: storage-vlan
    interface: eth0
    vlan_id: 100
    ipam_type: host-local
    cidr: 10.10.100.0/24
    gateway: 10.10.100.1
```

### Deploy

```bash
ansible-playbook -i inventories/production ansible/playbooks/cluster-addons.yml
```

### Attach a pod to a secondary network

Add the `k8s.v1.cni.cncf.io/networks` annotation to your pod spec:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  annotations:
    k8s.v1.cni.cncf.io/networks: default/iot-vlan
spec:
  containers:
    - name: app
      image: my-app:1.0.0
```

The pod will receive its primary interface from the active primary CNI (Cilium in this cluster) and a secondary interface (`net1`) attached to the specified VLAN with an IP assigned via the configured IPAM method.

### Verify

```bash
# Check multus DaemonSet
kubectl get ds -n kube-system kube-multus-ds

# Check DHCP daemon
kubectl get ds -n kube-system multus-dhcp-daemon

# List NetworkAttachmentDefinitions
kubectl get net-attach-def -A

# Check pod secondary interface
kubectl exec my-app -- ip addr show net1
```

## Smoke Test

The smoke test validates the DHCP daemon and runs one pod for each deployed DHCP
NAD and Kubernetes node pair, including control-plane nodes. It binds pods
directly to the nodes reported by Kubernetes, so scheduling taints and cordons
do not exclude nodes. Host-local and static IPAM networks are not tested.

```bash
ansible-playbook -i ansible/default-inventory.yml \
  -i ../ansible-k3s-cluster-ops/ansible/inventories/test-cluster \
  tests/ansible/smoke/multus-dhcp-test.yml
```

### Inventory Requirements

The playbook runs `kubectl` on `k3s_servers[0]` using the cluster's kubeconfig.
Worker nodes need not be listed in the Ansible inventory for the test to cover
them.

### Preconditions

- Cluster provisioned with `cluster-core.yml`
- `cluster-addons.yml` run with `multus_enabled: true` and at least one VLAN network using `ipam_type: dhcp`
- Each DHCP VLAN must have a working host interface and a reachable DHCP server on every node

### What It Validates

- DHCP daemon DaemonSet is fully ready
- At least one deployed NAD declares DHCP IPAM in its inline CNI configuration
- Each node/NAD pair gets a DHCP-assigned IP on `net1` for that NAD
- The DHCP daemon's `install-cni-plugins` initContainer completed (R-016), the
  CNI binaries exist, and no download artifacts remain (checked on one daemon pod)

All test pods share a four-minute readiness deadline. The playbook prints a
final pass/fail summary with an aligned table of node/NAD pairs, test pods,
results, phases, and assigned IPs. The same task fails the playbook if the
test did not pass. On a readiness failure, the playbook also prints namespace
warning events. Test namespace and pods are removed after success or failure.

### Troubleshooting DHCP on Cilium-managed VLAN trunks

If the DHCP daemon logs `sendto: no buffer space available`, run
`cilium-dbg bpf metrics list` in the Cilium agent on the node running the test
pod. If `VLAN traffic disallowed by VLAN filter` increases on egress during DHCP
retries, Cilium is dropping the tagged frames before they reach the DHCP server.

When `multus_enabled: true`, the Cilium role defaults to
`bpf.vlanBypass: [0]` (all VLANs bypass the filter) and
`rollOutCiliumPods: true`. If drops persist:

- Confirm Cilium was reapplied after Multus was enabled:
  `kubectl -n kube-system get cm cilium-config -o jsonpath='{.data.vlan-bpf-bypass}'`
  should print `0` (or your explicit IDs).
- If you set an explicit `cilium_helm_values.bpf.vlanBypass` list, confirm it
  includes the VLAN ID of the NAD's host interface
  (`ip -d link show dev <interface>`). Cilium reads VLAN interfaces only at
  startup, so VLANs added later need an agent restart.

Reapply `cluster-core.yml --tags cilium` with the cluster's usual inventories
during a maintenance window. Wait for the Cilium and Multus DaemonSets to be
ready, then rerun the DHCP smoke test. See the cilium role README,
"VLAN Traffic for Multus Networks", for details and the explicit allowlist.
