# Create a Private Cluster

With a **Private Cluster**, the kube-api is only accessible from within your VPC and is not exposed to the internet. Connections between nodes and the control plane, between clients and the control plane, and between nodes and GreenNode services (IAM, vCR, vServer, vStorage) all go through the private network. Private Cluster is suitable for **services that require strict access control and compliance with security and data privacy regulations**.

Private mode applies to the control plane of the cluster. Whether nodes can access the internet depends on the **Node Group type** you select, see [Select the Node Group type](#select-the-node-group-type).

## Model <a href="#khoitaomotpublicclustervoiprivatenodegroup-dieukiencan" id="khoitaomotpublicclustervoiprivatenodegroup-dieukiencan"></a>

**Components**

* **Control plane**: Managed by GreenNode, responsible for coordinating and managing the entire cluster.
* **Nodes**: Worker nodes that run in your VPC and belong to a Public Node Group or Private Node Group. Nodes always connect to the control plane through a private address.
* **Private Load Balancer**: Managed by GreenNode, responsible for helping nodes communicate with the Control Plane over the private network.
* **Private Service Endpoint**: When you create a private cluster, the system automatically creates 4 endpoints to help connect to other services on GreenNode including:
  * **Endpoint** to connect to the **IAM** service (Endpoint Name: vks-iam-endpoint-...)
  * **Endpoint** to connect to the **vCR** service (Endpoint Name: vks-vcr-endpoint-...)
  * **Endpoint** to connect to the **vServer** service (Endpoint Name: vks-vserver-endpoint-...)
  * **Endpoint** to connect to the **vStorage** service (Endpoint Name: vks-vstorage-endpoint-...)

You can view information about the 4 private service endpoints through the vServer portal by following the link [here](https://hcm-3.console.greennode.ai/vserver/vnetwork/endpoint/list).

{% hint style="info" %}
**Note:**

* **Do not delete or edit Private Service Endpoints**: The cluster needs these 4 service endpoints to operate. The system does not automatically recreate a deleted endpoint. If you accidentally delete or edit one, please contact the [GreenNode support team](https://helpdesk.greennode.ai/portal/en/home).
* **Reuse Private Service Endpoints:** Service endpoints can be used by multiple private clusters. When private clusters share a VPC, we will reuse them for these clusters.
* **Delete Private Service Endpoints automatically:** When you delete a cluster, if there are no more clusters that reuse these service endpoints, the system will automatically delete them.
* **Cost of using Private Service Endpoint:** Using a private cluster will incur additional costs for 4 private service endpoints, but it brings many security benefits to your project. Please carefully consider the factors to decide whether to use public or private for your cluster.
* **On VKS, the vCR domain used to pull/push images differs between the HCM and HAN Regions**. Please pay attention to avoid confusion. Specifically:
  * **For Region HCM**: use the domain `vcr.vngcloud.vn`
  * **For Region HAN**: use the domain `vcr-han.vngcloud.vn`
{% endhint %}

### Select the Node Group type

Private Cluster works with both Node Group types:

| | Private Node Group | Public Node Group |
| --- | --- | --- |
| **Node IP address** | Private IP only | Private IP and Floating IP (Public IP) |
| **Node internet access** | No, unless you configure a [NAT Gateway](create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) | Direct access |
| **Pull images from external registries** (Docker Hub, ghcr.io, quay.io...) | Requires a NAT Gateway | Yes |
| **Pull images from vCR** | Through the Private Service Endpoint | Through the Private Service Endpoint |
| **Connection to the kube-api** | Over the private network | Over the private network |

{% hint style="warning" %}
If you need to isolate nodes from the internet, select **Private Node Group**. Nodes in a Public Node Group have a Public IP, so you need to configure a **Security Group** to control the connections to the nodes.
{% endhint %}

***

## Prerequisites <a href="#khoitaomotpublicclustervoiprivatenodegroup-dieukiencan-1" id="khoitaomotpublicclustervoiprivatenodegroup-dieukiencan-1"></a>

To be able to initialize a **Cluster** and **Deploy** a **Workload**, you need:

* At least 1 **VPC** and 1 **Subnet** in **ACTIVE** state. If you do not have a VPC or Subnet yet, please create them following the guide [here.](../../vserver/compute/vpc/virtual-private-cloud-vpc.md)
* The VPC has a **Platform Service Subnet** (a default subnet, provided as a VPC feature). Private Clusters, both Single-AZ and Multi-AZ, require it. If your VPC does not have one, see [how to enable the Platform Service Subnet](../../vserver/compute/vpc/virtual-private-cloud-vpc.md#enable-platform-service-subnet).
* If you use a **Private Node Group**, the subnet of the Node Group must be `/27` or larger (for example `/24`, `/26`, `/27`).
* If you create a **Multi-AZ** Private Cluster, you need to enable DNS for the VPC and prepare at least 2 subnets from 2 different AZs. See [Create a Multi-AZ Cluster](create-a-multi-az-cluster.md). On the new VKS infrastructure in the HCM region, every new cluster is Multi-AZ.
* At least 1 **SSH key** in **ACTIVE** state. If you do not have an SSH key, please create one following the guide [here.](../../vserver/compute/security/ssh-key-key-pairs.md)
* **kubectl** installed and configured on your device. Please refer [here](https://kubernetes.io/docs/tasks/tools/) if you are not sure how to install and use kubectl. In addition, you should not use a kubectl version that is too old. We recommend a kubectl version that is no more than one version different from the cluster version.

***

## Initialize Cluster <a href="#khoitaomotpublicclustervoiprivatenodegroup-khoitaocluster" id="khoitaomotpublicclustervoiprivatenodegroup-khoitaocluster"></a>

**A cluster in Kubernetes** is a collection of one or more virtual machines (VMs) connected together to run containerized applications. Cluster provides a unified environment to deploy, manage, and operate containers at scale.

To initialize a Cluster, follow the steps below:

**Step 1:** Visit [https://vks.console.greennode.ai/overview](https://vks.console.greennode.ai/overview)

**Step 2:** On the **Overview** screen, select **Activate.**

**Step 3:** Wait until we successfully create your VKS account. After activation, select **Create a Cluster**

**Step 4:** On the Cluster initialization screen, configure the information in Cluster Configuration, Default Node Group Configuration, and Plugin. The system has pre-filled the default values. Pay attention to the following options:

* **Access mode:** Select **Private**. The system selects Public by default. You cannot change this mode after the cluster is created.
* **Node Group type:** Select **Private Node Group** or **Public Node Group**, see [Select the Node Group type](#select-the-node-group-type).

You can keep the default values of the remaining parameters or adjust them as needed.

{% hint style="warning" %}
**Note on selecting the VPC and Subnet:** the VPC must have a **Platform Service Subnet** before you can select Subnets for a Private Cluster. If it does not, an error appears under the **Subnet** field. In that case, select **Create one for the VPC** to create a Platform Service Subnet, or choose another VPC.
{% endhint %}

**Step 5:** Select **Create Kubernetes cluster.** Please wait a few minutes for us to initialize your Cluster. The Cluster status at this point is **Creating**.

**Step 6:** When the **Cluster** status is **Active**, you can view Cluster information and Node Group information by selecting the Cluster Name in the **Name** column.

{% hint style="info" %}
**Note:**

* **A Cluster** can have **many Node Groups**, and each Node Group can be Public or Private. Node Groups created together with the cluster must be of the same type; you can add Node Groups of the other type after the cluster is created.
* Because your **Cluster** is initialized in **Private** mode, to access the **kube-api** of the Control Plane you need to be **within the VPC** that you selected for your Cluster.
{% endhint %}

***

## Connect and check the newly created Cluster information <a href="#khoitaomotpublicclustervoiprivatenodegroup-ketnoivakiemtrathongtinclustervuatao" id="khoitaomotpublicclustervoiprivatenodegroup-ketnoivakiemtrathongtinclustervuatao"></a>

After the Cluster is successfully initialized, you can connect and check the newly created Cluster information by following these steps:

**Step 1:** Visit [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)

**Step 2:** The Cluster list is displayed. Select the three-dot icon, then choose **Download config file** to download the kubeconfig file. This file gives full access to your Cluster, so store it securely and do not share it.

**Step 3:** Rename this file to **config** and save it to the **\~/.kube** directory (the full path is **\~/.kube/config**) on the server you use to connect to the cluster

**Step 4:** Because your Cluster is initialized in Private mode, to access the kube-api you need to be within the VPC you selected for your Cluster. For example, when you are not in the VPC and run get nodes, the results will display as follows:

```
kubectl get nodes
E0821 14:27:03.793829   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:05.866230   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:07.922272   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:09.989832   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:12.055864   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
Unable to connect to the server: dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
```

In the example below, I use a server in the same VPC as the Cluster. You can SSH into the server following the guide [here](../../vserver/compute/instance/connect-to-virtual-server/1.-ssh-login-to-server-linux-hcm-03.md). After you SSH into the server, install kubectl following the guide [here](instructions-for-installing-and-configuring-the-kubectl-in-kubenetes.md).

* For example, I am using a Linux server to run get nodes, so I can install kubectl via the command:

```
sudo snap install kubectl --classic
```

* If your server does not have snap, please install it via the command:

```
sudo apt update
sudo apt install snapd
```

* Then, I check kubectl via the command:

```
kubectl version
```

* Create the `.kube` directory via the command:

```
mkdir -p ~/.kube
```

* Then, enter the kubeconfig file via the command:

```
vim ~/.kube/config
```

* Then, enter **:wq** to save the kubeconfig file and exit vim.
* Run the following command to check the **cluster**

```
kubectl get svc
```

* You should see a result similar to the following:

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   10m
```

* Run the following command to check **nodes**

```
kubectl get nodes
```

* If the node is in the **Ready** state as below, your Cluster has been successfully initialized with 1 node.

```
NAME                                    STATUS   ROLES    AGE     VERSION
vks-demo-cluster-nodegroup-demo-7c9aa   Ready    <none>   8m11s   v1.34.13
```

***

## Use Docker to Pull/Push images <a href="#khoitaomotpublicclustervoiprivatenodegroup-deploymotworkload" id="khoitaomotpublicclustervoiprivatenodegroup-deploymotworkload"></a>

In a Private Cluster, nodes pull images from vContainer Registry (vCR) over the private network. Nodes in a **Private Node Group** without a NAT Gateway cannot pull images from other Container Registries on the internet, so you need to push the images to vCR following the instructions below. Nodes in a **Public Node Group** or with a NAT Gateway can still pull images from external registries.

Perform the following steps on a machine that has Docker installed, has an internet connection, and can connect to vCR.

#### **Step 1: Install Docker**

* Install Docker following the guide [here](https://docs.docker.com/engine/install/).

#### **Step 2: Initialize Public Repository and Repository User on vContainer Registry Portal:**

* Log in to the vCR portal at the link:
  * For **Region HCM**: [https://vcr.console.greennode.ai/list](https://vcr.console.greennode.ai/list)
  * For **Region HAN**: [https://han-1.console.greennode.ai/vcr/repository/list](https://han-1.console.greennode.ai/vcr/repository/list)
* Create a Repository and Repository User following the guide [here](../../vcontainer-registry/repository/README.md). For example, I have created demo\_repo with demo\_user, who can pull/push images.

{% hint style="info" %}
**Note:**

* If you want to create a Private Repository, to pull images from the Private Repository, you need to create a secret key following the guide [here](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/).
{% endhint %}

**Step 3:** Pull the nginx image via the command:

```
docker pull nginx:latest
```

**Step 4:** Log in to vCR via the command:

* For **Region HCM**:

```
docker login vcr.vngcloud.vn -u <repository_user>
```

* For **Region HAN**:

```
docker login vcr-han.vngcloud.vn -u <repository_user>
```

* For example, I use the command below to log in to the demo repo:

```
docker login vcr-han.vngcloud.vn -u 53461-user_demo
```

**Step 5:** Tag the nginx image

* For **Region HCM:**

```
docker tag SOURCE_IMAGE[:TAG] vcr.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* For **Region HAN:**

```
docker tag SOURCE_IMAGE[:TAG] vcr-han.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* For example, I use the command below to tag the nginx image:

```
docker tag nginx:latest vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest
```

**Step 6:** Push the image to the repo via the command:

* For **Region HCM:**

```
docker push vcr.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* For **Region HAN:**

```
docker push vcr-han.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* For example, I use the command below to push the image to demo\_repo:

```
docker push vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest
```

***

## Deploy a Workload <a href="#khoitaomotpublicclustervoiprivatenodegroup-deploymotworkload-1" id="khoitaomotpublicclustervoiprivatenodegroup-deploymotworkload-1"></a>

### Deploy a Workload and expose the service via vLB Layer 4

The following instructions help you deploy the nginx service and expose it via vLB Layer 4 (Network Load Balancer)

#### **Step 1: Create the nginx-service-lb4.yaml file via the command:**

```
vi nginx-service-lb4.yaml
```

Then, enter the content for this file as follows. You need to replace the image with the path of the image on vCR that you pushed in the step above:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 1
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest  
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  type: LoadBalancer 
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

* Enter **:wq** to save this file.
* Deploy this Deployment via the command:

```
kubectl apply -f nginx-service-lb4.yaml
```

***

**Step 2: Check Deployment and Service information before exposing it to the Internet.**

* Run the following command to check the **Deployment**

```
kubectl get svc,deploy,pod -owide
```

* If the results are returned as below, you have successfully deployed the nginx service.

```
NAME                    TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)        AGE     SELECTOR
service/kubernetes      ClusterIP      10.96.0.1      <none>           443/TCP        91m     <none>
service/nginx-service   LoadBalancer   10.96.81.236   116.118.88.236   80:32333/TCP   3m32s   app=nginx

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES                                              SELECTOR
deployment.apps/nginx-app   1/1     1            1           3m32s   nginx        vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest   app=nginx

NAME                             READY   STATUS    RESTARTS   AGE     IP             NODE                                    NOMINATED NODE   READINESS GATES
pod/nginx-app-56bbc8fdd8-4pz68   1/1     Running   0          3m32s   172.16.4.207   vks-demo-cluster-nodegroup-demo-7c9aa   <none>           <none>
```

***

At this time, the vLB system will initialize a Network Load Balancer. You can view this LB information through the vLB portal [here](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb).

**Step 3: To access the nginx app you just exposed, you can use the Endpoint of the Load Balancer with the URL format:**

```
http://Endpoint/
```

You can get the Public Endpoint of the Load Balancer in the vLB interface. Specifically, access [https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/detail/lb-927c0b5f-5bcf-4ee1-b645-41d6a0caeecb) or [https://han-1.console.greennode.ai/vserver/load-balancer/vlb](https://han-1.console.greennode.ai/vserver/load-balancer/vlb) depending on the Region where you created the Cluster.

For example, below I have successfully accessed the nginx app with the address: [http://116.118.88.236/](http://116.118.88.236/)

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F8W2DNtIT9yNuMusAMIjC%2Fimage.png?alt=media" alt=""><figcaption></figcaption></figure>

### Deploy a Workload and expose the service via vLB Layer 7

The following instructions help you deploy the nginx service and expose it via vLB Layer 7 (Application Load Balancer)

#### **Step 1: Create the nginx-service-lb7.yaml file via the command:**

```
vi nginx-service-lb7.yaml
```

Then, enter the content for this file as follows. You need to replace the image with the path of the image on vCR that you pushed in the step above:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 1
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest  
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx 
  type: NodePort 
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

* Enter **:wq** to save this file.
* Deploy this Deployment via the command:

```
kubectl apply -f nginx-service-lb7.yaml
```

***

**Step 2: Check Deployment and Service information before exposing it to the Internet.**

* Run the following command to check the **Deployment**

```
kubectl get svc,deploy,pod -owide
```

* If the results are returned as below, you have successfully deployed the nginx service.

```
NAME                    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE     SELECTOR
service/kubernetes      ClusterIP   10.96.0.1      <none>        443/TCP        5h4m    <none>
service/nginx-service   NodePort    10.96.25.133   <none>        80:32572/TCP   2m50s   app=nginx

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES         SELECTOR
deployment.apps/nginx-app   1/1     1            1           2m50s   nginx        vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest   app=nginx

NAME                             READY   STATUS    RESTARTS   AGE     IP            NODE                                            NOMINATED NODE   READINESS GATES
pod/nginx-app-7f45b65946-6wlgw   1/1     Running   0          2m49s   172.16.54.3   ng-e0fc7245-0c6e-4336-abcc-31a70eeed71d-972a9   <none>           <none>
```

***

**Step 3: Create the nginx-ingress.yaml file via the command:**

```
vi nginx-ingress.yaml
```

Then, enter the content for this file as follows:

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  ingressClassName: "vngcloud"
  defaultBackend:
    service:
      name: nginx-service
      port:
        number: 80
  rules:
    - http:
        paths:
          - path: /path1
            pathType: Exact
            backend:
              service:
                name: nginx-service
                port:
                  number: 80             
```

* Enter **:wq** to save this file.
* Deploy this Ingress via the command:

```
kubectl apply -f nginx-ingress.yaml
```

At this time, the vLB system will initialize an Application Load Balancer. You can view this LB information through the vLB portal [here](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb).

**Step 4: To access the nginx app you just exposed, you can use the Endpoint of the Load Balancer with the format:**

```
http://Endpoint/
```

You can get the Public Endpoint of the Load Balancer in the vLB interface. Specifically, access [https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/detail/lb-927c0b5f-5bcf-4ee1-b645-41d6a0caeecb) or [https://han-1.console.greennode.ai/vserver/load-balancer/vlb](https://han-1.console.greennode.ai/vserver/load-balancer/vlb) depending on the Region where you created the Cluster.

For example, below I have successfully accessed the nginx app with the address: [http://180.93.181.129/](http://180.93.181.129/)

<figure><img src="../../.gitbook/assets/image (1084).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**A few other notes:**

* To ensure the private cluster works effectively, we have automatically added the Subnet(s) you selected for the Cluster to the cluster's Whitelist. You can use the Whitelist feature to limit the Subnets in the VPC that have access to the kube-api. For details on how to use the Whitelist feature, please refer [here](../clusters/whitelist.md).
{% endhint %}
