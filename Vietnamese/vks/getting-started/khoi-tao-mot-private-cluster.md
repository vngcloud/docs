# Khởi tạo một Private Cluster

Với **Private Cluster**, kube-api chỉ truy cập được từ trong VPC của bạn, không expose ra internet. Các kết nối giữa node và control plane, giữa client và control plane, giữa node và các dịch vụ GreenNode (IAM, vCR, vServer, vStorage) đều đi qua mạng private. Private Cluster phù hợp cho **các dịch vụ yêu cầu kiểm soát truy cập chặt chẽ, đảm bảo tuân thủ các quy định về bảo mật và quyền riêng tư dữ liệu**.

Chế độ Private áp dụng cho control plane của cluster. Việc node có truy cập được internet hay không phụ thuộc vào **loại Node Group** bạn chọn, xem [Lựa chọn loại Node Group](#lua-chon-loai-node-group).

### Model

**Thành phần**

* **Control plane**: Được quản lý bởi GreenNode, chịu trách nhiệm điều phối và quản lý toàn bộ cluster.
* **Nodes**: Các Worker node chạy trong VPC của bạn, thuộc Public Node Group hoặc Private Node Group. Node luôn kết nối tới control plane qua địa chỉ private.
* **Private Load Balancer**: Được quản lý bởi GreenNode, chịu trách nhiệm giúp các node giao tiếp với Control Plane qua mạng private.
* **Private Service Endpoint**: Khi bạn tạo một private cluster, hệ thống tự động tạo 4 endpoints giúp kết nối với các dịch vụ khác trên GreenNode bao gồm:
  * **Endpoint** để kết nối tới dịch vụ **IAM** (Endpoint Name: vks-iam-endpoint-...)
  * **Endpoint** để kết nối tới dịch vụ **vCR** (Endpoint Name: vks-vcr-endpoint-...)
  * **Endpoint** để kết nối tới dịch vụ **vServer** (Endpoint Name: vks-vserver-endpoint-...)
  * **Endpoint** để kết nối tới dịch vụ **vStorage** (Endpoint Name: vks-vstorage-endpoint-...)

Bạn có thể xem thông tin 4 private service endpoint thông qua portal vServer theo đường dẫn tại [đây](https://hcm-3.console.greennode.ai/vserver/vnetwork/endpoint/list).

{% hint style="info" %}
**Lưu ý:**

* **Không xóa hoặc chỉnh sửa Private Service Endpoint**: Cluster cần 4 service endpoint này để hoạt động. Hệ thống không tự động tạo lại endpoint đã bị xóa. Nếu bạn lỡ xóa hoặc chỉnh sửa, vui lòng liên hệ [đội ngũ hỗ trợ GreenNode](https://helpdesk.greennode.ai/portal/en/home).
* **Tái sử dụng Private Service Endpoint:** Các service endpoint có thể được nhiều private cluster cùng sử dụng. Khi các private cluster chung VPC thì chúng tôi sẽ tái sử dụng chúng cho các cluster này.
* **Xóa Private Service Endpoint tự động:** Khi bạn xóa cluster, nếu không còn cluster nào tái sử dụng các service endpoint này, hệ thống sẽ tự động xóa chúng.
* **Chi phí sử dụng Private Service Endpoint:** Việc sử dụng private cluster sẽ phát sinh thêm chi phí cho 4 private service endpoint, nhưng nó mang lại nhiều lợi ích về bảo mật cho dự án của bạn. Bạn hãy cân nhắc kỹ lưỡng các yếu tố để đưa ra quyết định sử dụng public hay private cho cluster của mình.
* **Trên VKS, tại mỗi Region HCM hay HAN, domain của vCR để pull/ push image khác nhau**. Hãy chú ý khi sử dụng để tránh nhầm lẫn. Cụ thể:
  * **Với Region HCM**: dùng domain `vcr.vngcloud.vn`
  * **Với Region HAN**: dùng domain `vcr-han.vngcloud.vn`
{% endhint %}

### Lựa chọn loại Node Group

Private Cluster dùng được với cả hai loại Node Group:

| | Private Node Group | Public Node Group |
| --- | --- | --- |
| **Địa chỉ IP của node** | Chỉ có IP private | Có IP private và Floating IP (Public IP) |
| **Node truy cập internet** | Không, trừ khi bạn cấu hình [NAT Gateway](create-a-public-cluster/create-a-public-cluster-with-private-node-group/pfsense-as-a-nat-gateway.md) | Truy cập trực tiếp |
| **Pull image từ registry bên ngoài** (Docker Hub, ghcr.io, quay.io...) | Cần NAT Gateway | Được |
| **Pull image từ vCR** | Qua Private Service Endpoint | Qua Private Service Endpoint |
| **Kết nối tới kube-api** | Qua mạng private | Qua mạng private |

{% hint style="warning" %}
Nếu bạn cần cô lập node khỏi internet, hãy chọn **Private Node Group**. Node thuộc Public Node Group có Public IP, vì vậy bạn cần cấu hình **Security Group** để kiểm soát các kết nối tới node.
{% endhint %}

***

### Điều kiện cần

Để có thể khởi tạo một **Cluster** và **Deploy** một **Workload**, bạn cần:

* Có ít nhất 1 **VPC** và 1 **Subnet** đang ở trạng thái **ACTIVE**. Nếu bạn chưa có VPC, Subnet nào, vui lòng khởi tạo VPC, Subnet theo hướng dẫn tại [đây.](../../vserver/compute/network/virtual-private-cloud-vpc/README.md)
* VPC đã có **Platform Service Subnet** (subnet mặc định, là tính năng phía VPC). Private Cluster, cả Single-AZ và Multi-AZ, bắt buộc phải có subnet này. Nếu VPC của bạn chưa có, xem [cách kích hoạt Platform Service Subnet](../../vserver/compute/network/virtual-private-cloud-vpc/README.md#kich-hoat-platform-service-subnet).
* Nếu dùng **Private Node Group**, subnet của Node Group phải có kích thước từ `/27` trở lên (ví dụ `/24`, `/26`, `/27`).
* Nếu tạo Private Cluster **Multi-AZ**, bạn cần bật DNS cho VPC và chuẩn bị tối thiểu 2 subnets từ 2 AZ khác nhau. Xem [Khởi tạo một Multi-AZ Cluster](khoi-tao-mot-multi-az-cluster.md). Trên hạ tầng VKS mới tại region HCM, mọi cluster tạo mới đều là Multi-AZ.
* Có ít nhất 1 **SSH** key đang ở trạng thái **ACTIVE**. Nếu bạn chưa có SSH key nào, vui lòng khởi tạo SSH key theo hướng dẫn tại [đây.](../../vserver/compute/security/ssh-key-bo-khoa.md)
* Đã cài đặt và cấu hình **kubectl** trên thiết bị của bạn. Vui lòng tham khảo tại [đây](https://kubernetes.io/vi/docs/tasks/tools/install-kubectl/) nếu bạn chưa rõ cách cài đặt và sử dụng kubectl. Ngoài ra, bạn không nên sử dụng phiên bản kubectl quá cũ, chúng tôi khuyến cáo bạn nên sử dụng phiên bản kubectl sai lệch không quá một phiên bản với version của cluster.

***

### Khởi tạo Cluster

**Cluster trong Kubernetes** là một tập hợp gồm một hoặc nhiều máy ảo (VM) được kết nối lại với nhau để chạy các ứng dụng được đóng gói dạng container. Cluster cung cấp một môi trường thống nhất để triển khai, quản lý và vận hành các container trên quy mô lớn.

Để khởi tạo một Cluster, hãy làm theo các bước bên dưới:

**Bước 1:** Truy cập vào [https://vks.console.greennode.ai/overview](https://vks.console.greennode.ai/overview)

**Bước 2:** Tại màn hình **Overview**, chọn **Activate.**

**Bước 3:** Chờ đợi tới khi chúng tôi khởi tạo thành công tài khoản VKS của bạn. Sau khi Activate thành công, bạn hãy chọn **Create a Cluster**

**Bước 4:** Tại màn hình khởi tạo Cluster, cấu hình thông tin tại Cluster Configuration, Default Node Group Configuration, Plugin. Hệ thống đã điền sẵn các giá trị mặc định, bạn cần chú ý các lựa chọn sau:

* **Chế độ truy cập:** Chọn **Private**. Mặc định hệ thống chọn Public. Bạn không thể đổi chế độ này sau khi tạo cluster.
* **Loại Node Group:** Chọn **Private Node Group** hoặc **Public Node Group**, xem [Lựa chọn loại Node Group](#lua-chon-loai-node-group).

Các thông số còn lại bạn có thể giữ mặc định hoặc điều chỉnh theo nhu cầu.

{% hint style="warning" %}
**Lưu ý khi chọn VPC và Subnet:** VPC phải có **Platform Service Subnet** thì bạn mới chọn được Subnet cho Private Cluster. Nếu VPC chưa có, hệ thống báo lỗi ngay dưới trường **Subnet**. Khi đó, chọn **Create one for the VPC** để tạo Platform Service Subnet cho VPC, hoặc chọn một VPC khác.
{% endhint %}

**Bước 5:** Chọn **Create Kubernetes cluster.** Hãy chờ vài phút để chúng tôi khởi tạo Cluster của bạn, trạng thái của Cluster lúc này là **Creating**.

**Bước 6:** Khi trạng thái **Cluster** là **Active**, bạn có thể xem thông tin Cluster, thông tin Node Group bằng cách chọn vào Cluster Name tại cột **Name**.

{% hint style="info" %}
**Lưu ý:**

* **Một Cluster** có thể có **nhiều Node Group**, mỗi Node Group có thể là Public hoặc Private. Các Node Group tạo cùng lúc với cluster phải cùng một loại; bạn có thể thêm Node Group loại khác sau khi cluster được tạo.
* Do **Cluster** của bạn được khởi tạo ở chế độ **Private**, để có thể truy cập vào **kube-api** của Control Plane thì bạn cần **đứng trong VPC** mà bạn chọn sử dụng cho Cluster của bạn.
{% endhint %}

***

### Kết nối và kiểm tra thông tin Cluster vừa tạo

Sau khi Cluster được khởi tạo thành công, bạn có thể thực hiện kết nối và kiểm tra thông tin Cluster vừa tạo theo các bước:

**Bước 1:** Truy cập vào [https://vks.console.greennode.ai/k8s-cluster](https://vks.console.greennode.ai/k8s-cluster)

**Bước 2:** Danh sách Cluster được hiển thị, chọn biểu tượng 3 chấm, sau đó chọn **Download config file** để tải file kubeconfig. File này có toàn quyền truy cập vào Cluster, bạn cần bảo quản cẩn thận và không chia sẻ.

**Bước 3**: Đổi tên file này thành **config** và lưu vào thư mục **\~/.kube** (đường dẫn đầy đủ là **\~/.kube/config**) trên server bạn dùng để kết nối tới cluster

**Bước 4:** Do Cluster của bạn được khởi tạo ở chế độ Private, để có thể truy cập vào kube-api, bạn cần đứng trong VPC mà bạn đã chọn sử dụng cho Cluster của bạn. Ví dụ, khi bạn không đứng ở VPC và thực hiện get nodes, kết quả sẽ hiển thị như sau:

```
kubectl get nodes
E0821 14:27:03.793829   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:05.866230   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:07.922272   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:09.989832   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
E0821 14:27:12.055864   23348 memcache.go:265] couldn't get current server API group list: Get "https://10.7.8.9:6443/api?timeout=32s": dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
Unable to connect to the server: dial tcp 10.7.8.9:6443: connectex: No connection could be made because the target machine actively refused it.
```

Trong ví dụ bên dưới tôi sẽ đứng tại một server có VPC cùng với VPC được sử dụng cho Cluster. Bạn có thể thực hiện SSH vào server theo hướng dẫn tại [đây](../../vserver/compute/server/ket-noi-vao-may-chu-ao/ket-noi-vao-may-chu-linux-bang-cong-cu-ssh-client.md). Sau khi SSH vào server, hãy cài đặt kubectl theo hướng dẫn tại [đây](huong-dan-cai-dat-va-cau-hinh-cong-cu-kubectl-trong-kubernetes.md).

* Ví dụ, tôi đang sử dụng một server linux để thực hiện get nodes, tôi có thể cài đặt kubectl qua lệnh:

```
sudo snap install kubectl --classic
```

* Nếu trên server của bạn chưa có snap, vui lòng thực hiện cài đặt qua lệnh:

```
sudo apt update
sudo apt install snapd
```

* Sau đó, tôi kiểm tra kubectl qua lệnh:

```
kubectl version
```

* Tạo thư mục `.kube` qua lệnh:

```
mkdir -p ~/.kube
```

* Sau đó, bạn hãy nhập file kubeconfig qua lệnh:

```
vim ~/.kube/config
```

* Sau đó, bạn nhập **:wq** để lưu file kubeconfig và thoát vim.
* Chạy câu lệnh sau đây để kiểm tra **cluster**

```
kubectl get svc
```

* Bạn sẽ thấy kết quả trả về tương tự sau:

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   10m
```

* Chạy câu lệnh sau đây để kiểm tra **node**

```
kubectl get nodes
```

* Nếu node ở trạng thái **Ready** như bên dưới, Cluster của bạn đã được khởi tạo thành công với 1 node.

```
NAME                                    STATUS   ROLES    AGE     VERSION
vks-demo-cluster-nodegroup-demo-7c9aa   Ready    <none>   8m11s   v1.34.13
```

***

### Sử dụng Docker để Pull/Push image

Trong Private Cluster, các node pull image từ vContainer Registry (vCR) qua mạng private. Node thuộc **Private Node Group** không có NAT Gateway sẽ không pull được image từ các Container Registry khác ngoài internet, nên bạn cần push image lên vCR để sử dụng theo hướng dẫn bên dưới. Node thuộc **Public Node Group** hoặc có NAT Gateway vẫn pull được image từ registry bên ngoài.

Bạn thực hiện các bước sau trên một máy có cài Docker, có kết nối internet và kết nối được tới vCR.

#### **Bước 1: Cài đặt Docker**

* Thực hiện cài đặt docker theo hướng dẫn tại [đây](https://docs.docker.com/engine/install/).

#### **Bước 2: Khởi tạo Public Repository và Repository User trên vContainer Registry Portal:**

* Đăng nhập portal vCR tại đường dẫn:
  * Với **Region HCM**: [https://vcr.console.greennode.ai/list](https://vcr.console.greennode.ai/list)
  * Với **Region HAN**: [https://han-1.console.greennode.ai/vcr/repository/list](https://han-1.console.greennode.ai/vcr/repository/list)
* Thực hiện khởi tạo Repository và Repository User theo hướng dẫn tại [đây](../../vcontainer-registry/repository/README.md). Ví dụ, tôi đã khởi tạo demo\_repo với demo\_user có thể pull/ push image.

{% hint style="info" %}
**Lưu ý:**

* Nếu bạn mong muốn khởi tạo Private Repository, để pull image từ Private Repository, bạn cần tạo secret key theo hướng dẫn tại [đây](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/).
{% endhint %}

**Bước 3:** Thực hiện pull image nginx về theo lệnh:

```
docker pull nginx:latest
```

**Bước 4:** Thực hiện login vào vCR qua lệnh:

* Với **Region HCM**:

```
docker login vcr.vngcloud.vn -u <repository_user>
```

* Với **Region HAN**:

```
docker login vcr-han.vngcloud.vn -u <repository_user>
```

* Ví dụ, câu lệnh dưới tôi sử dụng để login vào repo demo:

```
docker login vcr-han.vngcloud.vn -u 53461-user_demo
```

**Bước 5:** Gán tag cho image nginx

* Với **Region HCM:**

```
docker tag SOURCE_IMAGE[:TAG] vcr.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* Với **Region HAN:**

```
docker tag SOURCE_IMAGE[:TAG] vcr-han.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* Ví dụ, câu lệnh dưới tôi sử dụng để gán tag cho image nginx:

```
docker tag nginx:latest vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest
```

**Bước 6:** Thực hiện push image lên repo qua lệnh:

* Với **Region HCM:**

```
docker push vcr.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* Với **Region HAN:**

```
docker push vcr-han.vngcloud.vn/REPO_NAME/IMAGE[:TAG]
```

* Ví dụ, câu lệnh dưới tôi sử dụng để push image lên demo\_repo:

```
docker push vcr-han.vngcloud.vn/53461-repo_demo/nginx-demo:latest
```

***

### Deploy một Workload

#### Deploy một Workload và expose service qua vLB Layer 4

Sau đây là hướng dẫn để bạn deploy service nginx và expose service này qua vLB Layer 4 (Network Load Balancer)

#### **Bước 1: Thực hiện tạo file nginx-service-lb4.yaml qua lệnh:**

```
vi nginx-service-lb4.yaml
```

Sau đó, bạn hãy nhập nội dung cho file này như sau: bạn cần thay image bằng đường dẫn image lưu trên vCR mà bạn đã push ở bước bên trên:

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

* Nhập **:wq** để lưu tệp tin này.
* Deploy Deployment này bằng lệnh:

```
kubectl apply -f nginx-service-lb4.yaml
```

***

**Bước 2: Kiểm tra thông tin Deployment, Service trước khi expose ra Internet.**

* Chạy câu lệnh sau đây để kiểm tra **Deployment**

```
kubectl get svc,deploy,pod -owide
```

* Nếu kết quả trả về như bên dưới tức là bạn đã deploy service nginx thành công.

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

Lúc này, hệ thống vLB sẽ khởi tạo một Network Load Balancer, bạn có thể xem thông tin LB này thông qua portal vLB tại [đây](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb).

**Bước 3: Để truy cập vào app nginx vừa expose, bạn có thể sử dụng Endpoint của Load Balancer URL với định dạng:**

```
http://Endpoint/
```

Bạn có thể lấy thông tin Public Endpoint của Load Balancer tại giao diện vLB. Cụ thể truy cập tại [https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/detail/lb-927c0b5f-5bcf-4ee1-b645-41d6a0caeecb) hoặc [https://han-1.console.greennode.ai/vserver/load-balancer/vlb](https://han-1.console.greennode.ai/vserver/load-balancer/vlb) tùy theo Region mà bạn khởi tạo Cluster.

Ví dụ, bên dưới tôi đã truy cập thành công vào app nginx với địa chỉ : [http://116.118.88.236/](http://116.118.88.236/)

<figure><img src="../../.gitbook/assets/image (700).png" alt=""><figcaption></figcaption></figure>

#### Deploy một Workload và expose service qua vLB Layer 7

Sau đây là hướng dẫn để bạn deploy service nginx và expose service này qua vLB Layer 7 (Application Load Balancer)

#### **Bước 1: Thực hiện tạo file nginx-service-lb7.yaml qua lệnh:**

```
vi nginx-service-lb7.yaml
```

Sau đó, bạn hãy nhập nội dung cho file này như sau: bạn cần thay image bằng đường dẫn image lưu trên vCR mà bạn đã push ở bước bên trên:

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

* Nhập **:wq** để lưu tệp tin này.
* Deploy Deployment này bằng lệnh:

```
kubectl apply -f nginx-service-lb7.yaml
```

***

**Bước 2: Kiểm tra thông tin Deployment, Service trước khi expose ra Internet.**

* Chạy câu lệnh sau đây để kiểm tra **Deployment**

```
kubectl get svc,deploy,pod -owide
```

* Nếu kết quả trả về như bên dưới tức là bạn đã deploy service nginx thành công.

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

**Bước 3: Thực hiện tạo file nginx-ingress.yaml qua lệnh:**

```
vi nginx-ingress.yaml
```

Sau đó, bạn hãy nhập nội dung cho file này như sau:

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

* Nhập **:wq** để lưu tệp tin này.
* Deploy Ingress này bằng lệnh:

```
kubectl apply -f nginx-ingress.yaml
```

Lúc này, hệ thống vLB sẽ khởi tạo một Application Load Balancer, bạn có thể xem thông tin LB này thông qua portal vLB tại [đây](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb).

**Bước 4: Để truy cập vào app nginx vừa expose, bạn có thể sử dụng Endpoint của Load Balancer với định dạng:**

```
http://Endpoint/
```

Bạn có thể lấy thông tin Public Endpoint của Load Balancer tại giao diện vLB. Cụ thể truy cập tại [https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/](https://hcm-3.console.greennode.ai/vserver/load-balancer/vlb/detail/lb-927c0b5f-5bcf-4ee1-b645-41d6a0caeecb) hoặc [https://han-1.console.greennode.ai/vserver/load-balancer/vlb](https://han-1.console.greennode.ai/vserver/load-balancer/vlb) tùy theo Region mà bạn khởi tạo Cluster.

Ví dụ, bên dưới tôi đã truy cập thành công vào app nginx với địa chỉ : [http://180.93.181.129/](http://180.93.181.129/)

<figure><img src="../../.gitbook/assets/image (1084).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Một vài chú ý khác:**

* Để đảm bảo private cluster hoạt động hiệu quả, chúng tôi đã tự động thêm (các) Subnet mà bạn chọn sử dụng cho Cluster vào danh sách Whitelist của cụm. Bạn có thể sử dụng tính năng Whitelist để giới hạn các Subnet trong VPC có quyền truy cập vào kube-api. Chi tiết cách sử dụng tính năng Whitelist vui lòng tham khảo tại [đây](../clusters/whitelist.md).
{% endhint %}
