# OpenShift Virtualization / RWX storage

Customer-side **OpenShift Virtualization**, **CUDN BGP**, and **cluster-scoped RWX block storage**. Use this repository **after** a sibling installer has created the cluster, OpenShift GitOps, and External Secrets.

This is **not** a cluster installer.

| Path | Installer | This repository adds | Example `make cluster.<profile>` |
|------|-----------|--------------------|----------------------------------|
| **ARO HCP** | [`validated-pattern-aro-hcp`](https://github.com/rh-mobb/validated-pattern-aro-hcp) | Azure NetApp Files, Trident, Route Server, BGP identities | `aro-virt` |
| **ARO Classic** | Same installer (Classic / MIWI contract) | Same Azure stack; Classic NIC identity and GitOps placement | `aro-classic-virt` |
| **OSD on GCP** | [`validated-pattern-osd-gcp`](https://github.com/rh-mobb/validated-pattern-osd-gcp) | Hyperdisk storage pool, NCC + Cloud Router, BGP operator IAM | `osd-gcp-virt` |

## How attachments work

1. Complete the installer through `make cluster.<name>.bootstrap` (Argo CD and ESO are already on the cluster).
2. Export **`make cluster.<name>.platform`** → `platform.json` for Terraform ingest.
3. In this checkout: **`make cluster.<profile>.apply`** then **`make cluster.<profile>.bootstrap`**.
4. Point `oc` at the **installer kubeconfig** (`ARO_HCP_ROOT` or `OSD_GCP_ROOT`), not this repo’s local `.kube/config` on Azure paths.

Teardown always starts here: drain GitOps-managed virt storage and BGP, then Terraform destroy, then installer destroy. See [Consume — storage cleanup](guides/consume.md#storage-cleanup-and-full-teardown) for the Azure ANF gates; for GCP Hyperdisk drain use `OSD_GCP_ROOT` with profile `osd-gcp-virt`.

| Path | Storage class | GitOps overlay (default) |
|------|---------------|---------------------------|
| ARO HCP | `anf-virt` | `azure-hcp` (`GITOPS_PLATFORM=hcp`) |
| ARO Classic | `anf-virt` | `azure-classic` (`GITOPS_PLATFORM=classic`; optional [profile](https://github.com/rh-mobb/validated-pattern-openshift-virt/tree/main/gitops/profiles/aro-classic-virt)) |
| OSD GCP | `sp-balanced-storage` | `osd-gcp` (from `platform.json` `installer = osd-gcp`) |

## Where to start

| I want to… | Start here |
|------------|------------|
| Full **ARO HCP** two-checkout e2e | [Installer virt stack](https://rh-mobb.github.io/validated-pattern-aro-hcp/guides/virt-stack/) |
| Consume modes (Classic overlays, smoke, ANF cleanup) | [Consume](guides/consume.md) |
| **ARO** quota, CIDRs, permissions | [Prerequisites](prerequisites/index.md) |
| **GCP** attachment notes (not MkDocs) | [clusters/osd-gcp-virt/AGENTS.md](https://github.com/rh-mobb/validated-pattern-openshift-virt/blob/main/clusters/osd-gcp-virt/AGENTS.md) |
| Azure / GCP resource inventory | [Architecture](architecture.md) |
| Network privacy (RFC1918 / Private Endpoints) | [Architecture — Network privacy](architecture.md#network-privacy) |
| CNV and BGP GitOps layout | [Architecture](architecture.md) |

Repository overview and copy-paste commands for all three paths: [README on GitHub](https://github.com/rh-mobb/validated-pattern-openshift-virt/blob/main/README.md).