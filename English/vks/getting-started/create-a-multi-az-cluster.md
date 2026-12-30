# Create a Multi-AZ Cluster

Multi-AZ Cluster lets you deploy the Control Plane across multiple Availability Zones, ensuring **High Availability** for your cluster. When an AZ fails, the Control Plane continues to operate from the remaining AZs, with no manual action on your side.

You can create a Multi-AZ Cluster in **Public** or **Private** mode.

To learn more about concepts, architecture, and the comparison between Single-AZ and Multi-AZ, please refer to [Multi-AZ Control Plane](../clusters/multi-az-control-plane.md).

In addition to creating via the Portal, you can also create a Multi-AZ Cluster via [VKS API](https://docs.api.greennode.ai/service-docs/vks-api.html) or [VKS Terraform](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks_cluster).

***

## Prerequisites

To create a Multi-AZ Cluster, you need to ensure the following prerequisites:

### 1. VPC must have DNS enabled

{% hint style="warning" %}
**Important:**

Multi-AZ Control Plane **only supports VPCs with DNS (vDNS) enabled**. If a VPC does not have DNS enabled, it will **not appear** in the dropdown when creating a Multi-AZ Cluster.
{% endhint %}

To enable DNS for your VPC, see [Enable Private DNS Server for VPCs](../../vdns/features.md). If the VPC already has VMs, you need to renew DHCP on those VMs after enabling DNS so that they receive the new DNS configuration.

### 2. Prepare Subnets

* **Minimum 2 subnets** from **2 different Availability Zones**
* All subnets must belong to the **same VPC**
* Subnets must be in **ACTIVE** state
* If you use a **Private Node Group**, the subnet of the Node Group must be `/27` or larger (for example `/24`, `/26`, `/27`)
* If you use **Cilium VPC Native Routing**, the first subnet you select for the cluster and the subnet of each Node Group must have a **Secondary IP range** that is not used by another cluster. See [Cilium VPC Native Routing](../network/cni/using-cni-cilium-vpc-native-routing.md)

Example of valid subnet configuration:

| Subnet Name | AZ     | CIDR         | Valid? |
| ----------- | ------ | ------------ | ------ |
| sub-1A      | HCM-1A | 10.60.0.0/24 | ✅      |
| sub-1B      | HCM-1B | 10.60.1.0/24 | ✅      |

Example of **invalid** subnet configuration:

| Subnet Name | AZ     | CIDR         | Reason for invalidity |
| ----------- | ------ | ------------ | --------------------- |
| sub-1A      | HCM-1A | 10.60.0.0/24 | ❌ Same AZ             |
| sub-2A      | HCM-1A | 10.60.3.0/24 | ❌ Same AZ             |

### 3. VPC must have a Platform Service Subnet

The VPC needs a **Platform Service Subnet** (a default subnet, provided as a VPC feature). This requirement applies to all Multi-AZ Clusters, both Public and Private. This subnet is reserved for the system, so you cannot use it for a Node Group. If your VPC does not have one, see [how to enable the Platform Service Subnet](../../vserver/compute/vpc/virtual-private-cloud-vpc.md#enable-platform-service-subnet).

### 4. Other prerequisites

* At least 1 **SSH key** in **ACTIVE** state. If you do not have an SSH key, please create one following the guide [here.](../../vserver/compute/security/ssh-key-key-pairs.md)
* **kubectl** installed on the device you use to connect to the cluster. The kubectl version should be within one minor version of the cluster version. See the [installation guide](https://kubernetes.io/docs/tasks/tools/).

***

## Create Cluster

To create a Multi-AZ Cluster, follow the steps below:

**Step 1:** Navigate to [https://vks.console.greennode.ai/overview](https://vks.console.greennode.ai/overview)

**Step 2:** If this is your first time using VKS, select **Activate** on the **Overview** screen and wait for the system to initialize your VKS account.

**Step 3:** Select **Create a Cluster.**

**Step 4:** On the cluster creation screen, configure the **Cluster Configuration**:

* Cluster Information:
  * **Cluster Name:** Name for your Cluster. The name must be 5 to 20 characters long, contain only lowercase letters (a-z), digits (0-9), and '-', and start and end with a letter or digit. The name must be unique within the Region and GreenNode account where you are creating the Cluster.
  * **Kubernetes Version:** The Kubernetes version to use for your Cluster. We recommend selecting the latest version unless you need an older version.
  * **Description:** Enter notes for your Cluster to create distinctive markers for easier management in the future.

**Step 5:** Configure the **Network Setting** — this is the most important step for creating a Multi-AZ Cluster:

* **Control Plane Availability:** Select **Multi-AZ** to deploy the Control Plane across multiple Availability Zones.

There are 2 options (on the new VKS infrastructure in the HCM region, every cluster is Multi-AZ, so the Portal does not show this field):

| Option                  | Description                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **Single-AZ** (default) | Deploy the cluster in a single Availability Zone. Suitable for development and testing environments.    |
| **Multi-AZ**            | Deploy the cluster across multiple Availability Zones for High Availability. Recommended for production. |

* **Access mode:** Select **Public** or **Private**. This choice determines how you connect to the kube-api and the costs incurred:

| | Public Cluster | Private Cluster |
| --- | --- | --- |
| **Access to the kube-api** | From the internet, can be restricted with [Whitelist](../clusters/whitelist.md) | Only from within the cluster's VPC |
| **Private Service Endpoint** | Not created | The system automatically creates 4 endpoints (IAM, vCR, vServer, vStorage), which are charged |

{% hint style="warning" %}
**With Private Cluster:** the Private Service Endpoints affect the entire VPC, including resources that do not belong to the cluster. Please read the [notes about Private Service Endpoints](../clusters/multi-az-control-plane.md#important-notes) before creating the cluster.
{% endhint %}

* **Network type:** Select the network type you want to use for your Cluster. VKS supports **Cilium Overlay** and **Cilium VPC Native Routing**.
  * For **Cilium Overlay** network type: Encapsulation Mode is automatically set by the system and cannot be changed. You can modify the **CIDR** (the virtual network range that pods will use).
  * For **Cilium VPC Native Routing** network type: When selecting this network type, the **Node CIDR mask size** field will appear in the Network Setting section. This parameter specifies the CIDR size allocated to each node, determining the number of IP addresses from the Pod IP range that can be assigned to that node. You can select from `/24` to `/26`.

{% hint style="info" %}
**Note about Cilium VPC Native Routing and Multi-AZ:**

When selecting **Cilium VPC Native Routing** combined with **Multi-AZ**, the **Pod IP range** (Default Pod IP range) field will **not appear** in the Network Setting section but is moved to the **Node Group Network Setting** (Step 7). This allows each Node Group in each AZ to configure its own Pod IP range.
{% endhint %}

* **VPC:** Select a VPC with **DNS enabled** from the dropdown. Note: when selecting Multi-AZ, **only VPCs with DNS enabled will be displayed**. If you do not see any VPC in the list, see [how to enable DNS for your VPC](#id-1.-vpc-must-have-dns-enabled).
* **Subnets:** When selecting **Multi-AZ**, the Subnet field changes to a **multi-select dropdown**, allowing you to select multiple subnets:
  * The system will **automatically pre-select the first subnet from each AZ** available in the VPC. For example: If the VPC has subnets in HCM-1A, HCM-1B, HCM-1C → 3 subnets are pre-selected by default (1 subnet/zone).
  * Selected subnets are displayed as **chip/tag**. Click the **(x)** button on a chip to remove that subnet from the selection.
  * You can add/remove subnets but must ensure **at least 2 subnets from 2 different AZs**.

{% hint style="info" %}
**Validation Rules:**

* At least **2 subnets** must be selected
* Subnets must belong to **at least 2 different AZs**
* If 2 subnets from the same AZ are selected, the system will display an error: _"Subnets must belong to at least 2 different Availability Zones"_
{% endhint %}

{% hint style="warning" %}
**Platform Service Subnet:** the VPC must have this subnet before you can select Subnets for a Multi-AZ Cluster. If it does not, an error appears under the **Subnet** field. In that case, select **Create one for the VPC** to create a Platform Service Subnet, or choose another VPC.
{% endhint %}

**Step 6:** Configure the **Default Node Group Configuration**:

* Node Group Information:
  * **Node Group Name**: A descriptive name for your Node Group. The name must be 5 to 15 characters long, contain only lowercase letters (a-z), digits (0-9), and '-', and start and end with a letter or digit.
  * **Number of nodes:** The number of Worker nodes in the Node Group, from 1 node. The maximum depends on the **Nodes / Node Group** limit of your account, see [Usage & Limits](../usage-limits.md).
* Node Group Automation Setting:
  * **Auto Healing:** Automatically detects and replaces failed nodes. This feature is enabled by default.
  * **Auto Scaling:** Automatically increases or decreases the number of nodes in the Node Group.
    * **Minimum node**: the minimum number of nodes in the Node Group.
    * **Maximum node**: the maximum number of nodes the Node Group can scale to.
  * **Node Group upgrade strategy:** Node Group upgrade strategy via **Surge upgrade** method.
    * **Max surge:** limits the number of nodes upgraded simultaneously. Default **Max surge = 1**.
    * **Max unavailable**: limits the number of nodes that cannot be accessed during the upgrade. Default **Max unavailable = 0**.
* Node Group Setting:
  * **Image**: by default, we provide 1 Image type: Ubuntu with containerd.
  * **Instance type**: select the appropriate instance type for Worker nodes based on your usage needs.
* Node Group Volume Setting: **Boot Volume Configuration** – Parameters are set by default by the system to optimize your Cluster.

**Step 7:** Configure the **Node Group Network Setting** — this section differs from Single-AZ Cluster:

* Select the Node Group type:
  * **Public Node Group**: nodes have a Floating IP (Public IP) and access the internet directly.
  * **Private Node Group**: nodes have only private IPs. To let nodes access the internet, for example to pull images from Docker Hub, you need to configure a [NAT Gateway](create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md).
* **VPC:** Inherited from Network Configuration (read-only, cannot be changed).
* **Subnet:** Single-select dropdown, **only displays the subnets selected for the cluster in Step 5**. Each Node Group can only select **1 subnet** (corresponding to 1 AZ).
* **Pod IP range** _(only displayed when Network type = Cilium VPC Native Routing)_: The secondary IP range used to allocate IP addresses for pods on this Node Group. You need to select at least 1 Secondary IP range created from vServer.

{% hint style="info" %}
**Note:**

* The Node Group's AZ is automatically determined based on the selected subnet.
* You can create additional Node Groups in other AZs after the cluster is created.
* To ensure High Availability for workloads, you should create multiple Node Groups in different AZs. This distributes worker nodes across multiple AZs, increasing fault tolerance for your applications.
* When using **Cilium VPC Native Routing**, each Node Group can select its own **Pod IP range**, suitable for allocating network resources per AZ.
{% endhint %}

* Node Group Security Setting: You can select **Security Group and SSH Key** for your Node Group.
* Node Group Metadata Setting: You can enter **Metadata** for your Node Group.

**Step 8:** Configure **Plugins**:

* **Enable BlockStore Persistent Disk CSI Driver**: enable to automatically install the CSI Controller on your Cluster.
* **Enable vLB Native Integration Driver**: enable to automatically install the LB Controller on your Cluster.

**Step 9:** Select **Create Kubernetes cluster.** Please wait a few minutes for us to initialize your Cluster. The Cluster status at this point is **Creating**.

**Step 10:** When the **Cluster** status is **Active**, you can view Cluster information and Node Group information by clicking on the Cluster Name in the **Name** column. In the **Control Plane Availability** column, you will see the value **Multi-AZ**, confirming the cluster was created with the correct configuration.

***

## Connect and verify the newly created Cluster

Multi-AZ Cluster supports both **Public Cluster** and **Private Cluster** access modes. The way you connect to the kube-api depends on the mode you selected in Step 5:

{% hint style="info" %}
**With Public Cluster:**

The kube-api endpoint is exposed to the internet. By default, you can connect to the kube-api from **anywhere** with an internet connection, without being within the VPC. To restrict the IPs that are allowed to connect, use [Whitelist](../clusters/whitelist.md).
{% endhint %}

{% hint style="warning" %}
**With Private Cluster:**

The kube-api endpoint is only accessible from within the VPC. To access the **kube-api** of the Control Plane, you must be **within the VPC** that you selected for the Cluster. If you are not within the VPC, you will not be able to connect to the kube-api.

You can SSH into a server within the same VPC to perform the steps below.
{% endhint %}

After the Cluster has been successfully initialized, you can connect and verify the newly created Cluster by following these steps:

**Step 1:** Navigate to [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)

**Step 2:** The Cluster list is displayed. Select the three-dot icon, then choose **Download config file** to download the kubeconfig file. This file gives full access to your Cluster, so store it securely and do not share it.

**Step 3:** Rename this file to **config** and save it to the **\~/.kube** directory (the full path is **\~/.kube/config**). If this file already exists, back it up first so that you do not overwrite the configuration of another cluster.

**Step 4:** Verify the Cluster using the following commands:

* Run the following command to check **nodes**

```
kubectl get nodes
```

* If the nodes are in the **Ready** state as in the example below, your Cluster has been successfully initialized:

```
NAME                                       STATUS   ROLES    AGE   VERSION
vks-multi-az-cluster-nodegroup-1a-abc123   Ready    <none>   5m    v1.34.13
```

* Run the following command to check **services**

```
kubectl get svc
```

* The output should be similar to:

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   10m
```

{% hint style="info" %}
**Next steps:**

* To ensure High Availability for workloads, you should **create additional Node Groups in other AZs**. Refer to the Node Group management guide [here](../node-groups/README.md).
* To learn more about managing, upgrading, and deleting Multi-AZ Clusters, please refer to [Multi-AZ Control Plane](../clusters/multi-az-control-plane.md).
{% endhint %}
