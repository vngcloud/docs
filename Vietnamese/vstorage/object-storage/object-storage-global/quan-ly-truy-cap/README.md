# Quản lý truy cập

Trên Region Global, bạn có thể sử dụng các loại tài khoản và thông tin xác thực sau để truy cập vào vStorage:

* **Root User Account:** Là tài khoản [khởi tạo đầu tiên](https://register.greennode.ai/signup) trên GreenNode, có đầy đủ quyền trên tất cả tài nguyên.
* **IAM User Account, Service Account:** Là tài khoản được tạo từ Root User Account. Quyền truy cập phụ thuộc vào policy do Root User Account thiết lập.
* **S3 keys:** Là cặp access key và secret key dùng với các client tool của S3 như s3cmd, S3 SDK. Tại Region Global, S3 key được khởi tạo và phân quyền trên vIAM.
* **Temporary credentials:** Là bộ access key, secret key và session token có thời hạn ngắn, chỉ dùng được trong một object prefix của bucket.

<table data-full-width="true"><thead><tr><th>Loại</th><th>Kênh truy cập</th><th>Nơi khởi tạo</th><th>Quyền hạn mặc định</th><th>Cách phân quyền</th></tr></thead><tbody><tr><td>Root User Account</td><td>vStorage Portal</td><td>Đăng ký tài khoản GreenNode</td><td>Full quyền trên project và bucket</td><td>Không cần</td></tr><tr><td><a href="lam-viec-voi-iam-user-account.md">IAM User Account</a></td><td>vStorage Portal</td><td>vIAM</td><td>Chưa có quyền truy cập</td><td>IAM Policy</td></tr><tr><td><a href="lam-viec-voi-service-account.md">Service Account</a></td><td>vStorage API</td><td>vIAM</td><td>Chưa có quyền truy cập</td><td>IAM Policy</td></tr><tr><td><a href="lam-viec-voi-s3-keys.md">S3 keys</a></td><td>S3 API, 3rd party software</td><td>vIAM</td><td>Full quyền trên project đã chọn khi tạo key</td><td>Bật Restriction by IAM và liên kết key với Service Account</td></tr><tr><td><a href="temporary-credentials.md">Temporary credentials</a></td><td>S3 API, 3rd party software</td><td>vStorage Portal, vStorage API</td><td>Theo quyền truy cập đã chọn, trên một prefix</td><td>Chọn quyền truy cập khi khởi tạo</td></tr></tbody></table>

{% hint style="info" %}
Khi tạo IAM Policy cho Region Global, hãy chọn product **vstorage-global**. Policy của product **vstorage** không áp dụng cho S3 key của Region Global.
{% endhint %}
