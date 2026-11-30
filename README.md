# OpenShift Virtualization / RWX storage

Customer-side **OpenShift Virtualization**, **CUDN BGP**, and **cluster-scoped RWX block storage** for Red Hat OpenShift clusters that were already installed elsewhere. This repository is **not** a cluster installer.

| Path | Installer checkout | What this repo provisions | Example profile |
|------|--------------------|---------------------------|-----------------|
| **ARO HCP** | [`validated-pattern-aro-hcp`](https://github.com/rh-mobb/validated-pattern-aro-hcp) | Azure NetApp Files, Trident CSI, Route Server, BGP identities | `aro-virt` |
| **ARO Classic** | Same installer repo (Classic/MIWI contract) | Same Azure slice; Classic NIC identity (`machine_api_client_id`) | `aro-classic-virt` (example) |
| **OSD on GCP** | [`validated-pattern-osd-gcp`](https://github.com/rh-mobb/validated-pattern-osd-gcp) | Hyperdisk storage pool, NCC + Cloud Router, BGP operator IAM | `osd-gcp-virt` |

Canonical two-checkout e2e for **ARO HCP**: [installer Virt stack](https://rh-mobb.github.io/validated-pattern-aro-hcp/guides/virt-stack/). Consume modes, smoke tests, cleanup gates, and Classic/GitOps detail: [`docs/guides/consume.md`](docs/guides/consume.md). Agent playbooks: [`clusters/aro-virt/AGENTS.md`](clusters/aro-virt/AGENTS.md) (Azure), [`clusters/osd-gcp-virt/AGENTS.md`](clusters/osd-gcp-virt/AGENTS.md) (GCP).

## Shared pattern

1. Finish the **sibling installer** through `make cluster.<name>.bootstrap` (OpenShift GitOps + ESO already on the cluster).
2. Run the installer’s **`make cluster.<name>.platform`** so `platform.json` exists for Terraform ingest.
3. In **this** checkout: `make cluster.<profile>.apply` then `make cluster.<profile>.bootstrap`.
4. Use the **installer kubeconfig** for bootstrap, smoke, and cleanup (`KUBECONFIG_PATH` or `ARO_HCP_ROOT` / `OSD_GCP_ROOT` — not this repo’s `.kube/config` for Azure paths).

Destroy **this** attachment before destroying the installer cluster. Do **not** install a second Argo CD. Do **not** create ANF volumes or Hyperdisk disks in Terraform — operators and the CSI provision them; cleanup drains in-cluster consumers first.

```bash
make help   # cluster.<name>.init plan apply bootstrap cleanup destroy anf-preview stack-ready smoke …
```

## ARO HCP (Azure)

After installer [Virt stack](https://rh-mobb.github.io/validated-pattern-aro-hcp/guides/virt-stack/) prerequisites (`jump-key`, `np-virt`, platform export):

```bash
export ARO_HCP_ROOT=/path/to/validated-pattern-aro-hcp
export ARO_HCP_PROFILE=aro-virt
export KUBECONFIG_PATH="${ARO_HCP_ROOT}/.kube/config"
# unset TF_VAR_* in this shell
ARO_HCP_ROOT="${ARO_HCP_ROOT}" ARO_HCP_PROFILE=aro-virt make cluster.aro-virt.apply
make cluster.aro-virt.bootstrap
```

GitOps defaults to overlay **`gitops/overlays/azure-hcp`** (`GITOPS_PLATFORM=hcp`). Storage class **`anf-virt`** (Trident + ANF). Teardown: `make cluster.aro-virt.destroy` runs guarded ANF drain (preview, empty pool, backend removal) then Terraform.

Optional: `make cluster.aro-virt.stack-ready` and `make cluster.aro-virt.smoke` for readiness and disposable VM checks.

## ARO Classic (Azure)

Same **Azure** Terraform module and ANF/Trident/BGP stack as HCP. Differences are **installer identity** (Classic `machine_api_client_id` for BGP NIC forwarding) and **GitOps placement** (CNV operator and/or virt pool selectors — see [`gitops/overlays/azure-classic`](gitops/overlays/azure-classic) and example profile [`gitops/profiles/aro-classic-virt`](gitops/profiles/aro-classic-virt)).

```bash
export ARO_HCP_ROOT=/path/to/validated-pattern-aro-hcp
export ARO_HCP_PROFILE=aro-classic-virt
export KUBECONFIG_PATH="${ARO_HCP_ROOT}/clusters/aro-classic-virt/.kube/config"
ARO_HCP_ROOT="${ARO_HCP_ROOT}" ARO_HCP_PROFILE=aro-classic-virt make cluster.aro-classic-virt.apply
GITOPS_PLATFORM=classic make cluster.aro-classic-virt.bootstrap
# Optional: committed profile with pool labels/tolerations
# GITOPS_PATH=gitops/profiles/aro-classic-virt make cluster.aro-classic-virt.bootstrap
```

Create `clusters/<profile>/terraform.tfvars` and state locally; the installer profile name must match `ARO_HCP_PROFILE`. Smoke and ANF cleanup targets mirror HCP — substitute the Classic profile name.

## OSD on GCP

Hyperdisk **zonal storage pool**, in-cluster CNV, and optional **bgp-cloud-connector** on GCP (NCC hub, Cloud Router, WIF-backed operator SA). Bootstrap selects **`gitops/overlays/osd-gcp`** when `platform.json` has `installer = "osd-gcp"`.

```bash
export OSD_GCP_ROOT=/path/to/validated-pattern-osd-gcp
export OSD_GCP_PROFILE=virt
export KUBECONFIG="${OSD_GCP_ROOT}/.kube/config-virt"
unset TF_VAR_*
OSD_GCP_ROOT="${OSD_GCP_ROOT}" OSD_GCP_PROFILE=virt make cluster.osd-gcp-virt.apply
GITOPS_SYNC_LOCAL=1 make cluster.osd-gcp-virt.bootstrap   # when the Git revision is not on the remote yet
```

Default virt storage class **`sp-balanced-storage`**. Destroy this attachment (`make cluster.osd-gcp-virt.destroy`) before the installer `cluster.virt.destroy`.

## Layout

```text
modules/azure/             # ANF subnet, pool, Route Server, Trident/BGP identities (ARO)
modules/gcp/               # Hyperdisk pool, NCC/Cloud Router (OSD GCP)
modules/gcp-bgp-operator-iam/
terraform/                 # slim root — platform.json → azure and/or gcp modules
gitops/                    # Trident/CNV/BGP; overlays azure-hcp, azure-classic, osd-gcp
scripts/                   # gitops-bootstrap.sh, trident-cleanup.sh, anf-volume-cleanup.py
clusters/<profile>/        # per-attachment tfvars + state (examples: aro-virt, azure, osd-gcp-virt)
```

**In-tree Azure consume:** `source = "git::https://github.com/rh-mobb/validated-pattern-openshift-virt.git//modules/azure?ref=<tag>"` in the deployer’s root. Pin `ref` to a tag. GitOps, bootstrap, and cleanup stay outside the module.

Published docs: [rh-mobb.github.io/validated-pattern-openshift-virt](https://rh-mobb.github.io/validated-pattern-openshift-virt/). Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md). Agents: [`AGENTS.md`](AGENTS.md).

## License

[Apache License 2.0](LICENSE).