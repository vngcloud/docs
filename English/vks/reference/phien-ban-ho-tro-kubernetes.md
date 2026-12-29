# Kubernetes versions

## Versions available for new clusters

| Kubernetes version | HCM region | HAN region | Notes |
|---|---|---|---|
| `v1.37.4-vks.1797822000` | Yes | Not supported yet | New VKS infrastructure only, Multi-AZ only |
| `v1.36.8-vks.1797822000` | Yes | Not supported yet | New VKS infrastructure only, Multi-AZ only |
| `v1.35.12-vks.1797822000` | Yes | Not supported yet | New VKS infrastructure only, Multi-AZ only |
| `v1.34.13` | Yes | Yes | |
| `v1.33.13-vks.1796983200` | Yes | Yes | |
| `v1.32.9-vks.1779266460` | Yes | Yes | |

The versions you can select depend on the infrastructure your account is assigned to. To see the exact list for your account, open the cluster creation screen on VKS Portal or run `grn vks list-cluster-versions`.

## Versions no longer available for new clusters

Clusters already running these versions continue to work normally.

| Kubernetes version | Not available for new clusters since |
|---|---|
| `v1.31.13-vks.1779266460` | Dec 23, 2026 |
| `v1.30.10-vks.1746550800` | Dec 14, 2026 |

To move to a newer version, see [Upgrade Kubernetes Version](../upgrade-kubernetes-version/).
