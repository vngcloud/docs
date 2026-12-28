# Temporary credentials

## Overview <a href="#overview" id="overview"></a>

**Temporary credentials (STS)** are short-lived S3 credentials limited to one object prefix in a bucket. Use them to give an application, a user or a partner access to part of your data without sharing a long-lived S3 key. This feature is only available in the Global Region.

Each set of temporary credentials includes an **Access key**, a **Secret key** and a **Session token**. You must use all three together. They stop working when they expire.

***

## Permission modes <a href="#permission-modes" id="permission-modes"></a>

| Permission mode | Value in API | Permissions on the selected prefix |
| --- | --- | --- |
| Read & write | `READ_WRITE` (default) | `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |
| Read only | `READ_ONLY` | `s3:GetObject`, `s3:ListBucket` |
| Write only | `WRITE_ONLY` | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |

Temporary credentials cannot configure the bucket or access anything outside the selected prefix.

***

## Create temporary credentials on vStorage Portal <a href="#portal" id="portal"></a>

1. Log in to [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list).
2. Select **Region Global**, then select the **project** containing your bucket. You need the **Admin** role on this project.
3. At the bucket, select the **Action** icon (or select the bucket, then select **⋮** on the toolbar) and select **Temporary credentials**.
4. Enter the following information:
   * **Object prefix**: the prefix to grant access to, for example `workspace-id/`. The prefix is required and must not start with `/`.
   * **Permission mode**: **Read & write**, **Read only** or **Write only**.
   * **Expiration time**: hours and minutes, from 15 minutes to 12 hours.
5. Select **Generate**, then save the **Access key**, **Secret key**, **Session token**, **Endpoint** and **Expiration**.

<figure><img src="../../../../.gitbook/assets/global-en-bucket-temp-credential-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Temporary credentials are displayed only once. vStorage does not store them, so you cannot view them again.
{% endhint %}

***

## Create temporary credentials through vStorage API <a href="#api" id="api"></a>

Get an access token with your Service Account as described in [Working with Service Account](working-with-service-account.md), then call:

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

| Parameter | Required | Description |
| --- | --- | --- |
| `projectId` | Yes | Project ID. The project must be active and you must have the Admin role on it. |
| `bucketName` | Yes | Name of a bucket that belongs to the project. |
| `prefix` | Yes | Starts with a letter or number and contains only letters, numbers, `.`, `_`, `-` and `/`. It must not contain `//` or `../`. |
| `durationSeconds` | No | From 900 to 43200 seconds. The default is 900. |
| `permissionMode` | No | `READ_WRITE`, `READ_ONLY`, `WRITE_ONLY`. The default is `READ_WRITE`. |

The `data` object of the response contains:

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

## Use temporary credentials <a href="#usage" id="usage"></a>

**AWS CLI:** add a profile to the `~/.aws/credentials` file:

```ini
[global-temp]
aws_access_key_id = <access-key>
aws_secret_access_key = <secret-key>
aws_session_token = <session-token>
```

Then work with objects in the granted prefix:

```bash
aws s3 cp ./file.txt s3://<bucket-name>/workspace-id/file.txt \
  --endpoint-url https://s3.vn-south-1.greennode.ai --profile global-temp

aws s3 ls s3://<bucket-name>/workspace-id/ \
  --endpoint-url https://s3.vn-south-1.greennode.ai --profile global-temp
```

**Rclone:** add the session token to `rclone.conf`:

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

## Notes <a href="#notes" id="notes"></a>

* Always include the granted prefix. Listing the whole bucket or listing all buckets is denied.
* Each project has a limit on the number of unexpired temporary credentials. When you reach it, wait for some of them to expire.
* See also [Limitation](limitation.md).
