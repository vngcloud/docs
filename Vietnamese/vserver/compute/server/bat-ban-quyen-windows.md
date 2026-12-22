# Bật bản quyền Windows cho máy chủ đã tạo

Nếu khi tạo máy chủ Windows bạn chưa chọn GreenNode Windows License (ví dụ chọn **Bring your own license (BYOL)**), bạn có thể bật bản quyền sau đó ngay trên GreenNode Portal mà không cần tạo lại máy chủ. Sau khi bật, máy chủ được phép kích hoạt Windows qua dịch vụ KMS của GreenNode và bạn kích hoạt Windows bằng vài lệnh PowerShell.

{% hint style="info" %}
Ảnh minh hoạ trong trang này dùng giao diện tiếng Anh của Portal. Tên nút, tên mục bằng tiếng Việt và tiếng Anh được ghi cùng nhau, ví dụ **Bật bản quyền** (**Enable license**).
{% endhint %}

### **Điều kiện**

Chức năng **Bật bản quyền** chỉ hiển thị và chỉ thực hiện được khi máy chủ đáp ứng đủ các điều kiện sau:

| Điều kiện | Chi tiết |
| --- | --- |
| Hệ điều hành | Windows, tạo từ OS Image của GreenNode có hỗ trợ bản quyền và **đang được cung cấp**. Các phiên bản Windows cũ đã ngừng cung cấp (ví dụ Windows Server 2008), máy chủ tạo từ My Image hoặc Marketplace không được hỗ trợ |
| Bản quyền | Máy chủ chưa có bản quyền: dòng **Bản quyền** (**OS Licence**) trên trang chi tiết là **Không** (**No**) |
| Trạng thái | Máy chủ đang **Active** hoặc **Stopped**, không có tác vụ khác đang chạy, không đang di chuyển (migrate) |
| Thời hạn | Máy chủ chưa hết hạn sử dụng |
| Floating IP | Máy chủ đã được gán **floating IP**. Bản quyền được kích hoạt qua floating IP này |

{% hint style="info" %}
Nếu máy chủ chưa có floating IP, hãy gán floating IP trước. Xem [Floating IP](../network/floating-ip/).
{% endhint %}

### **Chi phí**

Cửa sổ **Bật bản quyền Windows** (**Enable Windows license**) hiển thị chi phí ở khung bên phải:

* **Hiện tại** / **Sau khi bật** (**Current** / **After enabling**): trạng thái bản quyền và chi phí bản quyền trước và sau khi bật.
* **Giá gốc** (**Original price**): chi phí bản quyền Windows.
* **Tổng cộng** (**Total**): chi phí hàng tháng của máy chủ sau khi bật bản quyền, bao gồm loại cấu hình, volume, chi phí mã hoá volume (nếu có) và bản quyền.

Nếu bật bản quyền không thành công, khoản thanh toán sẽ được hoàn lại.

### **Bước 1. Bật bản quyền**

1.  Truy cập trang Cloud Server tại [https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server](https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server), bấm vào tên máy chủ Windows.

    <figure><img src="../../../../.gitbook/assets/vserver-license-01-server-list.png" alt=""><figcaption><p>Chọn máy chủ Windows</p></figcaption></figure>
2.  Trong mục **Thông tin tổng quan** (**General information**), kiểm tra dòng **Bản quyền** (**OS Licence**) đang là **Không** (**No**).

    <figure><img src="../../../../.gitbook/assets/vserver-license-02-licence-no.png" alt=""><figcaption><p>Máy chủ chưa có bản quyền</p></figcaption></figure>
3.  Bấm biểu tượng **⋮** ở góc trên bên phải trang và chọn **Bật bản quyền** (**Enable license**).

    <figure><img src="../../../../.gitbook/assets/vserver-license-03-menu.png" alt=""><figcaption><p>Chọn Bật bản quyền</p></figcaption></figure>
4.  Cửa sổ **Bật bản quyền Windows** (**Enable Windows license**) hiện ra. Nếu máy chủ có nhiều floating IP, chọn floating IP dùng để kích hoạt bản quyền. Kiểm tra chi phí ở khung bên phải, sau đó bấm **BẬT BẢN QUYỀN** (**ENABLE LICENSE**) và hoàn tất thanh toán nếu được yêu cầu.

    <figure><img src="../../../../.gitbook/assets/vserver-license-04-popup.png" alt=""><figcaption><p>Kiểm tra chi phí và bấm Bật bản quyền</p></figcaption></figure>
5.  Bản quyền thường được bật xong trong vài giây. Mở lại trang chi tiết máy chủ: dòng **Bản quyền** (**OS Licence**) chuyển thành **Có** (**Yes**), bên cạnh có liên kết **Kiểm tra kích hoạt Windows** (**Check Windows activation**).

    <figure><img src="../../../../.gitbook/assets/vserver-license-05-licence-yes.png" alt=""><figcaption><p>Bản quyền đã được bật</p></figcaption></figure>

{% hint style="warning" %}
Nếu bật bản quyền không thành công, Portal hiển thị thông báo **Bật bản quyền thất bại, đã hoàn tiền**. Máy chủ giữ nguyên trạng thái trước đó và bạn có thể thử lại.
{% endhint %}

### **Bước 2. Kích hoạt Windows**

Bạn có thể mở hướng dẫn kích hoạt bất cứ lúc nào bằng liên kết **Kiểm tra kích hoạt Windows** (**Check Windows activation**) trên trang chi tiết máy chủ.

<figure><img src="../../../../.gitbook/assets/vserver-license-06-activation-guide.png" alt=""><figcaption><p>Cửa sổ hướng dẫn Kích hoạt Windows</p></figcaption></figure>

1. Kết nối vào máy chủ. Xem [Kết nối vào máy chủ Windows sử dụng công cụ Remote Desktop (RDP)](ket-noi-vao-may-chu-ao/ket-noi-vao-may-chu-windows-su-dung-cong-cu-remote-desktop-rdp.md).
2.  Kiểm tra Windows đã được kích hoạt chưa: mở **PowerShell** và chạy lệnh sau.

    ```powershell
    cscript //nologo C:\Windows\System32\slmgr.vbs /xpr
    ```

    Nếu kết quả có dòng **Volume activation will expire** hoặc **permanently activated**, Windows đã được kích hoạt và bạn không cần làm gì thêm. Windows tự gia hạn kích hoạt định kỳ.

    Nếu kết quả là **Windows is in Notification mode**, Windows chưa được kích hoạt: làm tiếp bước sau.

    <figure><img src="../../../../.gitbook/assets/vserver-license-08-ps-not-activated.png" alt=""><figcaption><p>Windows chưa được kích hoạt</p></figcaption></figure>
3.  **Chỉ khi Windows chưa được kích hoạt**: mở **PowerShell** với quyền **Administrator** (ví dụ từ **Server Manager** > **Tools** > **Windows PowerShell**) và chạy các lệnh sau. Ba lệnh đầu đồng bộ giờ hệ thống (bắt buộc), hai lệnh sau trỏ tới máy chủ KMS của GreenNode và kích hoạt Windows.

    ```powershell
    w32tm /config /manualpeerlist:time.windows.com,0x8 /syncfromflags:manual /update
    Restart-Service w32time
    w32tm /resync /force
    cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.vngcloud.vn
    cscript //nologo C:\Windows\System32\slmgr.vbs /ato
    ```
4.  Chờ thông báo **Product activated successfully**, sau đó chạy lại lệnh ở bước 2. Kết quả **Volume activation will expire** kèm ngày hết hạn xác nhận Windows đã được kích hoạt.

    <figure><img src="../../../../.gitbook/assets/vserver-license-09-ps-activated.png" alt=""><figcaption><p>Windows đã được kích hoạt</p></figcaption></figure>

### **Lưu ý**

* Bản quyền được gắn với floating IP đã dùng khi bật. Đối với máy chủ Windows dùng bản quyền do GreenNode cung cấp, bạn không thể gỡ (detach) floating IP khỏi máy chủ để đảm bảo việc gia hạn kích hoạt.
* Máy chủ cần kết nối được tới `kms.vngcloud.vn` qua cổng TCP 1688 (cổng mặc định của KMS) để kích hoạt và tự gia hạn kích hoạt. Không chặn kết nối này bằng tường lửa trong Windows hoặc security group.

### **Câu hỏi thường gặp**

* **Q. Tôi không thấy chức năng Bật bản quyền trong menu?**\
  Chức năng chỉ hiển thị cho máy chủ Windows tạo từ OS Image Windows có hỗ trợ bản quyền, đang được cung cấp và máy chủ chưa có bản quyền. Chức năng bị vô hiệu hoá khi máy chủ không ở trạng thái Active/Stopped, đang di chuyển (migrate) hoặc là máy chủ Marketplace.
* **Q. Cửa sổ Bật bản quyền Windows báo máy chủ chưa có floating IP?**\
  Cửa sổ hiển thị thông báo **Server chưa có floating IP. Hãy gán floating IP cho server trước khi bật bản quyền.** (**This server has no floating IP…**) và nút **BẬT BẢN QUYỀN** bị vô hiệu hoá. Gán floating IP cho máy chủ rồi thực hiện lại.

  <figure><img src="../../../../.gitbook/assets/vserver-license-07-no-floating-ip.png" alt=""><figcaption><p>Máy chủ chưa có floating IP</p></figcaption></figure>
* **Q. Máy chủ tạo kèm GreenNode Windows License có cần làm theo hướng dẫn này không?**\
  Không cần bật bản quyền vì máy chủ đã có bản quyền từ khi tạo. Nếu Windows trên máy chủ chưa được kích hoạt, chỉ cần làm theo **Bước 2. Kích hoạt Windows**.
* **Q. Lệnh `slmgr.vbs /ato` báo lỗi?**\
  Kiểm tra máy chủ có floating IP, giờ hệ thống đã được đồng bộ (chạy lại 3 lệnh `w32tm`) và kết nối tới `kms.vngcloud.vn` cổng TCP 1688 không bị chặn. Nếu vẫn lỗi, liên hệ bộ phận hỗ trợ của GreenNode kèm nội dung thông báo lỗi.
