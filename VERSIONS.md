# Version Matrix

This document tracks the versions of Cluster API (CAPI), CAPI providers, Kubernetes, and related components used in the cluster-capi-operator across different OpenShift releases.

## Version Matrix by OpenShift Release

| Component | OCP 4.21 (Planned) | OCP 4.20 (Current) |
|-----------|-------------------|-------------------|
| **Kubernetes** | v1.33.x | v1.32.x (v0.33.3) |
| **Core Cluster API** | v1.11.x | [v1.10.4](https://github.com/kubernetes-sigs/cluster-api/releases/tag/v1.10.4) |
| **Controller Runtime** | TBD | [v0.20.4](https://github.com/kubernetes-sigs/controller-runtime/releases/tag/v0.20.4) |
| **OpenShift API** | TBD | [ed654edbd7c6](https://github.com/openshift/api/commit/ed654edbd7c6) |
| **MCE** | TBD | v2.10 |
| **AWS (CAPA)** | TBD | [v2.9.0](https://github.com/kubernetes-sigs/cluster-api-provider-aws/releases/tag/v2.9.0) |
| **Azure (CAPZ)** | TBD | [v1.20.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.20.2) |
| **GCP (CAPG)** | TBD | [v1.10.0](https://github.com/kubernetes-sigs/cluster-api-provider-gcp/releases/tag/v1.10.0) |
| **IBM Cloud (CAPIBM)** | TBD | [v0.11.0](https://github.com/kubernetes-sigs/cluster-api-provider-ibmcloud/releases/tag/v0.11.0) |
| **OpenStack (CAPO)** | TBD | [v0.12.4](https://github.com/kubernetes-sigs/cluster-api-provider-openstack/releases/tag/v0.12.4) |
| **vSphere (CAPV)** | TBD | [v1.13.0](https://github.com/kubernetes-sigs/cluster-api-provider-vsphere/releases/tag/v1.13.0) |
| **Metal3 (CAPM3)** | TBD | [v1.10.1](https://github.com/metal3-io/cluster-api-provider-metal3/releases/tag/v1.10.1) |

### Notes

- **OCP 4.21**: Planned upgrade to CAPI v1.11
- **OCP 4.20**: Current release with CAPI v1.10.4, MCE v2.10 uses CAPI v1.10
- Historical releases (4.19, 4.18, etc.) can be added to this table as needed

## Version Update Process

When updating CAPI or provider versions:

1. **Update go.mod**: Update the relevant CAPI or provider version in `go.mod`
2. **Update this file**: Update the version matrix above
3. **Update manifests**: Run `make manifests-gen` to regenerate provider manifests
4. **Testing**: Run full test suite and platform-specific e2e tests
5. **Track in Jira**: Create a user story in the release rebase epic to track the version bump

## Related Components

### Multicluster Engine (MCE)

MCE maintains its own CAPI installation and versions. Refer to the MCE documentation for MCE-specific CAPI versions:
- MCE v2.10 uses CAPI v1.10 (downstream OCP 4.20)

### ROSA (Red Hat OpenShift Service on AWS)

ROSA uses CAPI components as part of its infrastructure. Version information is managed separately by the ROSA team.

## Compatibility Matrix

### CAPI to Kubernetes Compatibility

Refer to the official [Cluster API Compatibility Matrix](https://cluster-api.sigs.k8s.io/reference/versions.html) for upstream compatibility information.

| CAPI Version | Kubernetes Versions |
|--------------|---------------------|
| v1.10.x | v1.27.x - v1.32.x |
| v1.11.x | v1.28.x - v1.33.x (planned) |

## Source of Truth

The definitive source of truth for current versions is the [`go.mod`](./go.mod) file in this repository. This document should be kept in sync with `go.mod` as part of version update pull requests.

## References

- [Cluster API Releases](https://github.com/kubernetes-sigs/cluster-api/releases)
- [Cluster API Provider Compatibility](https://cluster-api.sigs.k8s.io/reference/versions.html)
- [OpenShift CAPI Integration Documentation](./README.md)
