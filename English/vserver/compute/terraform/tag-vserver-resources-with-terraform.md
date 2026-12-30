# Tag vServer Resources with Terraform

Starting with version **v1.3.24**, Terraform Provider for GreenNode supports the `tags` argument to add, change, and remove tags (key/value pairs) on vServer resources. Changes to `tags` are applied in place and do not recreate the resource.

{% hint style="warning" %}
**Read this before you upgrade the provider**

Terraform manages **all** user tags on a resource. If a resource already has tags added outside Terraform (for example, on the Portal) and its configuration does not declare `tags`, the next `terraform apply` **removes those tags**. To keep them, see [Keep tags added outside Terraform](tag-vserver-resources-with-terraform.md#keep-tags-added-outside-terraform).
{% endhint %}

### **Supported resources**

| Resource | Terraform resource |
| --- | --- |
| Server | [`vngcloud_vserver_server`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_server) |
| Volume | [`vngcloud_vserver_volume`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_volume) |
| Network Interface | [`vngcloud_vserver_network_interface`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_network_interface) |
| Virtual IP | [`vngcloud_vserver_vip`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_vip) |
| Network (VPC) | [`vngcloud_vserver_network`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_network) |
| Security Group | [`vngcloud_vserver_secgroup`](https://registry.terraform.io/providers/vngcloud/vngcloud/latest/docs/resources/vserver_secgroup) |

### **Requirements**

* Terraform is installed and the provider is configured as described in [Manage vServer with Terraform](manage-vserver-with-terraform.md).
* The provider version is **1.3.24** or later.
* The service account has the following permissions, in addition to the permissions needed to manage the resource itself:

| Permission | Purpose |
| --- | --- |
| `vserver:ListTagByResourceId` | Read the tags of a resource. The `vServerFullAccess` and `vServerReadOnlyAccess` policies already include it |
| `vserver:UpdateTag` | Add, change, or remove tags on an existing resource |

### **Steps**

**Step 1:** Set the provider version in `main.tf`:

```hcl
terraform {
  required_providers {
    vngcloud = {
      source  = "vngcloud/vngcloud"
      version = ">= 1.3.24"
    }
  }
}
```

Then download the new version:

```bash
terraform init -upgrade
```

**Step 2:** Add `tags` to the resource. Example for a Server:

```hcl
resource "vngcloud_vserver_server" "server" {
  project_id        = "pro-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  name              = "example-server"
  encryption_volume = false
  flavor_id         = "flav-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  image_id          = "img-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  network_id        = "net-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  subnet_id         = "sub-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  root_disk_size    = 20
  root_disk_type_id = "vtype-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

  tags = {
    env  = "prod"
    team = "backend"
  }
}
```

The other resources use the same `tags` syntax. Example for a Security Group:

```hcl
resource "vngcloud_vserver_secgroup" "secgroup" {
  project_id = "pro-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  name       = "example-secgroup"

  tags = {
    env = "prod"
  }
}
```

**Step 3:** Preview the changes, and check carefully for `tags` lines being removed (marked with `-`):

```bash
terraform plan
```

**Step 4:** Apply the changes:

```bash
terraform apply
```

### **Change and remove tags**

| You want to | What to declare | Result |
| --- | --- | --- |
| Add, change, or remove a tag | Edit the key/value pairs in `tags` | Updated in place, the resource is not recreated |
| Remove all tags | Set `tags = {}` or remove `tags` | All user tags are removed |
| Restore tags changed on the Portal | Keep the configuration as is | `terraform plan` detects the difference, and `terraform apply` restores the configured tags |

### **Keep tags added outside Terraform** <a href="#keep-tags-added-outside-terraform" id="keep-tags-added-outside-terraform"></a>

You have two options:

* Declare the existing tags in `tags` so that Terraform manages them.
* Add `ignore_changes` so that Terraform does not change the tags of the resource after it is created:

```hcl
resource "vngcloud_vserver_server" "server" {
  # ...

  lifecycle {
    ignore_changes = [tags]
  }
}
```

{% hint style="info" %}
With `ignore_changes = [tags]`, changes to `tags` in your configuration are also not applied to existing resources.
{% endhint %}

### **Tag rules**

| Rule | Value |
| --- | --- |
| Length | Keys and values must each be 3 to 255 characters |
| Allowed characters | Unaccented letters, digits, and `_` `.` `-` `/` |
| Tags per resource | Limited by the project quota, 10 by default |
| Letter case | Case-insensitive within a project. If `env=prod` already exists, `env=Prod` reuses that tag and is still displayed as `prod` |

### **Notes**

* **System tags:** Tags set by GreenNode (for example, `vng.createdBy` and `vng.zone`) are not shown in the Terraform state and are never changed by Terraform. Avoid keys that start with `vng.`.
* **Boot volume:** The boot volume receives the server tags only **when the server is created**. Changing the server tags later does not update the boot volume tags.
* **Editing on the Portal:** Tags that contain `.` or `/` can be viewed and deleted on the Portal, but not edited there.
* **Scheduled Task:** If you use [Scheduled Tasks by tag](../operation-and-maintenance/create-and-manage-scheduled-tasks.md), changing tags with Terraform also changes which servers the task applies to.

### **Troubleshooting**

| Error message | Cause | Solution |
| --- | --- | --- |
| `Unsupported argument` at `tags` | The provider in use is older than 1.3.24 | Update `version`, then run `terraform init -upgrade` |
| `invalid key ...` or `invalid value ...: must be 3-255 characters of letters, digits, '_', '.', '-', '/'` | The key or value has an invalid length or character. For example, `version = "v1"` fails because the value has only 2 characters | Correct the key or value to follow the tag rules |
| `keys ... differ only by case; tag keys are case-insensitive` | Two keys differ only by letter case, for example `Env` and `env` | Keep only one of the keys |
| `cannot read tags of ...: missing permission "vserver:ListTagByResourceId"` | The service account cannot read tags | Add `vserver:ListTagByResourceId` to the policy |
| `cannot update tags of ...: missing permission "vserver:UpdateTag"` | The service account cannot change tags | Add `vserver:UpdateTag` to the policy |
