# Automatically Upgrade

Automatically Upgrade (Regular Upgrade) is VKS upgrading your cluster on **the days and time you choose**, keeping the cluster on the latest version. The feature is optional: you turn it on or off with **Enable Automatic Upgrade**.

Regular Upgrade follows the [Upgrade rules](README.md#upgrade-rules): at most 1 minor version per run, Control Plane first then Node Groups, no downgrade.

{% hint style="info" %}
If you do not enable Regular Upgrade, VKS **does not upgrade** your cluster automatically, even when a security patch is available. Follow the release notes and [upgrade manually](manually-upgrade.md) when VKS recommends it.
{% endhint %}

***

## Regular Upgrade

### Which version the system upgrades to

Each run moves the cluster **one step**:

* If any Node Group trails the Control Plane: this run only upgrades the Node Groups to the Control Plane version.
* Otherwise: upgrade the Control Plane, then the Node Groups to **the latest version in the current or next minor** that VKS allows for automatic upgrades.

{% hint style="warning" %}
Regular Upgrade **includes minor version upgrades**. For example, a 1.31.x cluster may go to 1.32.x in one run and to 1.33.x in the next week's run. A new minor version may remove old APIs — while Regular Upgrade is on, check [APIs that will be removed](README.md#before-upgrading) regularly. If you need to control when a new minor is adopted, turn Regular Upgrade off and upgrade manually.
{% endhint %}

A newly released version may not be selected for Regular Upgrade right away; you can still [upgrade manually](manually-upgrade.md) to that version.

### Schedule

* You choose **one or more weekdays** and **a time** (24-hour format, for example `20:00`, Vietnam time UTC+07:00).
* The first upgrade runs **at least 6 days** after you save the schedule, giving you time to prepare.
* About **6 days before** each run, VKS emails you the current version, the target version, and the run time.
* After each run, VKS schedules the next one on the weekdays you chose — **only when a newer version exists**. If the cluster is already on the newest allowed version, there is no email and no run.
* Each cluster has at most one pending upgrade at a time.

<details>

<summary>Example: choose every Tuesday at 20:00</summary>

Suppose today is **Monday, 14/12/2026**, the cluster is on 1.31, and 1.32 and 1.33 are available.

* **16/12/2026 (Wednesday):** email about upgrade run 1.
* **22/12/2026 (Tuesday) 20:00:** run 1, the cluster moves to 1.32.
* **23/12/2026 (Wednesday):** email about upgrade run 2.
* **29/12/2026 (Tuesday) 20:00:** run 2, the cluster moves to 1.33.
* After that there is no newer version → no email, no run until VKS releases a new version.

The nearest Tuesday (15/12) is skipped because 6 days have not passed since the schedule was saved.

</details>

### When a run is skipped or postponed

* **You change the schedule or turn Regular Upgrade off** before the run time: the announced run is cancelled; the new schedule is recalculated from scratch (at least 6 days).
* **You already upgraded manually** to the target version before the run time: the run has nothing left to do. You can ignore the email you received.
* **The cluster is not Active**, or a Node Group is not Active/Degraded (for example it is updating): the system does not schedule an upgrade.
* **System load:** VKS limits how many clusters upgrade per day, so a run may move to the next cycle. A run also moves to the next cycle if it cannot start within about 3 hours after the scheduled time.

A Node Group in the **Error** state is not upgraded automatically.

***

## Configure Regular Upgrade

### When creating a cluster (VKS Portal)

**Step 1:** Go to [VKS Portal](https://vks.console.greennode.ai/overview) and select **Create a Cluster**.

**Step 2:** In the **Cluster Upgrade Policy** section:

* Select **Enable Automatic Upgrade** to turn on Regular Upgrade, then choose:
  * **Weekdays**: one or more days (for example Monday, Thursday).
  * **Time**: for example 20:00.
* Clear **Enable Automatic Upgrade** to turn Regular Upgrade off.

![Cluster Upgrade Policy when creating a cluster](../../.gitbook/assets/vks_autoupgrade1.png)

**Step 3:** Select **Create Kubernetes cluster** and wait for the cluster to move from **Creating** to **Active**.

### For an existing cluster (VKS Portal)

**Step 1:** Open the cluster details and select the **Upgrade** tab. The first item shows the **Automatic upgrade** state (Enabled/Disabled) and the current **Upgrade window**. Click the **Edit** (pencil) icon to open the **Edit Maintenance policy** dialog. The cluster must be **Active**.

**Step 2:** Turn **Enable Automatic Upgrade** on or off, then choose the days and time.

![Turn Enable Automatic Upgrade on or off](../../.gitbook/assets/vks-enable-automatic-upgrade.png)

**Step 3:** Click **Save**. The new schedule is recalculated from the save time (the first run is at least 6 days later).

### Using GreenNode CLI

```bash
# Turn on or change the schedule: Monday and Thursday, 20:00
grn vks config-auto-upgrade --cluster-id <cluster-id> --weekdays Mon,Thu --time 20:00

# Turn Regular Upgrade off
grn vks delete-auto-upgrade-config --cluster-id <cluster-id>
```

### Using Terraform

Declare the `auto_upgrade_config` block in the `vngcloud_vks_cluster` resource. Changes are applied in place and do not recreate the cluster.

```hcl
resource "vngcloud_vks_cluster" "primary" {
  # ...
  auto_upgrade_config {
    weekdays = "mon,thu"
    time     = "20:00"
  }
}
```

Details: [Terraform Registry — vngcloud_vks_cluster](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster).
