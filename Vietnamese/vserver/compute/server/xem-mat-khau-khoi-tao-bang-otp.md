# Xem mật khẩu khởi tạo bằng mã OTP

Để bảo vệ thông tin đăng nhập, GreenNode **không gửi mật khẩu khởi tạo của máy chủ ảo qua email**. Email thông báo tạo máy chủ chỉ chứa **tên đăng nhập** và **mã xác minh (OTP)** gồm 6 chữ số. Bạn dùng mã này trên GreenNode Portal để xem mật khẩu khởi tạo **một lần duy nhất**.

Như vậy, để xem được mật khẩu cần có cùng lúc: quyền truy cập Portal **và** email của tài khoản chính (root).

{% hint style="info" %}
Ảnh minh hoạ trong trang này dùng giao diện tiếng Anh của Portal. Tên nút, tên mục bằng tiếng Việt và tiếng Anh được ghi cùng nhau, ví dụ **Mật khẩu khởi tạo** (**Initial Password**).
{% endhint %}

### **Phạm vi áp dụng**

| Máy chủ ảo | Cách nhận mật khẩu khởi tạo |
| --- | --- |
| Tạo từ OS Image (Linux, Windows) có dùng mật khẩu — mật khẩu do hệ thống tự sinh hoặc do bạn tự nhập khi tạo | Xem trên Portal bằng mã OTP (trang này) |
| Tạo từ image Marketplace | Như trước đây, theo email thông báo của từng ứng dụng |
| Tạo từ My Image (image tự tạo), từ bản sao lưu hoặc snapshot | Như trước đây |

{% hint style="info" %}
Email chứa mã OTP luôn được gửi tới **email của tài khoản chính (root)**, kể cả khi máy chủ được tạo bởi IAM user. IAM user cần xin mã OTP từ chủ tài khoản để xem mật khẩu.
{% endhint %}

### **Điều kiện**

* Máy chủ ảo đã được tạo thành công và bạn đã nhận email **[GreenNode] [Server Login Information] Thông tin đăng nhập máy chủ**.
* Còn trong thời hạn xem mật khẩu: **3 ngày** kể từ khi máy chủ được tạo xong. Thời hạn chính xác hiển thị tại dòng **Mật khẩu khởi tạo** trên trang chi tiết máy chủ.
* Mật khẩu chưa được xem lần nào.

### **Cách thực hiện**

1.  Mở email có tiêu đề **[GreenNode] [Server Login Information] Thông tin đăng nhập máy chủ**, ghi lại **Tên đăng nhập** (**Username**) và **Mã xác minh để xem mật khẩu (OTP)** (**Verification code to view the password (OTP)**). Email có cả phần tiếng Việt và phần tiếng Anh (**English below**).

    <figure><img src="../../../../.gitbook/assets/vserver-otp-01-email.png" alt=""><figcaption><p>Email thông báo tạo máy chủ chứa tên đăng nhập và mã OTP</p></figcaption></figure>
2.  Truy cập trang Cloud Server tại [https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server](https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server), bấm vào tên máy chủ để mở trang chi tiết.

    <figure><img src="../../../../.gitbook/assets/vserver-otp-02-server-list.png" alt=""><figcaption><p>Chọn máy chủ trong danh sách Cloud Server</p></figcaption></figure>
3.  Trong mục **Thông tin tổng quan** (**General information**), dòng **Mật khẩu khởi tạo** (**Initial Password**) hiển thị mật khẩu đang được ẩn (`••••••••`) và thời hạn xem (**Hiển thị đến** / **Visible until** ngày giờ). Bấm biểu tượng **con mắt** bên cạnh.

    <figure><img src="../../../../.gitbook/assets/vserver-otp-03-detail-row.png" alt=""><figcaption><p>Dòng Mật khẩu khởi tạo trên trang chi tiết máy chủ</p></figcaption></figure>
4.  Cửa sổ **Xem mật khẩu khởi tạo** (**View initial password**) hiện ra. Nhập mã OTP 6 chữ số trong email vào ô **Mã OTP** (**OTP code**, có thể dán), sau đó bấm **Xác minh** (**Verify**). Nút **Xác minh** chỉ bấm được khi đã nhập mã.

    <figure><img src="../../../../.gitbook/assets/vserver-otp-04-popup-input.png" alt=""><figcaption><p>Nhập mã OTP và bấm Xác minh</p></figcaption></figure>
5.  Xác minh thành công, cửa sổ hiển thị **Tên đăng nhập** (**Username**) và **Mật khẩu** (**Password**). Bấm biểu tượng sao chép bên cạnh mật khẩu và **lưu mật khẩu lại ngay** ở nơi an toàn, sau đó bấm **Đóng** (**Close**).

    <figure><img src="../../../../.gitbook/assets/vserver-otp-05-popup-result.png" alt=""><figcaption><p>Tên đăng nhập và mật khẩu sau khi xác minh (mật khẩu được che trong ảnh minh hoạ)</p></figcaption></figure>
6.  Sau khi đóng cửa sổ, dòng **Mật khẩu khởi tạo** (**Initial Password**) vẫn giữ mật khẩu kèm cảnh báo cho tới khi bạn tải lại hoặc rời khỏi trang. Bấm biểu tượng con mắt để ẩn/hiện mật khẩu.

    <figure><img src="../../../../.gitbook/assets/vserver-otp-06-detail-revealed.png" alt=""><figcaption><p>Mật khẩu được giữ trên trang cho tới khi tải lại hoặc rời trang (mật khẩu được che trong ảnh minh hoạ)</p></figcaption></figure>
7.  Khi bạn tải lại trang (F5) hoặc mở lại trang chi tiết, dòng **Mật khẩu khởi tạo** không còn hiển thị.

    <figure><img src="../../../../.gitbook/assets/vserver-otp-07-after-reload.png" alt=""><figcaption><p>Sau khi tải lại trang, dòng Mật khẩu khởi tạo không còn hiển thị</p></figcaption></figure>

{% hint style="warning" %}
**Mật khẩu chỉ hiển thị 1 lần.** Khi bạn tải lại trang (F5) hoặc rời khỏi trang, mật khẩu bị xoá khỏi hệ thống, dòng **Mật khẩu khởi tạo** không còn hiển thị và không thể xem lại. GreenNode không lưu và không thể khôi phục mật khẩu này.
{% endhint %}

Dùng tên đăng nhập và mật khẩu vừa lấy để kết nối vào máy chủ:

* Windows: [Kết nối vào máy chủ Windows sử dụng công cụ Remote Desktop (RDP)](ket-noi-vao-may-chu-ao/ket-noi-vao-may-chu-windows-su-dung-cong-cu-remote-desktop-rdp.md)
* Linux: [Kết nối vào máy chủ Linux bằng công cụ SSH Client](ket-noi-vao-may-chu-ao/ket-noi-vao-may-chu-linux-bang-cong-cu-ssh-client.md)

### **Quy tắc của mã OTP**

| Quy tắc | Giá trị |
| --- | --- |
| Độ dài | 6 chữ số |
| Số lần sử dụng | 1 lần. Không gửi lại, không tạo mã mới |
| Thời hạn | Bằng thời hạn xem mật khẩu (3 ngày kể từ khi máy chủ tạo xong) |
| Nhập sai 5 lần liên tiếp | Tạm khoá 15 phút |
| Nhập sai 20 lần trong 24 giờ | Tạm khoá 24 giờ |
| Nhập sai | Mã vẫn giữ nguyên hiệu lực, bạn có thể nhập lại sau khi hết thời gian khoá |

### **Xử lý sự cố**

| Thông báo | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Mã OTP phải gồm đúng 6 chữ số. (The OTP code must be exactly 6 digits.) | Mã nhập thiếu, thừa hoặc có ký tự khác số | Nhập đúng 6 chữ số trong email |
| Mã không đúng, còn {n} lần thử (Incorrect code, {n} attempt(s) left) | Mã không khớp. Ô nhập được xoá trống để bạn nhập lại | Kiểm tra lại email của **đúng máy chủ** (mỗi máy chủ có mã riêng) rồi nhập lại |
| Nhập sai quá nhiều lần, thử lại sau {thời gian} (Too many incorrect attempts, try again after {time}) | Nhập sai quá số lần cho phép | Chờ tới thời điểm được hiển thị rồi nhập lại |
| Mật khẩu không còn khả dụng (đã xem hoặc hết hạn) (The password is no longer available (already viewed or expired)) | Mật khẩu đã được xem, hoặc đã hết thời hạn xem | Không thể xem lại, xem phần Câu hỏi thường gặp |

<figure><img src="../../../../.gitbook/assets/vserver-otp-08-wrong-code.png" alt=""><figcaption><p>Thông báo khi nhập sai mã OTP</p></figcaption></figure>

### **Câu hỏi thường gặp**

* **Q. Tôi không thấy dòng Mật khẩu khởi tạo trên trang chi tiết máy chủ?**\
  Dòng này chỉ hiển thị khi máy chủ thuộc phạm vi áp dụng, mật khẩu chưa được xem và còn trong thời hạn xem. Máy chủ tạo từ Marketplace, My Image, bản sao lưu hoặc snapshot không có dòng này.
* **Q. Tôi đã xem mật khẩu nhưng quên lưu lại, hoặc đã quá thời hạn xem?**\
  Hệ thống không lưu mật khẩu sau khi bạn xem hoặc sau khi hết hạn, vì vậy không thể xem lại. Nếu bạn vẫn đăng nhập được vào máy chủ (ví dụ bằng SSH Key), hãy đổi mật khẩu trong hệ điều hành. Nếu không, bạn có thể tạo lại máy chủ hoặc liên hệ bộ phận hỗ trợ của GreenNode.
* **Q. Tôi không nhận được email chứa mã OTP?**\
  Kiểm tra hộp thư của **email tài khoản chính (root)**, bao gồm thư mục Spam/Junk. Mã chỉ được gửi một lần khi máy chủ tạo xong, hệ thống không gửi lại mã.
* **Q. Tôi là IAM user, làm sao để xem mật khẩu?**\
  Email chứa mã OTP được gửi tới chủ tài khoản (root). Bạn cần nhận mã từ chủ tài khoản và có quyền xem máy chủ trên Portal.
* **Q. Có thể lấy mật khẩu khởi tạo qua API hoặc Terraform không?**\
  Hiện tại mật khẩu khởi tạo chỉ xem được trên GreenNode Portal.
