# Use Terraform to create a Cluster and Node Group

## Overview <a href="#tong-quan" id="tong-quan"></a>

Terraform is an open source tool used to automate the provisioning and management of infrastructure such as virtual machines, networking, storage, and Kubernetes.

With Terraform, you can describe your desired infrastructure in code, then Terraform will perform the necessary operations to create or update the infrastructure to match your description.

***

## **Initialize Cluster and Node Group** <a href="#khoi-tao-cluster-va-node-group" id="khoi-tao-cluster-va-node-group"></a>

To initialize a Kubernetes Cluster using Terraform, you need to perform the following steps:

1. **Access the IAM Portal** here , create a Service Account with [VKS ](https://iam.console.greennode.ai/)**Full Access** authority . Specifically, at the IAM site, you can:
   * Select " **Create a Service Account** ", enter a name for the Service Account and click **Next Step** to assign permissions to the Service Account.
   * Find and select **Policy: VKSFullAccess** then click " **Create a Service Account** " to create a Service Account, **Policy: VKSFullAccess** is created by GreenNode, you cannot delete these policies.
   * After successful creation, you need to save **the Client\_ID** and **Secret\_Key** of the Service Account to perform the next step.
2. **Access the VKS Portal** here **, Activate** [the](https://vks.console.greennode.ai/overview) VKS service on the **Overview tab.** Please wait until we successfully create your VKS account.
3. **Install Terraform:**
   * Download and install Terraform for your operating system from [https://developer.hashicorp.com/terraform/install](https://developer.hashicorp.com/terraform/install) .
4. **Initialize Terraform configuration:**
   * Create a file `variable.tf`and declare Service Account information in this file.
   * Create a file `main.tf`and define the Kubernetes Cluster resources you want to create.

For example:

* The file `variable.tf:`you need to replace the Client ID and Client Secret created in step 1 in this file.

```
variable "client_id" {
  type = string
  default = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
variable "client_secret" {
  type = string
  default = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

{% hint style="info" %}
The HCM examples create a Multi-AZ 1.37.4 cluster on the new VKS infrastructure. Enable vDNS and the **Platform Service Subnet** on the VPC first, see the [Multi-AZ Cluster prerequisites](create-a-multi-az-cluster.md). If 1.37.4 is not available to your account, choose another version from the [Kubernetes versions](../reference/phien-ban-ho-tro-kubernetes.md) page.
{% endhint %}

* The file `main.tf:`in this example I initialize a Cluster and a Node Group has the following information:
  * Cluster name: my-cluster
  * K8S Version: v1.37.4
  * Mode: Public Cluster and Public Node Group
  * Node Group name: my-nodegroup
  * Turn on AutoScaling: scale from 0 to 5 nodes

**Attention:**

* In the main.tf file, to initialize a cluster with a node group, you must pass in the following parameters:

```
  vpc_id          = "net-xxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxxx"
  subnet_id       = "sub-xxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxxx"   # Single-AZ clusters and every Node Group
  list_subnet_ids = ["sub-xxxxxxxxxx","sub-yyyyyyyyyy"]          # Multi-AZ clusters, with az_strategy = "MULTI"
  ssh_key_id      = "ssh-xxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxxx"
```

* The sample file `main.tf`helps you create Cluster and Node Group according to the configuration above:

```
terraform {
  required_providers {
    vngcloud = {
      source  = "vngcloud/vngcloud"
      version = "1.3.25"
    }
  }
}

provider "vngcloud" {
  token_url        = "https://iamapis.vngcloud.vn/accounts-api/v2/auth/token"
  client_id        = var.client_id
  client_secret    = var.client_secret
  vserver_base_url = "https://hcm-3.api.vngcloud.vn/vserver/vserver-gateway"
  vlb_base_url     = "https://hcm-3.api.vngcloud.vn/vserver/vlb-gateway"
}

resource "vngcloud_vks_cluster" "primary" {
  name      = "my-cluster"
  description = "VNGCLOUD uses terraform"
  version = "v1.37.4-vks.1797822000"
  cidr      = "172.16.0.0/16"
  enable_private_cluster = false
  network_type = "CILIUM_OVERLAY"
  vpc_id    = "net-xxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxxx"
  az_strategy = "MULTI"
  list_subnet_ids = ["sub-xxxxxxxxxx","sub-yyyyyyyyyy"]
  enabled_load_balancer_plugin = true
  enabled_block_store_csi_plugin = true
}

resource "vngcloud_vks_cluster_node_group" "primary" {
  cluster_id= vngcloud_vks_cluster.primary.id
  name= "my-nodegroup"
  num_nodes = 3
  auto_scale_config {
    min_size = 0
    max_size = 5
  }
  upgrade_config {
    strategy = "SURGE"
    max_surge = 1
    max_unavailable = 0
  }
  subnet_id = "sub-xxxxxxxxxx"
  flavor_id = "flav-9e88cfb4-ec31-4ad4-8ba5-243459f6dc4b"
  disk_size = 20
  disk_type = "vtype-61c3fc5b-f4e9-45b4-8957-8aa7b6029018"
  enable_private_nodes = false
  ssh_key_id= "ssh-xxxxxxxx-xxxx-xxxxx-xxxx-xxxxxxxxxxxx"
  labels = {
    "mylabel" = "vngcloud"
  }
  taint {
    key    = "mykey"
    value  = "myvalue"
    effect = "PreferNoSchedule"
  }
}
```

1. **Initialize Terraform:**

* Run the command `terraform init.`This command will download the necessary plugins and initialize the Terraform state.

1. **Apply Terraform configuration:**

* Run command `terraform apply.`This command will create a Kubernetes Cluster as described in the `main.tf`.

See more about how to use Terraform to work with VKS [here](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vks\_cluster) .
