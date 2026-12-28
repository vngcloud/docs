# Temporary credentials

## Tổng quan <a href="#overview" id="overview"></a>

**Temporary credentials (STS)** là bộ S3 credential có thời hạn ngắn, chỉ dùng được trong một object prefix của bucket. Hãy sử dụng tính năng này khi bạn cần cho ứng dụng, người dùng hoặc đối tác truy cập một phần dữ liệu mà không phải chia sẻ S3 key dài hạn. Tính năng chỉ có tại Region Global.

Mỗi bộ temporary credentials bao gồm **Access key**, **Secret key** và **Session token**. Bạn phải sử dụng đồng thời cả ba giá trị. Khi hết hạn, bộ credential sẽ không còn sử dụng được.

***

## Quyền truy cập <a href="#permission-modes" id="permission-modes"></a>

| Quyền truy cập | Giá trị trong API | Quyền trên prefix đã chọn |
| --- | --- | --- |
| Đọc và ghi | `READ_WRITE` (mặc định) | `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |
| Chỉ đọc | `READ_ONLY` | `s3:GetObject`, `s3:ListBucket` |
| Chỉ ghi | `WRITE_ONLY` | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |

Temporary credentials không thể cấu hình bucket hoặc truy cập dữ liệu ngoài prefix đã chọn.

***

## Khởi tạo temporary credentials trên vStorage Portal <a href="#portal" id="portal"></a>

1. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list).
2. Chọn **Region Global**, sau đó chọn **project** chứa bucket của bạn. Bạn cần có role **Admin** trên project này.
3. Tại bucket, chọn biểu tượng **Thao tác** (hoặc chọn bucket, sau đó chọn **⋮** trên thanh công cụ) và chọn **Temporary credentials**.
4. Nhập các thông tin sau:
   * **Object prefix**: prefix mà bạn muốn cấp quyền, ví dụ `workspace-id/`. Bạn bắt buộc phải nhập prefix, prefix không được bắt đầu bằng dấu `/`.
   * **Quyền truy cập**: **Đọc và ghi**, **Chỉ đọc** hoặc **Chỉ ghi**.
   * **Thời gian hết hạn**: số giờ và phút, từ 15 phút đến 12 giờ.
5. Chọn **Tạo**, sau đó lưu lại **Access key**, **Secret key**, **Session token**, **Endpoint** và **Thời gian hết hạn**.

<figure><img src="../../../../.gitbook/assets/global-vi-bucket-temp-credential-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Temporary credentials chỉ hiển thị một lần duy nhất. vStorage không lưu lại nên bạn không thể xem lại.
{% endhint %}

***

## Khởi tạo temporary credentials qua vStorage API <a href="#api" id="api"></a>

Lấy access token bằng Service Account theo hướng dẫn tại [Làm việc với Service Account](lam-viec-voi-service-account.md), sau đó gọi API:

```bash
curl -X POST 'https://api.vstorage.greennode.ai/api/v1/users/sts_credentials' \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "projectId": "<project-id>",
    "bucketName": "<bucket-name>",
    "prefix": "workspace-id/",
    "durationSeconds": 3600,
    "permissionMode": "READ_WRITE"
  }'
```

| Tham số | Bắt buộc | Mô tả |
| --- | --- | --- |
| `projectId` | Có | ID của project. Project phải đang hoạt động và bạn phải có role Admin trên project. |
| `bucketName` | Có | Tên bucket thuộc project. |
| `prefix` | Có | Bắt đầu bằng chữ cái hoặc số, chỉ chứa chữ cái, số, `.`, `_`, `-` và `/`. Không được chứa `//` hoặc `../`. |
| `durationSeconds` | Không | Từ 900 đến 43200 giây. Mặc định là 900. |
| `permissionMode` | Không | `READ_WRITE`, `READ_ONLY`, `WRITE_ONLY`. Mặc định là `READ_WRITE`. |

Trường `data` trong response bao gồm:

```json
{
  "projectId": "<project-id>",
  "bucketName": "<bucket-name>",
  "prefix": "workspace-id/",
  "accessKey": "<access-key>",
  "secretKey": "<secret-key>",
  "sessionToken": "<session-token>",
  "expiration": "<expiration-time>",
  "endpoint": "https://s3.vn-south-1.greennode.ai"
}
```

***

## Sử dụng temporary credentials <a href="#usage" id="usage"></a>

**AWS CLI:** thêm profile vào tệp tin `~/.aws/credentials`:

```ini
[global-temp]
aws_access_key_id = <access-key>
aws_secret_access_key = <secret-key>
aws_session_token = <session-token>
```

Sau đó làm việc với object trong prefix được cấp quyền:

```bash
aws s3 cp ./file.txt s3://<bucket-name>/workspace-id/file.txt \
  --endpoint-url https://s3.vn-south-1.greennode.ai --profile global-temp

aws s3 ls s3://<bucket-name>/workspace-id/ \
  --endpoint-url https://s3.vn-south-1.greennode.ai --profile global-temp
```

**Rclone:** thêm session token vào `rclone.conf`:

```ini
[vstorage-global-temp]
type = s3
provider = Other
access_key_id = <access-key>
secret_access_key = <secret-key>
session_token = <session-token>
endpoint = https://s3.vn-south-1.greennode.ai
```

***

## Lưu ý <a href="#notes" id="notes"></a>

* Luôn chỉ định prefix được cấp quyền. Thao tác liệt kê toàn bộ bucket hoặc danh sách bucket sẽ bị từ chối.
* Mỗi project có giới hạn số lượng temporary credentials còn hiệu lực. Khi đạt giới hạn, bạn cần chờ một số credential hết hạn.
* Xem thêm [Hạn chế](han-che.md).
