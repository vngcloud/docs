# Bước 4: Khởi tạo S3 key

Tại Region Global, S3 key được khởi tạo trên **vIAM**, không phải trên vStorage Portal. Để khởi tạo S3 key:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn thư mục **vStorage credentials**.
3. Chọn **Create a S3 key**.
4. Nhập **Name** của S3 key mà bạn muốn tạo.
5. Chọn **Region** là **Global**.
6. Chọn **vStorage project** mà bạn đã tạo tại Bước 1.
7. Chọn **Create.**
8. Chọn **Copy** hoặc **Download** để tải xuống thông tin Access Key/Secret Key mà bạn vừa khởi tạo.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Chú ý:**

* Bạn cần **lưu lại cặp Access Key/Secret Key** ngay sau khi khởi tạo. Sau đó bạn không thể lấy lại Secret Key.
* S3 key mới có đầy đủ quyền trên project đã chọn. Để giới hạn quyền, xem tại [Phân quyền cho S3 key](../quan-ly-truy-cap/lam-viec-voi-s3-keys.md#attach-s3-key).
{% endhint %}

Chi tiết xem tại [Làm việc với S3 Keys](../quan-ly-truy-cap/lam-viec-voi-s3-keys.md).
