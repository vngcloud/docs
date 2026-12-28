# Làm việc với S3 Keys

## **Tổng quan** <a href="#tong-quan" id="tong-quan"></a>

S3 key là cặp access key và secret key dùng với các client tool của S3 như s3cmd, S3 SDK. Tại Region Global, S3 key được khởi tạo và phân quyền trên **vIAM**. vStorage Portal chỉ hiển thị danh sách S3 key của project.

{% hint style="info" %}
Nếu cần cấp quyền ngắn hạn cho ứng dụng trên một prefix, hãy sử dụng [Temporary credentials](temporary-credentials.md) thay cho S3 key.
{% endhint %}

***

## Khởi tạo S3 key <a href="#create-s3-key" id="create-s3-key"></a>

Để khởi tạo S3 key, làm theo hướng dẫn bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn thư mục **vStorage credentials**.
3. Chọn **Create a S3 key**.
4. Nhập **Name** của S3 key mà bạn muốn tạo.
5. Chọn **Region** là **Global**.
6. Chọn **vStorage project** mà bạn mong muốn tạo S3 key.
7. Chọn **Create.**
8. Chọn **Copy** hoặc **Download** để tải xuống thông tin Access Key/Secret Key mà bạn vừa khởi tạo.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Chú ý:**

* Bạn cần **lưu lại cặp Access Key/Secret Key** ngay sau khi khởi tạo. Sau đó bạn không thể lấy lại Secret Key.
* Khi S3 key được tạo ra, mặc định **Restriction by IAM = OFF**. Lúc này S3 key có đầy đủ quyền truy cập tới tài nguyên thuộc project mà bạn chọn khi tạo, hệ thống vIAM không thực hiện kiểm tra quyền hạn đối với S3 key này.
* Để giới hạn quyền của S3 key, hãy thực hiện theo mục [Phân quyền cho S3 key](#attach-s3-key) bên dưới.
{% endhint %}

***

## Phân quyền cho S3 key <a href="#attach-s3-key" id="attach-s3-key"></a>

Khi bạn bật **Restriction by IAM = ON**, S3 key được quản lý và kiểm tra quyền hạn bởi hệ thống vIAM, và mặc định không có quyền truy cập bất kỳ tài nguyên nào. Để sử dụng, bạn cần liên kết S3 key tới một Service Account để S3 key thừa hưởng quyền của Service Account đó.

Trước tiên, hãy khởi tạo Service Account và gán policy của product **vstorage-global** theo hướng dẫn tại [Làm việc với Service Account](lam-viec-voi-service-account.md). Sau đó thực hiện các bước bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn thư mục **vStorage credentials**. Tại tab **S3**, bật **Restriction by IAM** cho S3 key mà bạn muốn phân quyền.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-02.png" alt=""><figcaption></figcaption></figure>

3. Chọn tên của S3 key, sau đó chọn tab **Usage**.
4. Tại mục **Used by Service Account**, chọn **Service Account** mà bạn muốn liên kết.
5. Chọn **Done**.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-03.png" alt=""><figcaption></figcaption></figure>

Bạn cũng có thể liên kết từ phía Service Account: chọn thư mục **Service Account**, chọn Service Account, chọn tab **Security credentials**, sau đó chọn **Attach** tại mục **vStorage credential** và chọn các S3 key.

Bạn có thể liên kết nhiều S3 key vào một Service Account, nhưng một S3 key chỉ có thể gán vào một Service Account.

***

## Quyền của S3 key <a href="#s3-key-permissions" id="s3-key-permissions"></a>

Bảng dưới đây áp dụng cho S3 key có **Restriction by IAM = ON**. Mỗi quyền của product **vstorage-global** tương ứng với một hoặc nhiều S3 action. Các quyền thường dùng bao gồm:

| Quyền trên vIAM | S3 action được cấp |
| --- | --- |
| ListBuckets | `s3:ListAllMyBuckets` |
| CreateBucket, DeleteBucket | `s3:CreateBucket`, `s3:DeleteBucket` |
| ListObjects | `s3:ListBucket`, `s3:ListBucketVersions`, `s3:ListBucketMultipartUploads` |
| GetObject | `s3:GetObject`, `s3:GetObjectVersion` |
| PutObject | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |
| DeleteObject | `s3:DeleteObject`, `s3:DeleteObjectVersion` |
| CopyObject | Các action đọc và ghi ở trên, thêm `s3:GetObjectTagging`, `s3:PutObjectTagging` |
| MoveObject, RenameObject | Các action của CopyObject, thêm `s3:DeleteObject`, `s3:DeleteObjectVersion` |

Các quyền cấu hình bucket như `PutBucketVersioning`, `PutBucketCORS`, `PutBucketPolicy`, `PutBucketEncryption` hay `PutLifecycleConfiguration` tương ứng với S3 action cùng tên.

{% hint style="info" %}
Request conditions không được xét đối với S3 key. Xem thêm tại [Hạn chế](han-che.md).
{% endhint %}

***

## Thực hiện làm việc với S3 API (hoặc 3rd party software) thông qua S3 keys

### Kết nối 3rd party softwares với vStorage

Sau khi bạn đã thực hiện khởi tạo project và khởi tạo S3 key thành công, lúc này bạn có thể sử dụng các 3rd party softwares để kết nối và làm việc với project của bạn. Các công cụ 3rd party softwares bạn có thể lựa chọn sử dụng có thể là S3cmd, Cyberduck, Rclone, S3 Browser, MinIO Client,...Trong phạm vi tài liệu này, chúng tôi sẽ hướng dẫn bạn kết nối S3 Browser với vStorage. S3 Browser là công cụ được tối ưu hóa cho phép bạn chia sẻ và tải lên tệp tin của mình. Công cụ này có giao diện tương đối đơn giản, dễ sử dụng và đã tương thích với API của dịch vụ lưu trữ vStorage.

Để tích hợp công cụ S3 Browser với vStorage, bạn có thể thực hiện theo hướng dẫn bên dưới:

1. Tải công cụ người dùng S3 Browser tại đây [https://s3browser.com/download.aspx](https://s3browser.com/download.aspx).
2. Mở ứng dụng **S3 Browser.** Chọn thư mục **Account, sau đó chọn Add new account**

<figure><img src="../../../../.gitbook/assets/image (79).png" alt="" width="295"><figcaption></figcaption></figure>

3. Màn hình Add New Account hiển thị, lúc này bạn nhập các thông tin như sau:

* **Display name:** Tên hiển thị của account. Ví dụ: Demo\_Global
* **Account type**: Chọn **S3 Compatible Storage.**
* **REST Endpoint**: Đường dẫn đến vstorage, đối với Region Global thì đường dẫn là s3.vn-south-1.greennode.ai
* **Access Key ID & Secret Access Key:** Là cặp S3 key bạn đã khởi tạo trên vIAM.

4. Chọn option **Use Secure transfer (SSL/TLS)** vì vStorage chỉ hỗ trợ kênh truyền đã được mã hoá (HTTPS, port 443) để đảm bảo an toàn dữ liệu, vStorage hiện tại không hỗ trợ kênh truyền không mã hoá (HTTP, port 80).
5. Chọn **Add new account.**

<figure><img src="../../../../.gitbook/assets/image (992).png" alt="" width="375"><figcaption></figcaption></figure>

6. Khi kết nối thành công, màn hình S3 Browser sẽ hiển thị như sau:

<figure><img src="../../../../.gitbook/assets/image (993).png" alt=""><figcaption></figcaption></figure>

***

## Xóa S3 keys <a href="#xoa-s3-keys" id="xoa-s3-keys"></a>

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn mục **vStorage credentials**.
3. Trên danh sách S3 key đang có, chọn một hoặc nhiều **S3 key** mà bạn muốn xóa.
4. Chọn **Delete**.

Sau khi xóa, bạn không thể sử dụng S3 key này để truy cập vStorage và không thể khôi phục lại.
