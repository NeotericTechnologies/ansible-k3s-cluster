# k3s Ansible Baseline Documentation

## Overview

This Ansible project provides production-ready automation for managing k3s Kubernetes clusters from initial provisioning through the complete lifecycle including configuration updates, node scaling, and version upgrades.

## Project Goals

- **Provision HA k3s clusters** with embedded etcd (3-node control-plane)
- **Update cluster configuration** idempotently via playbook re-runs
- **Scale nodes** up/down based on inventory changes
- **Upgrade k3s versions** with zero-downtime rolling updates
- **Deploy baseline add-ons** including cert-manager, multus, Rancher, monitoring

## Supported Environments

### Operating Systems

- **Debian 11 (Bullseye)** - Fully tested
- **Debian 12 (Bookworm)** - Fully tested
- **Ubuntu 20.04 LTS** - Supported
- **Ubuntu 22.04 LTS** - Supported

### System Requirements

**Control-Plane Nodes (k3s-servers):**
- 2 CPU cores minimum (4+ recommended for production)
- 4 GB RAM minimum (8+ GB recommended)
- 20 GB disk space for etcd and container images
- systemd init system
- NetworkManager or standard networking

**Worker Nodes (k3s-agents):**
- 2 CPU cores minimum
- 2 GB RAM minimum
- 20 GB disk space
- systemd init system

### Architecture Support

- **x86_64 (amd64)** - Primary target
- **ARM64 (aarch64)** - Supported for edge/embedded use cases

### Network Requirements

**Required Ports (must be open):**

Control-Plane Nodes:
- `6443/tcp` - Kubernetes API server
- `2379-2380/tcp` - etcd client/peer communication
- `10250/tcp` - Kubelet metrics
- `10251/tcp` - kube-scheduler
- `10252/tcp` - kube-controller-manager

Worker Nodes:
- `10250/tcp` - Kubelet API
- `8472/udp` - Flannel VXLAN overlay network (default CNI) or Cilium VXLAN when `cilium_enabled: true`
- `4240/tcp` - Cilium health checks (when `cilium_enabled: true`)
- `4244/tcp` - Cilium Hubble (when `cilium_enabled: true`)

kube-vip:
- ARP broadcasts for VIP failover (Layer 2 network)

### Cilium CNI and Egress Gateway

Cilium is an opt-in CNI that replaces Flannel when `cilium_enabled: true` (`ansible/roles/cilium`).
Enabling Cilium is required for the load-balanced egress gateway feature
(`kube_vip_egress_enabled: true`, `ansible/roles/kube-vip`), which combines a kube-vip HA
LoadBalancer VIP with a `CiliumEgressGatewayPolicy` to give the cluster a single, stable
outbound source IP. k3s MUST start with `--flannel-backend=none --disable-network-policy`
when Cilium is enabled. See [`ansible/roles/cilium/README.md`](../ansible/roles/cilium/README.md)
and [`ansible/roles/kube-vip/README.md`](../ansible/roles/kube-vip/README.md) for configuration
details.

**Internet Access:**
- Required for downloading k3s binaries (get.k3s.io)
- Required for pulling container images (docker.io, ghcr.io, registry.k8s.io)
- Air-gapped installations are NOT supported in this baseline

## Scale Assumptions

### Supported Cluster Sizes

- **Control-Plane:** 1-3 nodes
  - Single node: Development/testing only
  - Three nodes: Recommended HA configuration
  - Etcd quorum: Odd numbers preferred (1, 3, 5)

- **Workers:** 0-10 nodes
  - Designed for small-medium workloads
  - Can be scaled beyond 10, but performance testing recommended

### Scale Limitations

**NOT designed for:**
- Large-scale clusters (50+ nodes)
- Multi-datacenter deployments
- Edge computing fleets (100+ locations)
- High-throughput production workloads (1000+ req/s)

For larger scale requirements, consider:
- Rancher RKE2
- kubeadm-based clusters
- Managed Kubernetes services (EKS, AKS, GKE)

## Relationship to k3s-io/k3s-ansible

This project uses [k3s-io/k3s-ansible](https://github.com/k3s-io/k3s-ansible) as an upstream reference (per research decision R-005). Patterns from that project informed the structure of the `k3s-server`, `k3s-agent`, and `k3s-common` roles (host preparation, service installation, token handling). However, this project's roles supersede k3s-ansible directly because:

- Additional integrations are required (kube-vip DaemonSet, cert-manager, multus manifest-based deployment, Rancher, Synology CSI)
- k3s deployment compatibility constraints (no symlinks, no file copies, no path modification) require tighter control
- The playbook lifecycle (scale, upgrade, add-ons) extends beyond k3s-ansible's scope

The `ansible/requirements.yml` documents the `kubernetes.core` and `community.kubernetes` collections used in place of upstream role dependencies.

## Version Management Policy

- Canonical managed-component versions are defined in the corresponding component files under `ansible/group_vars/all/`.
- Avoid introducing duplicate hard-coded versions in role defaults or playbook command lines.
- Use inventory-scoped overrides when one environment needs different versions.

## HA Policy Variable Reference

Topology-aware HA targets are defined alongside corresponding component versions in `ansible/group_vars/all/` and can be overridden in inventory-scoped `group_vars/all.yml`.

| Component | Version Variable | HA Target Variable | Non-HA Default Variable |
|-----------|------------------|--------------------|-------------------------|
| k3s control-plane | `k3s_version` | `k3s_server_ha_min_replicas` | `k3s_server_non_ha_default_replicas` |
| kube-vip | `kube_vip_version` | `kube_vip_ha_min_replicas` | `kube_vip_non_ha_default_replicas` |
| cert-manager | `cert_manager_version` | `cert_manager_ha_min_replicas` | `cert_manager_non_ha_default_replicas` |
| multus | `multus_version` | `multus_ha_min_replicas` | `multus_non_ha_default_replicas` |
| Rancher | `rancher_version` | `rancher_ha_min_replicas` | `rancher_non_ha_default_replicas` |
| Prometheus | `kube_prometheus_stack_chart_version` | `rancher_monitoring_ha_min_replicas` | `rancher_monitoring_non_ha_default_replicas` |
| Traefik | n/a (k3s managed) | `traefik_ha_min_replicas` | `traefik_non_ha_default_replicas` |
| Synology CSI | `synology_csi_version` | `synology_csi_ha_min_replicas` | `synology_csi_non_ha_default_replicas` |
| csi-driver-nfs | `csi_nfs_version` | `csi_nfs_ha_min_replicas` | `csi_nfs_non_ha_default_replicas` |

## Explicit HA Expectation Matrix

| Component | Topology Trigger | HA Expectation |
|-----------|------------------|----------------|
| k3s control-plane service | `k3s_servers` count >= 3 | At least 3 ready control-plane nodes |
| kube-vip | `k3s_servers` count >= 3 and `kube_vip_enabled=true` | At least 2 available kube-vip pods |
| cert-manager | `cert_manager_enabled=true` in HA topology | At least configured HA target replicas |
| multus | `multus_enabled=true` in HA topology | At least configured HA target replicas |
| Traefik | `traefik_enabled=true` in HA topology | At least 2 available replicas |
| Rancher | `rancher_enabled=true` in HA topology | At least configured HA target replicas |
| Prometheus | `rancher_monitoring_enabled=true` in HA topology | At least configured target (one replica by default) |
| Synology CSI | `synology_csi_enabled=true` in HA topology | At least configured HA target replicas |

## Critical Subset Validation Procedure

Critical subset used for resilience validation:

- `k3s-control-plane`
- `traefik`

Validation workflow:

1. Ensure HA topology (`k3s_servers` count >= 3).
2. Start the intended single-node disruption separately, such as stopping or rebooting one server. The smoke playbook does not cause the disruption.
3. Run `tests/ansible/smoke/ha-disruption-test.yml` during that disruption window.
4. Use external probes from `critical_component_probes`.
5. Execute probe loop for the configured disruption window (default 10 minutes).
6. Calculate availability per component as successful requests / total requests.
7. Fail when any critical subset component falls below `ha_probe_min_availability_percent` (default 99.0).

The test is observational: it measures service availability while an operator or a separate automation step performs the disruption. kube-vip is covered by dedicated HA policy and failover validation rather than a duplicate API-through-VIP probe.

## Explicit Non-Goals

This baseline intentionally does NOT include:

1. **Disaster Recovery Orchestration**
   - No automated etcd backup/restore
   - No cross-region failover
   - Manual DR procedures required

2. **Multi-Cluster Management**
   - Single cluster focus
   - No federation or multi-cluster coordination
   - Use Rancher for multi-cluster needs

3. **Advanced Networking**
   - Cilium is supported as an opt-in CNI (`cilium_enabled: true`, replaces Flannel) — see [Cilium CNI and Egress Gateway](#cilium-cni-and-egress-gateway) below
   - No network policies by default when Flannel is used (k3s default)
   - Flannel VXLAN remains the default CNI

4. **Complex Storage Solutions**
   - No Rook/Ceph integration
   - Basic local-path provisioner
   - Optional Synology CSI for NFS/iSCSI

5. **Air-Gapped Installations**
   - No offline artifact management
   - No private registry configuration
   - Internet access required

6. **Major Version Upgrades**
   - Minor/patch only (e.g., 1.28.5 → 1.28.6)
   - Major upgrades require manual planning
   - No k8s version skipping (1.27 → 1.29)

7. **Application Lifecycle**
   - Infrastructure only
   - No GitOps integration (ArgoCD, Flux)
   - No CI/CD pipelines

8. **Advanced Security**
   - No Pod Security Standards enforcement
   - No OPA/Gatekeeper policies
   - No RBAC role generation
   - Basic TLS defaults only

## Quick Start

### 1. Prerequisites

```bash
# On control machine:
- Ansible Core 2.15+
- Python 3.9+
- SSH key access to all nodes
- sudo privileges on all nodes

# Verify Ansible:
ansible --version
```

### 2. Clone and Configure

```bash
cd ansible/

# Copy example inventory
cp -r inventories/examples/ha-cluster inventories/prod

# Edit inventory
vim inventories/prod/hosts.ini

# Edit the relevant component files under group_vars/all/
vim group_vars/all/k3s.yml
```

### 3. Provision Cluster

```bash
# Provision core cluster (control-plane + workers + kube-vip)
ansible-playbook -i inventories/prod/hosts.ini playbooks/cluster-core.yml

# Deploy add-ons (optional)
ansible-playbook -i inventories/prod/hosts.ini playbooks/cluster-addons.yml
```

### 4. Verify Installation

```bash
# Get kubeconfig from first control-plane node
scp user@control-plane-01:/etc/rancher/k3s/k3s.yaml ~/.kube/config

# Update server address to VIP
sed -i 's/127.0.0.1/YOUR_VIP_ADDRESS/g' ~/.kube/config

# Verify cluster
kubectl get nodes
kubectl get pods --all-namespaces
```

## Playbook Reference

### cluster-core.yml

**Purpose:** Provision or update core k3s cluster infrastructure

**What it does:**
- Installs k3s on control-plane nodes (embedded etcd HA)
- Deploys kube-vip for control-plane VIP and LoadBalancer services
- Joins worker nodes to cluster
- Validates cluster health

**When to use:**
- Initial cluster provisioning
- Adding/reconfiguring control-plane nodes
- Updating k3s server configuration
- Re-running for idempotent updates

**Example:**
```bash
ansible-playbook -i inventories/prod/hosts.ini playbooks/cluster-core.yml
```

### cluster-addons.yml

**Purpose:** Deploy optional platform add-ons

**What it does:**
- cert-manager: TLS certificate management with DNS-01
- multus: Secondary pod networking (VLANs)
- Rancher: Cluster management UI
- kube-prometheus-stack: Prometheus, Grafana, and Alertmanager, with Rancher Monitoring Dashboards for the Rancher UI
- Traefik: Ingress controller (LoadBalancer)
- Synology CSI: NAS persistent storage
- Flux CD: GitOps controllers managed by Flux Operator

**When to use:**
- After cluster-core.yml completes
- Updating add-on configurations
- Enabling/disabling add-ons via group_vars flags

**Example:**
```bash
# Enable each add-on in its component file under group_vars/all/:
cert_manager_enabled: true
traefik_enabled: true

# Deploy
ansible-playbook -i inventories/prod/hosts.ini playbooks/cluster-addons.yml
```

### scale-nodes.yml

**Purpose:** Add or remove cluster nodes based on inventory changes

**What it does:**
- Compares inventory against live cluster state
- Adds new control-plane nodes (serial, with etcd quorum checks)
- Adds new worker nodes
- Drains and removes nodes no longer in inventory
- Validates final cluster state

**When to use:**
- Scaling workers up/down for capacity changes
- Adding control-plane nodes for HA setup
- Decommissioning nodes

**Example:**
```bash
# 1. Edit inventory to add/remove nodes
vim inventories/prod/hosts.ini

# 2. Run scale playbook
ansible-playbook -i inventories/prod/hosts.ini playbooks/scale-nodes.yml
```

**Safety Features:**
- Prevents removing last control-plane node
- Warns about even-numbered control-planes
- Drains workloads before removal
- Serial execution for minimal disruption

### upgrade-k3s.yml

**Purpose:** Rolling k3s version upgrades (minor/patch)

**What it does:**
- Validates cluster health pre-upgrade
- Upgrades control-plane nodes serially (one at a time)
- Waits for each node to return to Ready state
- Upgrades worker nodes serially
- Verifies all nodes report target version

**When to use:**
- Minor version upgrades (e.g., 1.28.x → 1.28.y)
- Patch version upgrades (e.g., 1.28.5+k3s1 → 1.28.5+k3s2)
- Security patch deployment

**Example:**
```bash
# Set target version
ansible-playbook -i inventories/prod/hosts.ini \
  playbooks/upgrade-k3s.yml \
  -e "k3s_version=v1.28.6+k3s1"
```

**Safety Features:**
- Pre-upgrade health validation
- Serial execution (zero downtime)
- Node readiness checks after each upgrade
- Upgrade summary with version verification

**Important:**
- ALWAYS backup etcd before upgrading
- Test upgrades in non-production first
- Review k3s release notes for breaking changes

## Configuration Guide

### Essential Variables

**group_vars/all/k3s.yml - Cluster Identity:**
```yaml
cluster_name: my-k3s-cluster
k3s_version: v1.28.5+k3s1
api_port: 6443
```

**group_vars/all/kube-vip.yml - kube-vip (Control-Plane VIP):**
```yaml
control_plane_vip: 192.168.1.100
ha_mode: true
kube_vip_version: v1.1.2
kube_vip_cloud_provider_version: v0.0.12
```

**group_vars/all/kube-vip.yml - LoadBalancer IP Pool:**
```yaml
kube_vip_lb_enabled: true
kube_vip_lb_ip_range: "192.168.1.200-192.168.1.220"
```

**Add-on flags:** Set each flag in its matching component file under `group_vars/all/` (for example, `cert-manager.yml`, `multus.yml`, or `synology-csi.yml`).
```yaml
cert_manager_enabled: true
multus_enabled: false
rancher_enabled: false
rancher_monitoring_enabled: false
traefik_enabled: true
synology_csi_enabled: true
synology_csi_version: "v1.2.1"
synology_csi_namespace: "synology-csi"
synology_csi_endpoint: "synology.example.com"
synology_csi_port: 8443
synology_csi_tls_verify: false
synology_csi_username: "{{ vault_synology_username }}"
synology_csi_password: "{{ vault_synology_password }}"
synology_csi_snapshots_enabled: true
synology_csi_snapshotter_version: "v8.5.0"
synology_csi_storage_classes:
  - name: "synology-iscsi-retain"
    protocol: "iscsi"
    is_default: true
    reclaim_policy: "Retain"
    volume_binding_mode: "Immediate"
    parameters:
      fsType: "ext4"
      location: "/volume1"
  - name: "synology-nfs-delete"
    protocol: "nfs"
    is_default: false
    reclaim_policy: "Delete"
    volume_binding_mode: "Immediate"
    parameters:
      location: "/volume1"
```

`location` must be a DSM volume root path (for example `/volume1` or `/volume2`). Do not use subfolder paths such as `/volume1/my-share`.

The CSI controller and node liveness probes use kubelet HTTPS requests to the DSM API without
starting a process in the driver container. DSM must be reachable from every node that runs a
driver pod. Kubelet skips certificate verification for HTTPS probes; this does not change the
driver's `synology_csi_tls_verify` setting. The post-deploy check still tests connectivity from
inside the controller pod, and the DSM login reconciler still handles failed startup logins.

The `csi-driver` containers have no CPU limit by default (`synology_csi_driver_limits_cpu: ""`).
A small limit throttles their short CPU bursts and triggers `CPUThrottlingHigh` even at low average
use. With the default, the role also removes a CPU limit left by an earlier deployment. Multus
follows the same approach with `multus_limits_cpu: ""`; set either variable to restore a limit.
Without a CPU limit, multus pods change from Guaranteed to Burstable QoS.

### Rancher Monitoring Configuration

Enable `rancher_monitoring_enabled` in the inventory to install `kube-prometheus-stack` followed by
`rancher-monitoring-dashboards` in `cattle-monitoring-system`. Monitoring stays disabled by default.
The playbooks install Synology CSI first when enabled. For an existing cluster and settings-only changes,
run `cluster-addons.yml --tags monitoring` once the storage class and Rancher are available.

See [monitoring defaults](../ansible/group_vars/all/rancher-monitoring.yml) for inventory overrides:

- **Footprint:** One Prometheus, Grafana, and Alertmanager replica by default. Global scrape
  and rule evaluation intervals are 30 seconds, as is the cAdvisor scrape interval. Dedicated etcd,
  controller-manager, scheduler, and kube-proxy scrapes and their rule groups are off for K3s.
  Core Kubernetes dashboards, exporters, and alerts stay enabled. Prometheus requests 1 GiB of
  memory and has a 3 GiB memory limit by default. Adjust resource requests, memory limits, and
  intervals based on measured peaks. Main components have no CPU limits by default;
  `rancher_monitoring_dashboards_proxy_resources` removes the dashboards proxy's chart CPU limit
  with `cpu: null`. Use `rancher_monitoring_stack_values_overrides`
  for advanced settings such as metric relabeling. K3s exposes the same metric families on
  server API server and kubelet endpoints, so the default filters keep one copy of each. The
  kubelet scrape drops `apiserver_*`, `etcd_*`, `scheduler_*`, `workqueue_*`, `apiextensions_*`,
  `watch_*`, and `kubernetes_feature_enabled`. The API server scrape drops `kubelet_*`,
  `rest_client_*`, and `k3s_*`, which stay in the kubelet scrape because it covers agent nodes and default
  rules and dashboards select `job="kubelet"`. cAdvisor and probe metrics are not filtered.
  The filters preserve the chart's existing storage and API server histogram filters.
  Keep these filters when extending the override map; inventory overrides can replace it.
  Keep the release and service names unchanged
  for the Rancher proxy and readiness checks.
- **Certificate alerts:** K3s issues kubelet certificates itself, so the kubelet never reports
  `kubelet_certificate_manager_*` or `kubelet_server_expiration_renew_errors`. The chart's four
  alerts built on them are disabled: `KubeletClientCertificateExpiration`,
  `KubeletServerCertificateExpiration`, `KubeletClientCertificateRenewalErrors`, and
  `KubeletServerCertificateRenewalErrors`. `K3sCertificateExpiration`
  uses `k3s_certificate_expiration_seconds` instead, covering every K3s leaf and CA certificate on
  every node. It warns below `rancher_monitoring_k3s_certificate_warning_days` (30) and goes critical
  below `rancher_monitoring_k3s_certificate_critical_days` (7). K3s renews leaf certificates on
  restart when they are within 120 days of expiry; CA certificates need `k3s certificate rotate-ca`.
- **Node exporter port:** `rancher_monitoring_node_exporter_port` defaults to `9796`, the port
  Rancher's node detail page uses when it opens Grafana. The upstream chart default is `9100`.
  Node exporter uses host networking, so the port must be free on every node. Series collected
  before a port change keep the old `instance` label.
- **Storage:** Prometheus uses a 20 GiB `ReadWriteOnce` PVC on `synology-iscsi-hdd-ext4`, with 14-day
  retention and a 16 GiB retention-size threshold. The size threshold can shorten actual retention.
  This is a starting point for small clusters, not a guarantee. Monitor ingestion and disk use
  before raising retention. Override `rancher_monitoring_storage_class` if that class does not
  exist, or switch to `synology-iscsi-ssd-ext4` if sustained disk latency or compaction warrants it.
  [NFS is not supported for the Prometheus database](https://prometheus.io/docs/prometheus/latest/storage/#operational-aspects).
  Grafana and Alertmanager PVCs are optional and use the same class by default. Resizing or moving
  pre-existing PVCs is a separate storage operation. The supplied iSCSI class uses reclaim policy
  `Delete`; back up data before deleting a PVC.
- **Versions:** Set `kube_prometheus_stack_chart_version` and `rancher_monitoring_dashboards_chart_version`
  independently. The `rancher_monitoring_*_version` image tags pin Prometheus, Grafana, and
  Alertmanager independently of the chart. Clear an image pin to use the chart default. Use a chart
  upgrade for Prometheus Operator and CRDs, which are versioned together. Review the
  [upstream upgrade instructions](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/UPGRADE.md)
  before changing the stack pin.

Grafana allows anonymous Viewer access for the Rancher embed. Keep it internal to the cluster and
use Rancher's authenticated UI; do not expose the bundled Grafana service directly.

**Migrating legacy monitoring:** Back up Prometheus data and Grafana dashboards first. Follow
[Rancher's migration guide](https://ranchermanager.docs.rancher.com/v2.16/integrations-in-rancher/monitoring-and-alerting/#_migrating_from_rancher-monitoring_to_rancher_monitoring_dashboards)
to remove the legacy `rancher-monitoring` and, if present, `rancher-monitoring-crd` releases. Then
rerun the deployment. The role blocks co-installation and never removes legacy releases or PVCs.
The old `rancher_monitoring_version` override does not select either new chart.

### Flux CD Configuration

Flux CD is disabled by default. Set `flux_operator_enabled: true` in the
cluster inventory to install the `flux-operator` and `flux` Helm releases in
`flux-system`. The first release installs the operator and its CRDs; the
second creates `FluxInstance/flux` and waits for it to become ready.
Use [the shared defaults](../ansible/group_vars/all/flux-operator.yml) to see the
chart and Flux distribution pins.

Run `site.yml` for a deployment or chart version change. On an existing k3s
cluster, run `cluster-addons.yml --tags flux` to deploy only Flux CD or apply
configuration changes (including the controller distribution version) without
changing the charts. Use the same inventory arguments as for other add-ons.
Setting `flux_operator_enabled: false` skips deployment; it does not uninstall
either release.

By default, Flux installs without a sync source. To bootstrap from an existing
GitOps repository, add settings like these to the cluster inventory:

```yaml
flux_operator_enabled: true
flux_instance_sync:
  kind: GitRepository
  url: "https://github.com/example/platform-gitops.git"
  ref: "refs/heads/main"
  path: "clusters/my-cluster"
  pullSecret: "flux-git-auth"  # Omit for a public repository.
```

For private sources, create the referenced Secret in `flux-system` before
enabling sync. Do not put credentials in the URL or inventory. See
[Flux sync configuration](https://fluxoperator.dev/docs/instance/sync/) for
authentication and other supported sources. Only bootstrap a trusted source;
the default Flux configuration can apply cluster-wide changes.

```bash
kubectl -n flux-system get fluxinstance flux
kubectl -n flux-system get gitrepositories,kustomizations  # If Git sync is configured.
kubectl -n flux-system port-forward svc/flux-operator 9080:9080
```

The Web UI is enabled by default with no ingress. Use localhost port-forwarding
to access it at `http://localhost:9080`. Set `flux_operator_web_enabled: false`
to disable the UI.

To provision an HTTPS ingress, set the hostname in the cluster inventory:

```yaml
flux_operator_enabled: true
flux_operator_ingress_hostname: "flux.example.com"
```

Point that hostname at Traefik. Traefik is configured to permanently redirect
all HTTP requests to HTTPS. The ingress uses the `traefik` class by default;
if overriding `flux_operator_ingress_class`, configure Traefik's Kubernetes
Ingress provider to watch that class. cert-manager
must already have a ready production `ClusterIssuer` (`letsencrypt-production`
by default, from `cert_manager_production_issuer`) capable of issuing for the
hostname. cert-manager stores the certificate in `flux-system/flux-operator-web-tls`.

TLS does not authenticate users. Before exposing the Web UI beyond a trusted
network, [configure SSO and access control](https://fluxoperator.dev/docs/web-ui/user-management/).
To use an existing configuration Secret, set `flux_operator_web_config_secret_name`
to its name in `flux-system`. The Secret must contain `config.yaml`; for SSO,
set `baseURL` in that file to the HTTPS ingress URL.

Apply with `cluster-addons.yml --tags flux`, then check certificate readiness:

```bash
kubectl -n flux-system get ingress flux-operator
kubectl -n flux-system wait --for=condition=Ready certificate/flux-operator-web-tls --timeout=5m
curl -sSI 'http://flux.example.com/'  # Expect a redirect to https://flux.example.com/.
curl -fsSI 'https://flux.example.com/'  # Verify HTTPS with normal certificate validation.
```

Clear `flux_operator_ingress_hostname` and rerun the same playbook to remove
the ingress without disabling the Web UI.

For clusters already running Flux, follow the
[upstream migration guide](https://fluxoperator.dev/docs/guides/migration/)
instead of deploying over the existing installation.

### cert-manager Configuration

**Enable with DNS-01 for wildcard certificates:**

```yaml
# group_vars/all/cert-manager.yml
cert_manager_enabled: true
cert_manager_version: "v1.13.3"
cert_manager_email: "admin@example.com"
cert_manager_dns_provider: "cloudflare"  # or route53, digitalocean, google
cert_manager_dns_provider_credentials:
  api_token: "YOUR_CLOUDFLARE_API_TOKEN"
```

**Supported DNS providers:**
- Cloudflare (api_token)
- AWS Route53 (secret_access_key + access_key_id)
- DigitalOcean (access_token)
- Google Cloud DNS (service_account_json)

**Get certificates:**
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-tls
spec:
  secretName: example-tls
  issuerRef:
    name: letsencrypt-production
    kind: ClusterIssuer
  dnsNames:
    - example.com
    - "*.example.com"
```

### Secrets Management

**Use Ansible Vault for sensitive data:**

```bash
# Create vault file
ansible-vault create group_vars/all/vault.yml

# Add sensitive variables:
vault_cert_manager_api_token: "secret_token_here"
vault_synology_username: "admin"
vault_synology_password: "secret_password"

# Reference from ansible/group_vars/all/cert-manager.yml:
cert_manager_dns_provider_credentials:
  api_token: "{{ vault_cert_manager_api_token }}"
synology_csi_username: "{{ vault_synology_username }}"
synology_csi_password: "{{ vault_synology_password }}"

# Run playbooks with vault:
ansible-playbook ... --ask-vault-pass
```

## Testing

### Smoke Tests

Run from the repository root with shared defaults followed by the ops inventory,
using the same inventory sources as deployment. Configure environment-specific
test gates in the ops inventory's `hosts.ini` under `[k3s_cluster:vars]`.

**Basic cluster health:**
```bash
ansible-playbook -i ansible/default-inventory.yml -i ../ansible-k3s-cluster-ops/ansible/inventories/test-cluster tests/ansible/smoke/smoke.yml
```

**Idempotence validation:**
```bash
ansible-playbook -i ansible/default-inventory.yml -i ../ansible-k3s-cluster-ops/ansible/inventories/test-cluster tests/ansible/smoke/idempotence-test.yml
```

**Scale operations:**
```bash
ansible-playbook -i ansible/default-inventory.yml -i ../ansible-k3s-cluster-ops/ansible/inventories/test-cluster tests/ansible/smoke/scale-test.yml
```

**Upgrade procedures:**
```bash
ansible-playbook -i ansible/default-inventory.yml -i ../ansible-k3s-cluster-ops/ansible/inventories/test-cluster tests/ansible/smoke/upgrade-test.yml
```

### Linting

```bash
cd ansible/
ansible-lint playbooks/*.yml roles/*/tasks/*.yml
```

## Troubleshooting

### Common Issues

**Issue: Control-plane VIP not accessible**
```bash
# Check kube-vip pod status
kubectl get pods -n kube-system -l app.kubernetes.io/name=kube-vip

# Verify VIP configuration
kubectl describe daemonset kube-vip -n kube-system

# Check ARP table
ip neighbor | grep YOUR_VIP

# Solution: Ensure VIP is in same subnet, check firewall rules
```

**Issue: Worker nodes NotReady**
```bash
# Check worker logs
journalctl -u k3s-agent -n 100

# Verify connectivity to control-plane
# Ensure port 6443 is accessible from workers

# Restart k3s-agent
systemctl restart k3s-agent
```

**Issue: etcd unhealthy**
```bash
# Check etcd status (on control-plane)
k3s kubectl get endpoints -n kube-system kube-controller-manager -o yaml

# Verify etcd members
k3s etcd-snapshot list

# Solution: Ensure odd number of control-planes, check disk space
```

### Log Locations

```bash
# k3s server logs
journalctl -u k3s -f

# k3s agent logs
journalctl -u k3s-agent -f

# View all pods
kubectl get pods --all-namespaces

# Describe failing pod
kubectl describe pod POD_NAME -n NAMESPACE
```

## Maintenance

### Backup Procedures

**etcd Backup:**
```bash
# On control-plane node
k3s etcd-snapshot save --name backup-$(date +%Y%m%d-%H%M%S)

# List snapshots
k3s etcd-snapshot list

# Copy off-server
scp /var/lib/rancher/k3s/server/db/snapshots/* backup-server:/path/
```

**Restore etcd:**
```bash
# Stop k3s on all nodes
systemctl stop k3s

# Restore on first control-plane
k3s server --cluster-reset --cluster-reset-restore-path=/path/to/snapshot

# Restart cluster
systemctl start k3s
```

### Monitoring Health

```bash
# Node status
kubectl get nodes

# System pods
kubectl get pods -n kube-system

# API server health
curl -k https://CONTROL_PLANE_VIP:6443/healthz

# etcd health (on control-plane)
k3s kubectl get cs
```

## Contributing

### Code Standards

- Use FQCN for all Ansible modules (ansible.builtin.*)
- Follow idempotent patterns (no state changes on re-runs)
- Add changed_when guards to command/shell tasks
- Include comprehensive task names
- Document complex logic with comments

### Testing Requirements

- All playbooks must pass ansible-lint
- Run smoke tests before submitting changes
- Test idempotence (playbook runs twice without changes)
- Verify on Debian 11 and Ubuntu 22.04

### Pull Request Template

```markdown
## Description
Brief description of changes

## Testing
- [ ] ansible-lint passed
- [ ] smoke.yml passed
- [ ] idempotence-test.yml passed
- [ ] Tested on Debian 11 / Ubuntu 22.04

## Checklist
- [ ] FQCN modules used
- [ ] Idempotent execution verified
- [ ] Documentation updated
- [ ] No secrets in code
```

## License

This project is licensed under the MIT License.

## Support

For issues and questions:
- GitHub Issues: [project-url]/issues
- Documentation: This file and docs/ansible-structure.md
- k3s Docs: https://docs.k3s.io/

## Version History

- **v1.0.0** - Initial baseline release
  - Core cluster provisioning (embedded etcd HA)
  - kube-vip integration (VIP + LoadBalancer)
  - 6 platform add-ons
  - Scale and upgrade playbooks
  - Comprehensive testing framework
