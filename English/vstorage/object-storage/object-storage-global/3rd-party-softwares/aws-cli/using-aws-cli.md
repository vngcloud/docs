# Using AWS CLI

## **Some common use cases**

#### 1. Create a new bucket

```bash
aws s3api create-bucket \
  --bucket demoawscli-bucket \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 2. Upload object

Example 1:

```bash
aws s3 cp ./local-file.txt s3://demoawscli-bucket/file.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

Example 2:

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

#### 3. Download object

```bash
aws s3 cp s3://demoawscli-bucket/file.txt ./downloaded.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 4. List objects in bucket

```bash
aws s3 ls s3://demoawscli-bucket/ \
  --recursive \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### 5. Delete object

```bash
aws s3 rm s3://demoawscli-bucket/file.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

## **Some advanced use cases**

#### Copy directory from local to object storage:

```bash
aws s3 cp ./my-folder/ s3://demoawscli-bucket/my-folder/ \
  --recursive \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Synchronize directory from local to object storage:

```bash
aws s3 sync ./local-folder/ s3://demoawscli-bucket/backup/ \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Get object metadata

```bash
aws s3api head-object \
  --bucket demoawscli-bucket \
  --key my-folder/randomfile_1.txt \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Generate presigned URL for object

```bash
aws s3 presign s3://demoawscli-bucket/my-folder/randomfile_1.txt \
  --expires-in 3600 \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Enable bucket versioning

```bash
aws s3api put-bucket-versioning \
  --bucket demoawscli-bucket \
  --versioning-configuration Status=Enabled \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

#### Config bucket policy

```bash
aws s3api put-bucket-policy \
  --bucket demoawscli-bucket \
  --policy file://bucket-policy.json \
  --profile global-prod \
  --endpoint-url https://s3.vn-south-1.greennode.ai
```

> You need to create the appropriate `bucket-policy.json` file first. See [here](../../features-of-object-storage/working-with-bucket/working-with-buckets-via-vstorage-portal/bucket-policy.md) for more details.

For details of other features, please refer to [https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-commandstructure.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-commandstructure.html)
