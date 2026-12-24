# Sử dụng công cụ AWS CLI

## **Một số use case thông thường**

#### 1. Tạo bucket mới

```bash
aws s3api create-bucket \
  --bucket demoawscli-bucket \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 2. Tải lên tệp tin

Ví dụ 1:

```bash
aws s3 cp ./local-file.txt s3://demoawscli-bucket/file.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

Ví dụ 2:

```bash
aws s3api put-object \
  --bucket demoawscli-bucket \
  --key test-folder/style.css \
  --body ./demo-file.gz \
  --content-type "text/css; charset=utf-8" \
  --cache-control "max-age=31536000, no-transform, public" \
  --content-encoding "gzip" \
  --acl public-read \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 3. Tải xuống object

```bash
aws s3 cp s3://demoawscli-bucket/file.txt ./downloaded.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 4. Liệt kê object trong bucket

```bash
aws s3 ls s3://demoawscli-bucket/ \
  --recursive \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 5. Xoá object

```bash
aws s3 rm s3://demoawscli-bucket/file.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

## **Một số use case nâng cao**

#### Sao chép thư mục từ local tới object storage:

```bash
aws s3 cp ./my-folder/ s3://demoawscli-bucket/my-folder/ \
  --recursive \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Đồng bộ thư mục từ local tới object storage:

```bash
aws s3 sync ./local-folder/ s3://demoawscli-bucket/backup/ \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Lấy thông tin metadata của object

```bash
aws s3api head-object \
  --bucket demoawscli-bucket \
  --key my-folder/randomfile_1.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Tạo URL truy cập tạm thời (presigned URL)

```bash
aws s3 presign s3://demoawscli-bucket/my-folder/randomfile_1.txt \
  --expires-in 3600 \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Bật versioning cho bucket

```bash
aws s3api put-bucket-versioning \
  --bucket demoawscli-bucket \
  --versioning-configuration Status=Enabled \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Gán bucket policy

```bash
aws s3api put-bucket-policy \
  --bucket demoawscli-bucket \
  --policy file://bucket-policy.json \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

> Bạn cần tạo file `bucket-policy.json` phù hợp trước. Chi tiết tham khảo thêm tại [đây](../../cac-tinh-nang-cua-object-storage/lam-viec-voi-bucket/lam-viec-voi-bucket-thong-qua-vstorage-portal/su-dung-tinh-nang-bucket-policy.md).

Chi tiết các tính năng khác vui lòng tham khảo thêm tại [https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-commandstructure.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-commandstructure.html)
