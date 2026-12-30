# Multi-AZ Control Plane

## Overview

**Multi-AZ Control Plane** lets you deploy a Kubernetes Cluster with its Control Plane distributed across multiple Availability Zones (AZs), ensuring **High Availability** (HA) for your cluster.

### What is Multi-AZ Control Plane?

In the Multi-AZ model, the Control Plane components (API Server, Controller Manager, Scheduler, etcd) are deployed across multiple AZs. This ensures that:

* If one AZ fails, the Control Plane continues to operate from the remaining AZs
* Failover is automatic, with no manual action on your side. Connections to the kube-api may be briefly interrupted while traffic is redirected

Multi-AZ is an option for Control Plane availability and works with both **Public Cluster** and **Private Cluster**. See [Multi-AZ with Public Cluster and Private Cluster](#multi-az-with-public-cluster-and-private-cluster).

To create a Multi-AZ Cluster, please refer to the guide [here](../getting-started/create-a-multi-az-cluster.md).

### Why use Multi-AZ?

The Control Plane of a Single-AZ Cluster also has multiple replicas, but they are all in the same AZ. The cluster can tolerate the failure of a single host, but not the failure of the whole AZ.

| When the AZ hosting the Control Plane fails | Single-AZ | Multi-AZ |
| --- | --- | --- |
| **kubectl, CI/CD, deployments** | Unavailable until the AZ recovers | Continue to work, with a possible brief interruption |
| **Pod recreation, autoscaling, replacement of failed nodes** | Stop working | Continue to work |
| **Pods on nodes in other AZs** | Keep running, but are not recreated if they fail | Keep running and are managed by Kubernetes |
| **Pods on nodes in the failed AZ** | Stop and are not recreated in another AZ | Are recreated in another AZ if nodes there have enough resources and the pods are not tied to a volume in the failed AZ |

{% hint style="warning" %}
You need to select Multi-AZ **when you create the cluster**, because it cannot be changed later. The feature is currently provided **free of charge**.
{% endhint %}

### Make your applications tolerate an AZ failure

Multi-AZ Control Plane protects only the Control Plane. To keep your applications serving when an AZ fails, you need to:

1. **Create multiple Node Groups in at least 2 different AZs.** Each Node Group is in only 1 AZ, so one Node Group is not enough
2. **Run 2 or more replicas** and spread them across AZs with `topologySpreadConstraints`
3. **Reserve enough resources** so that nodes in the remaining AZs can take on more pods
4. **Replicate data at the application layer** if you use Persistent Volumes, because each volume belongs to only one AZ

Example of a Deployment whose replicas are spread across AZs:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.bs.csi.vngcloud.vn/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
      containers:
        - name: web
          image: nginx:1.27
```

* `topology.bs.csi.vngcloud.vn/zone` is the label that shows the AZ of a node on VKS. To view the AZ of each node, run `kubectl get nodes -L topology.bs.csi.vngcloud.vn/zone`
* `ScheduleAnyway` lets pods run in the remaining AZs when an AZ fails. With `DoNotSchedule`, pods may stay in the `Pending` state in this situation

### Comparison between Single-AZ and Multi-AZ Cluster

| Feature | Single-AZ | Multi-AZ |
| --- | --- | --- |
| **Control Plane Availability** | Multiple replicas in the same AZ | Multiple replicas across AZs |
| **Fault Tolerance** | Tolerates the failure of a single host, not of the whole AZ | Tolerates the failure of one AZ |
| **Control Plane Cost** | Free | Free during the initial release phase |
| **Latency** | Low (same AZ) | Slightly higher (cross-AZ for the Control Plane) |
| **VPC DNS (vDNS)** | Optional | Required |
| **Platform Service Subnet** | Required only for Private Cluster | Required |
| **Use Case** | Development, Testing | Production, Mission-critical |
| **Subnet Requirement** | 1 subnet | Minimum 2 subnets from 2 different AZs |
| **Node Group** | 1 AZ (1 subnet) | 1 AZ per Node Group (select 1 subnet from the cluster's subnet list) |

### When should you use Multi-AZ Cluster?

* **Production workloads**: Applications that require high uptime and minimal downtime
* **Mission-critical applications**: Payment systems, transactions, critical data
* **High Availability**: When you need the cluster to remain operational even if an AZ fails

{% hint style="info" %}
**Note:**

* **Multi-AZ Cluster** is recommended for **production** environments
* **Single-AZ Cluster** is suitable for **development** and **testing** environments
* On the new VKS infrastructure in the HCM region, every new cluster is Multi-AZ and there is no Single-AZ option. See [Release notes](../announcements/release-notes.md)
* Multi-AZ protects the cluster when one AZ in the region fails. It does not replace data backups
{% endhint %}

***

## Multi-AZ with Public Cluster and Private Cluster

When you create a Multi-AZ Cluster, you also select the Public or Private access mode. The two modes differ as follows:

| | Public Cluster + Multi-AZ | Private Cluster + Multi-AZ |
| --- | --- | --- |
| **Access to the kube-api** | From the internet, can be restricted with [Whitelist](whitelist.md) | Only from within the cluster's VPC |
| **Private Service Endpoint** | Not created | The system automatically creates 4 endpoints (IAM, vCR, vServer, vStorage), which are charged |
| **Node internet access** | Public Node Group: direct access. Private Node Group: requires a [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) | Public Node Group: direct access. Private Node Group: requires a [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) |

Both modes require a VPC that has DNS enabled and has a Platform Service Subnet.

***

## Multi-AZ Control Plane Architecture

The diagram below illustrates the architecture of a Multi-AZ Cluster:

<figure><img src="../../.gitbook/assets/VKS_HA&#x26;Multi AZ.png" alt=""><figcaption></figcaption></figure>

**Key components:**

* **Control Plane**: Distributed across multiple AZs, including API Server, Controller Manager, Scheduler, etcd
* **etcd cluster**: Replicated across AZs to ensure data consistency
* **vLB Multi-AZ**: Load Balancer that distributes traffic to the Control Plane across AZs

***

## Managing Multi-AZ Cluster

### Viewing Cluster information on the list page

On the Kubernetes Cluster list page, you can identify Multi-AZ Clusters through the **Control Plane Availability** column:

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-list-page.png" alt=""><figcaption></figcaption></figure>

| Value | Meaning |
| --- | --- |
| **Single-AZ** | The Control Plane is in 1 AZ |
| **Multi-AZ** | The Control Plane is distributed across multiple AZs |

### Viewing Cluster details

When accessing the detail page of a Multi-AZ Cluster:

**1. General Information**

Displays an additional **Control Plane Availability** field with the value **Multi-AZ**.

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-detail-general-info.png" alt=""><figcaption></figcaption></figure>

**2. Subnet**

The **Subnet** field displays the first subnet of the cluster. Select **View all** to see all subnets, including the Subnet ID, name, CIDR, and AZ of each subnet. To copy a Subnet ID, select the **copy** icon next to it.

<figure><img src="../../.gitbook/assets/vks-multi-az-cluster-detail-network.png" alt=""><figcaption></figcaption></figure>

**3. Node Group Tab**

The Node Group details display the **Subnet** along with the corresponding **AZ**, helping you identify which AZ the Node Group is deployed in.

### Upgrade Control Plane

The Control Plane upgrade process for a Multi-AZ Cluster is **the same** as for a Single-AZ Cluster:

1. Navigate to the cluster detail page
2. Upgrade the Control Plane to a new version following the guide [here](../upgrade-kubernetes-version/manually-upgrade.md#upgrading-control-plane)

{% hint style="info" %}
**Multi-AZ Cluster upgrade characteristics:**

* The system performs a **rolling upgrade** across all AZs
* The cluster remains **available** during the upgrade
* Running workloads are **not interrupted**
{% endhint %}

### Delete Cluster

The process for deleting a Multi-AZ Cluster is **similar** to a Single-AZ Cluster:

1. Navigate to [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)
2. Select the cluster you want to delete and choose **Delete**
3. Confirm the deletion

{% hint style="warning" %}
**Notes when deleting a Multi-AZ Cluster:**

When deleting a cluster, the system will:

* Delete all **Control Plane components** across **all AZs**
* Delete all **Node Groups** and **Worker Nodes**
* Release **network resources** (subnets will remain in the VPC)
* Delete the cluster's default **Security Group**
* Delete the cluster's default **Load Balancer**

The following resources **may not be automatically deleted**:

* Load Balancers integrated into the cluster by you
* Persistent Volumes integrated into the cluster by you
{% endhint %}

***

## Limitations and Notes

### Current Limitations

| Limitation | Description |
| --- | --- |
| **Cannot convert** | Cannot convert a cluster from Single-AZ to Multi-AZ (or vice versa) after creation |
| **Cannot change subnets** | Cannot add/remove subnets after creating a Multi-AZ Cluster |
| **Node Group remains Single-AZ** | Each Node Group only supports deployment in 1 subnet (1 AZ) |
| **VPC DNS required** | The VPC must have DNS enabled to create a Multi-AZ Cluster |
| **Platform Service Subnet required** | The VPC must have a Platform Service Subnet to create a Multi-AZ Cluster. Currently, only VPCs with a `/16` CIDR support this subnet. See [how to enable it](../../vserver/compute/vpc/virtual-private-cloud-vpc.md#enable-platform-service-subnet) |

### Important Notes

{% hint style="success" %}
**Regarding cost:**

The Multi-AZ Control Plane feature is currently provided **free of charge** for both Public Cluster and Private Cluster. When official pricing is available, GreenNode will publish it on the [Announcements and Updates](../announcements/README.md) page.

**Private Cluster** incurs additional costs for **4 Private Service Endpoints** (IAM, vCR, vServer, vStorage). Public Cluster does not incur these costs.
{% endhint %}

{% hint style="warning" %}
**Regarding Private Service Endpoints (Private Cluster only):**

A Multi-AZ Private Cluster uses the **Multi-AZ Private Service Endpoint (PSE)**, which operates at the **VPC level**, unlike the PSE of a Single-AZ Private Cluster. Please note:

* **Affects the entire VPC**: When calling the vCR, IAM, vServer, and vStorage services, **all resources in the VPC** (including resources that do not belong to the cluster) **go through the PSE**.
* **Do not delete the PSE**: Deleting the PSE affects not only the cluster but also all other resources in the VPC that are using these services.
* **Operators and internal services**: Operators on the cluster access **vServer**, **IAM**, and **vStorage** through the PSE to function.
* **Internet access**: Nodes in a **Private Node Group** cannot connect to the internet by default. If needed, use a [NAT Gateway](../getting-started/create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md).
* **Pull images**: Nodes pull images from **vContainer Registry (vCR)** through the PSE. Nodes in a Private Node Group without a NAT Gateway cannot pull images from external registries (Docker Hub, ghcr.io, quay.io...).
* **Access to the kube-api**: You must be **within the VPC** that the cluster uses.

For details, refer to [Create a Private Cluster](../getting-started/create-a-private-cluster.md) and [Create a Multi-AZ Cluster](../getting-started/create-a-multi-az-cluster.md).
{% endhint %}

{% hint style="info" %}
**Regarding Node Groups:**

* When creating a cluster, the first Node Group can only select 1 subnet from the list of subnets configured for the cluster
* To ensure HA for workloads, you should create additional Node Groups in other AZs after the cluster is created. See [Make your applications tolerate an AZ failure](#make-your-applications-tolerate-an-az-failure)
{% endhint %}

{% hint style="info" %}
**Regarding cross-AZ latency:**

Traffic between AZs may have slightly higher latency than traffic within the same AZ. This is the trade-off for High Availability.
{% endhint %}

***

## FAQ

### 1. Can I convert a cluster from Single-AZ to Multi-AZ?

**No.** Currently, VKS does not support changing the Control Plane Availability after a cluster has been created. You need to create a new cluster with the Multi-AZ configuration, then move your workloads by following [Migrate Cluster from VKS to VKS](../migration/migrate-cluster-from-vks-to-vks.md).

### 2. Will my Node Group automatically be distributed across multiple AZs?

**No.** Each Node Group is deployed in only 1 AZ (1 subnet). To distribute workloads across multiple AZs, you need to create multiple Node Groups in different AZs. See [Make your applications tolerate an AZ failure](#make-your-applications-tolerate-an-az-failure).

### 3. What happens when an AZ fails?

When 1 AZ fails:

* The **Control Plane** continues to operate from the remaining AZs. Connections to the kube-api may be briefly interrupted while the system redirects traffic
* **Node Groups** in that AZ will not be available
* Kubernetes automatically recreates the pods on nodes in other AZs, if you have Node Groups in other AZs and those nodes have enough resources
* Pods that use a Persistent Volume (Block Storage) cannot move to another AZ, because a volume belongs to only one AZ. For these applications, you should run multiple replicas in multiple AZs and replicate data at the application layer

### 4. Why can't I select a VPC or Subnet when creating a Multi-AZ Cluster?

* **The VPC is not displayed in the list**: The VPC does not have **DNS** enabled. Please [enable DNS for the VPC](../../vdns/features.md) before creating a Multi-AZ Cluster.
* **The Portal shows an error under the Subnet field**: The VPC does not have a **Platform Service Subnet**. Select **Create one for the VPC** to create it, or see [how to enable the Platform Service Subnet](../../vserver/compute/vpc/virtual-private-cloud-vpc.md#enable-platform-service-subnet).

### 5. Can I select multiple subnets from the same AZ for a Multi-AZ Cluster?

You can select multiple subnets, but you must ensure the subnets belong to **at least 2 different AZs**. If all subnets belong to the same AZ, the system will display a validation error.

### 6. Can nodes in a Multi-AZ Cluster access the internet?

It depends on the Node Group type. Nodes in a **Public Node Group** access the internet directly, while nodes in a **Private Node Group** need a NAT Gateway. See the table in [Multi-AZ with Public Cluster and Private Cluster](#multi-az-with-public-cluster-and-private-cluster).
