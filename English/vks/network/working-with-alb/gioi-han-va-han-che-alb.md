# ALB Limitation

### Note <a href="#restrictionsandlimitationsalb-gioihan" id="restrictionsandlimitationsalb-gioihan"></a>

A few notes about the limitations of ingressing an ALB into a cluster:

* A cluster can have multiple Ingresses, each Ingress containing resource information for a single ALB.
* One ALB can be used for many Ingress. From there, one ALB can be used for many clusters but must ensure these clusters have the same **Subnet** .
* An ALB can include many listeners, many pools, and many policies. For limits on the number of listeners, number of pools, number of policies, please refer to [Resource Limits](https://docs.greennode.ai/en/vserver/compute/quota-limit).

***

### Limit <a href="#restrictionsandlimitationsalb-hanche" id="restrictionsandlimitationsalb-hanche"></a>

* Ingress controller manager needs to configure annotations to specify ALB properties, such as protocol, port,... These annotations may vary depending on the cloud service provider, currently with **vngcloud ingress controller** is being used. provides a reference annotation list at [Configuration for an Application Load Balancer](https://docs-vngcloud-vn.translate.goog/vng-cloud-document/v/vn/vks/network/working-with-alb/cau-hinh-cho-mot-application-load-balancer) . We will further upgrade this part in the next release versions.
* Currently, vLB does not support the strip path feature in Load Balancer Layer 7, we will soon integrate this feature in the future.
* Changing the name or size (Rename, Resize) of the Load Balancer resource on vServer Portal can cause incompatibility with resources on the Kubernetes Cluster. This can lead to resources becoming inactive on the Cluster, or resources being resynchronized, or resource information between vServer Portal and the Cluster not matching. To prevent this problem, use `kubectl`Cluster resource management.
* When you delete an Ingress:
  * An ALB created by VKS is deleted when the **last** Ingress using it is deleted (including Ingresses in other namespaces or clusters that point to it via `load-balancer-id`). An ALB created on the vLB Portal and attached via `load-balancer-id` is never deleted; the Controller only removes the listeners, pools, and policies it created. If you need the ALB (and its public IP) to outlive the Ingress, create the ALB on the Portal first.
  * Switching `load-balancer-id` to another ALB: the old ALB is not deleted, only the Ingress's listeners, pools, and policies are removed.
  * Certificates imported from a Secret are not yet deleted automatically when the Ingress is deleted; you can delete them on the vLB Portal once no listener uses them. Certificates specified via `certificate-ids` are never deleted.
