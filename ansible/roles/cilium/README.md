# cilium Role

## Purpose

Install and configure Cilium as the k3s cluster CNI, replacing Flannel. Required when `kube_vip_egress_enabled: true` (see `kube-vip` role) since egress gateway steering depends on `CiliumEgressGatewayPolicy`. This role owns the `CiliumEgressGatewayPolicy` CR (it is a Cilium CRD, only registered once the Helm chart is installed); the kube-vip role owns the corresponding egress LoadBalancer `Service`.

## Requirements

- k3s server(s) started with `--flannel-backend=none --disable-network-policy` (set via `k3s_server_extra_args` when `cilium_enabled: true` — see `ansible/roles/k3s-server`)
- Helm available on the control node (via `kubernetes.core.helm` collection)
- CNI decision (Flannel vs Cilium) MUST be made at initial cluster deployment. Migrating a live cluster from Flannel to Cilium requires a coordinated rolling restart of `k3s-server` on all control-plane nodes and cleanup of Flannel artifacts (interfaces, CNI config) — not automated by this role.

## Role Variables

```yaml
cilium_enabled: false                       # Master enable flag; replaces Flannel when true
cilium_version: ""                          # REQUIRED when enabled — pin the exact Cilium version (e.g. "v1.16.6" or "1.16.6"), no "latest"
cilium_namespace: "kube-system"
cilium_helm_repo: "https://helm.cilium.io/"
cilium_helm_release_name: "cilium"
cilium_helm_values: {}                       # Additional Helm values merged with role defaults
cilium_egress_gateway_enabled: false         # Sets egressGateway.enabled in Helm values; auto-set true when kube_vip_egress_enabled: true
cilium_cni_conf_path: "/var/lib/rancher/k3s/agent/etc/cni/net.d"  # k3s CNI config directory (source of truth)
cilium_cni_bin_path: "/var/lib/rancher/k3s/data/current/bin"       # k3s CNI binary directory (source of truth)
cilium_kubelet_cni_bin_path: "/var/lib/rancher/k3s/data/cni"       # Stable kubelet plugin lookup path
```

## Role Tasks

- Asserts `cilium_version` is set (fails fast otherwise)
- Adds the Cilium Helm repository
- Auto-enables `egressGateway.enabled` in Helm values when `kube_vip_egress_enabled: true` (kube-vip role)
- Installs/upgrades the Cilium Helm release, pinned to `cilium_version` (the official chart is versioned 1:1 with the Cilium app version, without a leading "v" — the role strips it automatically when resolving the chart version, so either "v1.16.6" or "1.16.6" works)
- Enforces k3s CNI paths via Helm values (`cni.confPath`, `cni.binPath`) for Cilium install and multus compatibility
- Reads runtime CRI CNI directories (`crictl info`) and, when they differ from k3s paths, bridges runtime lookups back to k3s artifacts via symlinks (single source of truth, no duplicated conflist files)
- Reconciles a symlink from `{{ cilium_kubelet_cni_bin_path }}/cilium-cni` to `{{ cilium_cni_bin_path }}/cilium-cni` only when the two paths differ
- Removes stale `10-flannel.conflist` files from common k3s CNI directories to avoid Multus auto-config selecting legacy Flannel bridge config after Cilium migration
- Defaults `bpf.vlanBypass: [0]` and `rollOutCiliumPods: true` when `multus_enabled: true` (see [VLAN Traffic for Multus Networks](#vlan-traffic-for-multus-networks))
- Waits for the Cilium DaemonSet to report all pods ready
- Restarts `kube-multus-ds` (when `multus_enabled: true`) so Multus re-autodetects the active primary CNI config
- Applies the `CiliumEgressGatewayPolicy` CR when `kube_vip_egress_enabled: true` (after the DaemonSet-ready wait, so the CRD is guaranteed to exist); uses `kube_vip_egress_*` variables owned by the kube-vip role and mirrored in `ansible/group_vars/all/kube-vip.yml`

**Note on CNI Plugin Discovery:** The k3s-server role (via k3s-common) configures containerd's PluginDirs to include `/var/lib/rancher/k3s/data/cni` during cluster initialization. This ensures pod sandbox creation can find all standard CNI plugins (loopback, host-local, bridge, bandwidth) at cluster startup, regardless of whether Flannel or Cilium is used. No additional symlink configuration is needed in this role.

## VLAN Traffic for Multus Networks

Cilium attaches BPF programs to its native devices (for example `bond0`) and
drops VLAN-tagged frames unless the VLAN is allowed. Multus macvlan networks
built on host VLAN interfaces (for example `camera`, VLAN 5 on `bond0`) send
tagged frames through those devices. Without an allowance, pod traffic on those
networks is dropped and DHCP fails with `sendto: no buffer space available`.

When `multus_enabled: true`, this role merges these defaults into
`cilium_helm_values`:

```yaml
rollOutCiliumPods: true   # Restart agents when Helm values change
bpf:
  vlanBypass: [0]         # Allow all VLAN-tagged traffic past the VLAN filter
```

Why `[0]` (all VLANs) is the default:

- Cilium does not enforce policy on Multus secondary interfaces, so filtering
  their VLANs adds no protection. VLAN traffic is controlled by the switch,
  router, and firewall.
- Cilium allows at most five VLAN interfaces per node in an explicit list
  (`allowed VLAN list is too big` otherwise). `[0]` has no limit.
- Cilium scans VLAN interfaces only at agent startup. With an explicit list,
  newly added VLANs need an agent restart; with `[0]` they work immediately.

### Explicit VLAN allowlist

To allow only specific VLAN IDs, set `bpf.vlanBypass` in
`cilium_helm_values`. Your value replaces the `[0]` default:

```yaml
cilium_helm_values:
  rollOutCiliumPods: true
  bpf:
    vlanBypass: [2, 3, 4, 5]
```

With an explicit list:

- List the VLAN ID of every host VLAN interface used by `multus_vlan_networks`
  (`ip -d link show dev <interface>` shows `vlan ... id <N>`).
- Keep the count at five or fewer VLAN interfaces per node; otherwise use `[0]`.
- After adding VLANs, rerun `cluster-core.yml --tags cilium` so agents restart
  and pick up the new interfaces.

Applying a changed value restarts Cilium agents, which briefly disrupts pod
networking. Apply during a maintenance window:

```bash
ansible-playbook -i <inventory> ansible/playbooks/cluster-core.yml --tags cilium
```

Reference: [Cilium VLAN 802.1q support](https://docs.cilium.io/en/stable/configuration/vlan-802.1q/)

## Dependencies

- k3s-server role (must be deployed first, with Flannel disabled when `cilium_enabled: true`)

## Example Playbook

```yaml
- hosts: k3s_servers[0]
  roles:
    - role: cilium
```

## Verification

```bash
kubectl get pods -n kube-system -l k8s-app=cilium
kubectl get ciliumegressgatewaypolicies  # if egress gateway enabled
```
