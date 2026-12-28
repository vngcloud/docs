# Virtual Private Cloud (VPC)

Sự phát triển của công nghệ điện toán đám mây dẫn đến những tiêu chuẩn ngày càng cao hơn cho việc ảo hóa hạ tầng mạng, chẳng hạn như các đặc tính mở rộng, bảo mật, độ tin cậy cũng như quyền riêng tư. Nhiều công nghệ đã được sử dụng để tạo ra những môi trường mạng ảo tách biệt.

VPC là một môi trường mạng riêng ảo trên hạ tầng GreenNode, hoạt động độc lập với các mạng riêng ảo khác. Một VPC cung cấp cho người dùng đa dạng các dịch vụ mạng như DHCP, Route Table, Internet Gateway, Floating IP, External Interface, Load Balancing, VPN Gateway… Bạn có toàn quyền quản lý VPC, ví dụ bạn có thể định nghĩa ác subnet khác nhau và cấu hình route table cũng như các gateway.

Hơn thế, bạn có thể kết nối nhiều VPC hoặc giữa VPC và hạ tầng on-premise thông qua chứ năng VPC Peering và InterConnect để tạo ra môi trường mạng thông suốt giữa các hạ tầng. Bằng cách này bạn có thể di chuyển dễ dàng ứng dụng trên cloud hoặc ở các site khác nhau.

### **Kiến trúc VPC** <a href="#virtualprivatecloud-vpc-kientrucvpc" id="virtualprivatecloud-vpc-kientrucvpc"></a>

<figure><img src="../../../../.gitbook/assets/image2023-9-7_11-1-37.png" alt=""><figcaption></figcaption></figure>

VPC là tập hợp nhiều subnet có cùng không gian routing, mỗi VPC được định nghĩa bằng 1 không gian routing riêng biệt. Các Subnets được tách biệt với nhau bằng kỹ thuật tunneling.

* Gói tin truyền giữa các máy chủ ảo được đóng gói và truyền tải xuyên qua mạng vậy lý
* Gói tin giữa các máy chủ ảo thuộc các VPC khác nhau sẽ không thể giao tiếp với nhau do khác nhau về routing space.

GreenNode phát triển tính năng VPC dựa trên các công nghệ như tunneling và Software Defined Network (SDN)

### **VPC và Subnet CIDR blocks** <a href="#virtualprivatecloud-vpc-vpcvasubnetcidrblocks" id="virtualprivatecloud-vpc-vpcvasubnetcidrblocks"></a>

Trong môi trường này, cần ít nhất 1 VPC và 1 subnet trong VCP để bắt đầu việc cấp phát các tài nguyên máy chủ ảo khác.

Mỗi VPC được định nghĩa bằng 1 dãy CIDR có subnet mask /16, trong đó chứa các subnet là các dãy CIDR/24 con của CIDR/16 của VPC. Bạn cần chọn các dãy CIDR thuộc các dãy sau đây để định nghĩa VPC cũng như Subnet.

| CIDR blocks                   | Mô tả                                                                                           |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| 192.168.0.0/16                | Số lượng địa chỉ IP private sẵn sàng (trừ các IP dành riêng sẵn cho hệ thống): hơn 65K địa chỉ  |
| 172.16.0.0/16 - 172.24.0.0/16 | Số lượng địa chỉ IP private sẵn sàng (trừ các IP dành riêng sẵn cho hệ thống): hơn 500K địa chỉ |
| 10.0.0.0/16 - 10.255.0.0/16   | Số lượng địa chỉ IP private sẵn sàng (trừ các IP dành riêng sẵn cho hệ thống): hơn 16M địa chỉ  |

#### **CIDR sử dụng cho dịch vụ**

Hệ thống sử dụng các CIDR sau khi bạn kích hoạt từng dịch vụ:

| Dịch vụ     | Khu vực | CIDR và giới hạn                                                  |
| ----------- | ------- | ----------------------------------------------------------------- |
| vDNS        | HCM     | Tối đa 3 subnet `/28`, trên 3 zone.                               |
| vDNS        | HAN     | Tối đa 2 subnet `/28`, trên 2 zone.                               |
| VPC Peering | —       | Mỗi kết nối Peering sử dụng 2 subnet `/24` từ 2 VPC được kết nối. |
| NAT         | HCM     | Tối đa 3 subnet `/24`, trên 3 zone.                               |
| NAT         | HAN     | Tối đa 2 subnet `/24`, trên 2 zone.                               |

#### **Platform Service Subnet** <a href="#platform-service-subnet" id="platform-service-subnet"></a>

Kể từ ngày **15/12/2026**, khi bạn tạo VPC mới, GreenNode sẽ tự động tạo thêm một subnet **Platform Service Subnet** nằm ở cuối dãy CIDR của VPC. Subnet này dùng cho các tài nguyên dịch vụ mạng do GreenNode quản lý, hiện gồm **VIP** và **Private Endpoint**. Sắp tới, subnet này sẽ được dùng thêm cho các dịch vụ mạng khác như NAT, VPN.

| Thông tin                              | Giá trị                                                    |
| -------------------------------------- | ---------------------------------------------------------- |
| Áp dụng cho                            | VPC có CIDR `/16`: tự động với VPC tạo mới từ ngày 15/12/2026; VPC tạo trước đó có thể tự kích hoạt |
| Platform Service Subnet                | `x.y.248.0/23`, ví dụ `10.1.248.0/23` trong VPC `10.1.0.0/16` |
| Dãy địa chỉ dành riêng cho nền tảng    | `x.y.240.0` – `x.y.249.255`, ví dụ `10.1.240.0` – `10.1.249.255` |
| Quota subnet                           | Platform Service Subnet được tính là 1 subnet trong quota   |

{% hint style="info" %}
Hiện tại, tính năng này chỉ áp dụng cho VPC có CIDR `/16`. Các VPC đã tạo trước ngày 15/12/2026 không được tự động thêm Platform Service Subnet. Bạn có thể tự kích hoạt theo hướng dẫn tại [Kích hoạt Platform Service Subnet cho VPC đã có](#kich-hoat-platform-service-subnet).
{% endhint %}

{% hint style="warning" %}
Khi tạo subnet trong VPC, bạn không thể sử dụng dãy địa chỉ dành riêng cho nền tảng (`x.y.240.0` – `x.y.249.255`). Hãy chọn CIDR cho subnet của bạn nằm ngoài dãy này.
{% endhint %}

Một VPC chỉ nằm ở một Availability Zone trong Region. Để mở rộng môi trường mạng của bạn đến các AZ khác, bạn cần sử dụng tính năng VPC Peering. Xem thêm tại {Trang VPC Peering}

### **Bảng route** <a href="#virtualprivatecloud-vpc-bangroute" id="virtualprivatecloud-vpc-bangroute"></a>

VPC của bạn ngầm định có sẵn một router với một bảng route chính. Tất cả subnet trong cùng VPC được tự động route đến lẫn nhau. Bạn chỉ sử dụng chức năng Route Table để điều khiển các **route tĩnh** nhằm thực hiện điều hướng đường đi trong mạng theo nhu cầu của bạn.

Khi bạn tạo một VPC, nó sẽ được gắn sẵn 1 bảng route chính. Mặc định bảng route này chứa nội dung rỗng và bạn được phép tùy chỉnh thêm các route tĩnh như mong muốn. Route tĩnh sẽ đc ưu tiên ghi đè lên các route học tự động trong trường hợp có sự trùng lắp về route. Xem thêm tại {Trang Route Table}

***

### **Làm việc với VPC** <a href="#virtualprivatecloud-vpc-lamviecvoivpc" id="virtualprivatecloud-vpc-lamviecvoivpc"></a>

#### **Tạo VPC** <a href="#virtualprivatecloud-vpc-taovpc" id="virtualprivatecloud-vpc-taovpc"></a>

Để tạo VPC, bạn cần thực hiện các bước sau:

1. Đi đến trang GreenNode console và trang quản lý VPC
2. Tạo VPC và định nghĩa dãy CIDR/16 mong muốn

VPC tạo mới sẽ tự động có thêm Platform Service Subnet. Ví dụ, với VPC `10.0.0.0/16`, hệ thống tạo subnet `10.0.248.0/23` và dành riêng dãy `10.0.240.0` – `10.0.249.255` cho nền tảng. Xem thêm tại [Platform Service Subnet](#platform-service-subnet).

#### **Kích hoạt Platform Service Subnet cho VPC đã có** <a href="#kich-hoat-platform-service-subnet" id="kich-hoat-platform-service-subnet"></a>

Với VPC có CIDR `/16` được tạo trước ngày 15/12/2026, bạn có thể tự kích hoạt Platform Service Subnet:

1. Đi đến trang GreenNode console và trang quản lý VPC
2. Tại VPC cần kích hoạt, chọn mục **Action**
3. Chọn **Create Platform Service Subnet** và xác nhận

Sau khi kích hoạt, VPC sẽ có thêm Platform Service Subnet `x.y.248.0/23` và dãy `x.y.240.0` – `x.y.249.255` được dành riêng cho nền tảng. Xem thêm tại [Platform Service Subnet](#platform-service-subnet).

#### **Xem chi tiết VPC và thực hiện tạo/xóa subnet thuộc VPC** <a href="#virtualprivatecloud-vpc-xemchitietvpcvathuchientao-xoasubnetthuocvpc" id="virtualprivatecloud-vpc-xemchitietvpcvathuchientao-xoasubnetthuocvpc"></a>

Để làm việc với subnet thuộc VPC, bạn cần thực hiện các bước:

1. Đi đến trang GreenNode console và trang quản lý VPC
2. Chọn VPC cần thao tác, nhấn View Detail để mở rộng bảng điều khiển ở phía dưới, trong đó có mục quản lý Subnet
3. Chuyển sang mục Subnet để thao tác với Subnet
4. Bạn có thể tạo subnet với dãy CIDR/24 block thuộc dãy CIDR/16 VPC hoặc xóa subnet có sẵn (với điều kiện các tài nguyên sử dụng network liên quan đến subnet này đã được xóa hết)

#### **Xóa VPC** <a href="#virtualprivatecloud-vpc-xoavpc" id="virtualprivatecloud-vpc-xoavpc"></a>

Trước khi thực hiện xóa VPC, bạn phải đảm bảo xóa tất cả tài nguyên được tạo liên quan đến VPC này ví dụng như máy chủ ảo, vLB, Internet Gateway…

Bên cạnh đó, hệ thống sẽ tự động thực hiện xóa các thành phần khác của VPC như:

* Network ACLs
* Route tables
* Subnets

Các bước thực hiện:

1. Đi đến trang GreenNode console và trang quản lý VPC
2. Xác định VPC cần xóa, nhấn nút Delete bên phải và xác nhận.
