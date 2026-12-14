# Manually Upgrade

A manual upgrade runs as soon as you trigger it. Follow this order: Control Plane first, then Node Groups.

Before you start, read the [Upgrade rules](README.md#upgrade-rules) and complete the [pre-upgrade checklist](README.md#before-upgrading).

{% hint style="info" %}
* The cluster must be **Active** and all Node Groups **Active** before upgrading.
* During the upgrade, you cannot change the cluster configuration.
* The upgrade time depends on the number of nodes and the cluster's workloads.
{% endhint %}

***

## Upgrading Control Plane

### On VKS Portal

**Step 1:** Go to [VKS Portal](https://vks.console.greennode.ai/overview) and select the **Kubernetes Cluster** menu.

**Step 2:** Open the upgrade dialog in either of two ways:

* In the cluster list, select the **⋮** (Menu) icon on the cluster to upgrade → **Upgrade control plane version**.
* Or open the cluster details and click **Upgrade** next to **Version**.

**Step 3:** Choose the target version. The list includes newer versions in the current minor (a newer patch or build) and versions of the next minor.

**Step 4:** Confirm. The cluster state changes to **Updating**; when it returns to **Active**, the Control Plane upgrade is complete.

{% hint style="info" %}
If you pick the next minor and get `Version is not compatible with node group.`, a Node Group is trailing the Control Plane — [upgrade the Node Group](#upgrading-node-group) to the current Control Plane version first.
{% endhint %}

### Using GreenNode CLI

```bash
# List available versions
grn vks list-cluster-versions

# Upgrade the Control Plane
grn vks update-cluster --cluster-id <cluster-id> --k8s-version <target-version>
```

### Using Terraform

Change the `version` attribute of the `vngcloud_vks_cluster` resource, then run `terraform apply`. This upgrades the cluster in place and **does not** recreate it.

```hcl
resource "vngcloud_vks_cluster" "primary" {
  # ...
  version = "<target-version>"
}
```

***

## Upgrading Node Group

A Node Group can only move to a version **not newer than the Control Plane**. Typically you bring the Node Groups up to exactly the Control Plane version after the Control Plane has finished upgrading.

### On VKS Portal

When a Node Group version differs from the Control Plane version, the Portal shows a notice and an upgrade button in the **Node group** tab.

**Step 1:** Go to [VKS Portal](https://vks.console.greennode.ai/overview), select the **Kubernetes Cluster** menu, and open the details of the cluster to upgrade.

**Step 2:** In the **Node group** tab, click **Upgrade Node group version**.

**Step 3:** The target version is the current Control Plane version (pre-selected). Click **Save**.

**Step 4:** The Node Groups change to **Updating**; when they return to **Active**, the Node Group upgrade is complete.

{% hint style="info" %}
On the Portal, this action upgrades **all** Node Groups of the cluster to the Control Plane version. To upgrade Node Groups individually, use the CLI or Terraform.
{% endhint %}

Node Groups are upgraded with the surge mechanism — see [What happens during an upgrade](README.md#node-group) and the `maxSurge` / `maxUnavailable` settings.

### Using GreenNode CLI

Upgrade each Node Group:

```bash
grn vks upgrade-nodegroup-version --cluster-id <cluster-id> --nodegroup-id <nodegroup-id> --k8s-version <target-version>
```

Add `--dry-run` to CLI commands to check a request without performing it.

### Using Terraform

Change the `kubernetes_version` attribute of the `vngcloud_vks_cluster_node_group` resource, then run `terraform apply`. This upgrades the nodes with the surge mechanism and **does not** recreate the Node Group.

```hcl
resource "vngcloud_vks_cluster_node_group" "primary" {
  # ...
  kubernetes_version = "<target-version>"
}
```

{% hint style="warning" %}
For a Node Group declared **inline** in `vngcloud_vks_cluster` (the `node_group` block), changing `kubernetes_version` has no effect. Manage the Node Group with the separate `vngcloud_vks_cluster_node_group` resource if you want to upgrade it through Terraform.
{% endhint %}

### References

* API: [VKS API reference](https://docs.api.greennode.ai/service-docs/vks-api.html)
* Terraform: [Working VKS with Terraform](https://docs.greennode.ai/vn/vks/su-dung-vks-voi-terraform) · [Terraform Registry — vngcloud_vks_cluster](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster) · [vngcloud_vks_cluster_node_group](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster_node_group)

***

## After upgrading

* Check that the cluster and Node Groups are **Active** and every node is **Ready** (`kubectl get nodes`).
* Check that your applications work normally.
* If the upgrade reports errors or hangs for a long time, see [Common errors](README.md#common-errors) or contact support with the cluster ID.
