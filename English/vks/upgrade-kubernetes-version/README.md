# Upgrade Kubernetes Version

VKS supports two ways to move your cluster to a newer Kubernetes version:

| Method | When it runs | Who decides | Can it be turned off |
|---|---|---|---|
| **Manual upgrade** | As soon as you trigger it | You | — |
| **Scheduled automatic upgrade** (Regular Upgrade) | On the days and time you choose | The system, within the window you choose | Yes — based on your choice when creating the cluster |

This page covers the rules and general notes that apply to every upgrade method. Detailed guides:

* [Manually Upgrade](manually-upgrade.md) — upgrade the Control Plane and Node Groups manually.
* [Automatically Upgrade](automatically-upgrade.md) — upgrade automatically on a schedule.

***

## Kubernetes versions on VKS

Each Kubernetes version on VKS has the form:

```text
v1.33.13-vks.1796983200
 │ │  │       └─ VKS build number
 │ │  └─ patch
 │ └─ minor
 └─ major
```

* **Minor version** (for example 1.32 → 1.33): brings new features and may **remove old APIs**. Check your workloads before upgrading — see [Before upgrading](#before-upgrading).
* **Patch version** (same minor, different last number, for example 1.33.x → 1.33.y): bug fixes and security patches, no API changes.
* **VKS build** (same `v1.33.13`, different `-vks.…` part): VKS re-releases the same Kubernetes version when it has its own patch. A higher build number is the newer build.

To see the supported versions:

* On **VKS Portal**: the version picker when creating a cluster or upgrading.
* With **GreenNode CLI**: `grn vks list-cluster-versions`.

{% hint style="warning" %}
Security patches are only released for the versions VKS announces in the release notes. A version still within its support period **does not mean every vulnerability has been patched** — follow the release notes and upgrade proactively when VKS recommends it.
{% endhint %}

***

## Upgrade rules

The following rules apply to both manual and automatic upgrades:

1. **Each upgrade moves at most 1 minor version.** For example, a 1.30 cluster must go 1.30 → 1.31 → 1.32 → 1.33 in order.
2. **Upgrade the Control Plane first, then the Node Groups.** A Node Group cannot be newer than the Control Plane.
3. **A Node Group may trail the Control Plane by at most 1 minor version.** So before upgrading the Control Plane to the next minor, every Node Group must be on the same minor as the Control Plane.

   Example: Control Plane 1.32, Node Group 1.31 → upgrade the Node Group to 1.32 before upgrading the Control Plane to 1.33.
4. **No downgrade.** Once an upgrade succeeds, you cannot go back to the old version. Try it on a test cluster before upgrading a production cluster.
5. Within the same Kubernetes version (same `x.y.z`), you can only move to a **newer VKS build**.
6. **Clusters on 1.34 or earlier cannot be upgraded to 1.35.12, 1.36.8, or 1.37.4 yet.** GreenNode will announce the upgrade plan when it is available. A 1.35.12 cluster can be upgraded to 1.36.8, then to 1.37.4.

***

## Before upgrading

* [ ] **Check for APIs that will be removed** in the target minor version. VKS lists the cluster resources that use the soon-to-be-removed APIs, along with the replacement APIs, at cluster details → **Upgrade** tab → **Upgrade insight**. Move these resources to the new APIs before upgrading.
* [ ] **Check compatibility** of the components you install yourself (ingress controller, operator, service mesh, Helm charts…) with the target version.
* [ ] **Check PodDisruptionBudgets**: a PDB that allows no pod disruption (for example `maxUnavailable: 0`, or `minAvailable` equal to the number of replicas) blocks draining. VKS waits at most 10 minutes for the drain, then deletes the node anyway — pods that could not be evicted are terminated abruptly.
* [ ] **Check quota and balance**: upgrading a Node Group creates temporary extra nodes — see [Cost and quota](#cost-and-quota).
* [ ] **Back up** important data.

***

## What happens during an upgrade

### Control Plane

The Control Plane (kube-apiserver, kube-controller-manager, kube-scheduler…) is managed by VKS and replaced with the new version. During the replacement, **the Kubernetes API may be briefly interrupted**: `kubectl`, CI/CD, or controllers calling the API may see temporary errors. **Workloads running on nodes are not affected.**

You do not need to do anything on nodes or workloads when upgrading the Control Plane.

### Node Group

Node Groups are upgraded with the **surge** mechanism — new nodes are created first, then old nodes are removed:

1. Create a new node with the target version and join it to the cluster.
2. Drain an old node: cordon the node, evict its pods to other nodes (following PodDisruptionBudgets). VKS waits **at most 10 minutes** for the drain.
3. Wait for volumes to detach from the old node (**at most 10 minutes**), then delete the old node. If the wait in step 2 or 3 times out, the old node is still deleted.
4. Repeat until every node in the Node Group is on the new version.

Speed and spare capacity are controlled by each Node Group's upgrade configuration:

| Parameter | Meaning | Default | Range |
|---|---|---|---|
| `maxSurge` | Maximum number of extra new nodes created at the same time | 1 | 1 – 100 |
| `maxUnavailable` | Maximum number of nodes allowed to be unavailable at the same time | 0 | 0 – 100 |

With the defaults (`maxSurge=1`, `maxUnavailable=0`), VKS replaces one node at a time and the number of ready nodes never drops. Raising `maxSurge` makes the upgrade faster but needs more quota and temporary cost.

#### When the new node is not ready

* **Auto Healing on** (default): if a new node does not join the cluster within 30 minutes, or stays in NotReady/Unknown longer than the Auto Healing threshold (10 minutes by default), it is automatically replaced by another node and the upgrade continues. See [Auto Healing](https://docs.greennode.ai/vn/vks/clusters/cau-hinh-auto-healing).
* **Auto Healing off**: the new node keeps its faulty state, the upgrade stops, and the Node Group stays in the **Updating** state. With `maxUnavailable=0`, the old nodes are not deleted, so workloads are unaffected. Contact support with the cluster ID.

***

## Reduce downtime during upgrade

| Cause | Consequence | What to do |
|---|---|---|
| Pod has only 1 replica, or was created directly without a Deployment/StatefulSet | The service stops when the node hosting the pod is drained; directly created pods are not recreated | Use Deployment/StatefulSet, run critical apps with ≥ 2 replicas spread across nodes (`topologySpreadConstraints` or pod anti-affinity) |
| PodDisruptionBudget too strict (`maxUnavailable: 0` or `minAvailable` = number of replicas) | The drain cannot evict pods; after 10 minutes the node is deleted anyway and pods are terminated abruptly — the PDB does not protect the app | Allow at least 1 pod to be disrupted, for example `maxUnavailable: 1`, so pods are evicted in a controlled way |
| Pod uses a Persistent Volume in `ReadWriteOnce` mode (Block Storage) | The volume must detach from the old node and attach to the new one — the pod is interrupted during the move | Run an app with multiple replicas that sync data themselves (StatefulSet), or schedule the upgrade for off-peak hours. Use shared storage (`ReadWriteMany`, for example File Storage) only when the app really needs several nodes writing at once |
| Missing readiness probe / liveness probe | Traffic is routed to pods that are not ready, or a failed pod is not restarted | Configure a readiness probe so traffic only arrives when ready, and a liveness probe for self-recovery |
| Affinity / anti-affinity too strict | Pods cannot find a node to reschedule onto and stay Pending | Loosen the rules, or raise `maxSurge` to have extra nodes during the upgrade |

### Cost and quota

* **Cost:** new nodes are created before old nodes are deleted, so cluster cost **increases temporarily** during the upgrade. If your balance is insufficient, new nodes cannot be created and the upgrade is interrupted.
* **Quota:** the extra nodes (up to `maxSurge` per Node Group) must fit within your quota. If not, request a quota increase before upgrading.

***

## Common errors

| Error message | Cause | What to do |
|---|---|---|
| `Version is not compatible.` | The Control Plane target version is older than the current one or more than 1 minor ahead | Pick a version in the current minor or the next minor |
| `Version is not compatible with node group.` | A Node Group would trail the Control Plane by more than 1 minor after the upgrade | Upgrade the Node Groups to the Control Plane's minor first |
| `A node group is updating. The node group minor version must be the same as the cluster.` | A Node Group is updating on a different minor | Wait for the Node Group to finish updating, then retry |
| `Target version must be strictly newer than current version.` | The Node Group target version is not newer than the current one | Pick a newer version |
| `Target version must not be more than 1 minor version ahead of current version.` | The Node Group jumps more than 1 minor | Upgrade one minor at a time |
| `Target version is not compatible with cluster version.` | The Node Group target version is newer than the Control Plane, or trails it by more than 1 minor | Upgrade the Control Plane first, or pick a version on the same minor as the Control Plane |

If you hit another error or the upgrade hangs for a long time, contact support with the cluster ID.

***

Next: [Manually Upgrade](manually-upgrade.md) · [Automatically Upgrade](automatically-upgrade.md)
