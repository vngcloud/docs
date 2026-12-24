# Working with S3 Keys

## **Overview** <a href="#tong-quan" id="tong-quan"></a>

An S3 key is a pair of access key and secret key used with S3 client tools such as s3cmd and S3 SDK. In the Global Region, S3 keys are created and authorized on **vIAM**. vStorage Portal only shows the list of S3 keys of a project.

{% hint style="info" %}
To give an application short-lived access to a single prefix, use [Temporary credentials](temporary-credentials.md) instead of an S3 key.
{% endhint %}

***

## Create an S3 key <a href="#create-s3-key" id="create-s3-key"></a>

1. Log in to [vIAM - S3 keys](https://iam.console.greennode.ai/vstorage-credentials/s3). You can also open it from vStorage Portal: select **Region Global**, open the details of your project, select **Identity and Access Management**, then follow the link in the S3 keys section.
2. Create an S3 key for your project in the Global Region.
3. Assign permissions to the S3 key. When you use your own policy, select the product **vstorage-global**.
4. Save the Access Key and Secret Key.

{% hint style="info" %}
**Attention:**

* Save the **Access Key/Secret Key pair** right after creating it. You will not be able to get the Secret Key later.
* An S3 key can only perform the actions allowed by the policies attached to it.
{% endhint %}

***

## Permissions of an S3 key <a href="#s3-key-permissions" id="s3-key-permissions"></a>

Each permission of the product **vstorage-global** corresponds to one or more S3 actions. The most common ones are:

| Permission on vIAM | S3 actions granted |
| --- | --- |
| ListBuckets | `s3:ListAllMyBuckets` |
| CreateBucket, DeleteBucket | `s3:CreateBucket`, `s3:DeleteBucket` |
| ListObjects | `s3:ListBucket`, `s3:ListBucketVersions`, `s3:ListBucketMultipartUploads` |
| GetObject | `s3:GetObject`, `s3:GetObjectVersion` |
| PutObject | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts` |
| DeleteObject | `s3:DeleteObject`, `s3:DeleteObjectVersion` |
| CopyObject | Read and write actions above, plus `s3:GetObjectTagging`, `s3:PutObjectTagging` |
| MoveObject, RenameObject | Actions of CopyObject, plus `s3:DeleteObject`, `s3:DeleteObjectVersion` |

Permissions that configure a bucket, such as `PutBucketVersioning`, `PutBucketCORS`, `PutBucketPolicy`, `PutBucketEncryption` or `PutLifecycleConfiguration`, correspond to the S3 action of the same name.

{% hint style="info" %}
Request conditions are not evaluated for S3 keys. See [Limitation](limitation.md).
{% endhint %}

***

## Work with the S3 API (or 3rd party software) via S3 keys <a href="#thuc-hien-lam-viec-voi-s3-api-hoac-3rd-party-software-thong-qua-s3-keys" id="thuc-hien-lam-viec-voi-s3-api-hoac-3rd-party-software-thong-qua-s3-keys"></a>

### Connect 3rd party softwares to vStorage <a href="#ket-noi-3rd-party-softwares-voi-vstorage" id="ket-noi-3rd-party-softwares-voi-vstorage"></a>

After you have successfully initialized the project and initialized the S3 key, you can now use 3rd party softwares to connect and work with your project. The 3rd party softwares you can choose to use can be S3cmd, Cyberduck, Rclone, S3 Browser, MinIO Client,... In this document, we will guide you to connect S3 Browser with vStorage. S3 Browser is an optimized tool that allows you to share and upload your files. This tool has a relatively simple interface, is easy to use and is compatible with the API of the vStorage storage service.

To integrate the S3 Browser tool with vStorage, you can follow the instructions below:

1. Download the S3 Browser user tool here [https://s3browser.com/download.aspx](https://s3browser.com/download.aspx) .
2. Open the S3 Browser app **.** Select the Account folder, **then select Add new account**

<figure><img src="../../../../.gitbook/assets/image (530).png" alt="" width="295"><figcaption></figcaption></figure>

3. The Add New Account screen appears, now you enter the following information:
   * **Display name:** Display name of the account. Example: Demo\_Global
   * **Account type** : Select **S3 Compatible Storage.**
   * **REST Endpoint** : Path to vstorage, for Region Global the path is [s3.vn-south-1.greennode.ai](https://s3.vn-south-1.greennode.ai/)
   * **Access Key ID & Secret Access Key:** This is the S3 key pair you created on vIAM.
4. Select the **Use Secure transfer (SSL/TLS)** option because vStorage only supports encrypted transmission channels (HTTPS, port 443) to ensure data security, vStorage currently does not support unencrypted transmission channels (HTTP, port 80).
5. Select **Add new account.**

<figure><img src="../../../../.gitbook/assets/image (531).png" alt="" width="375"><figcaption></figcaption></figure>

6. When the connection is successful, the S3 Browser screen will display as follows:

<figure><img src="../../../../.gitbook/assets/image (532).png" alt=""><figcaption></figcaption></figure>

***

## Delete S3 keys <a href="#xoa-s3-keys" id="xoa-s3-keys"></a>

1. Log in to [vIAM - S3 keys](https://iam.console.greennode.ai/vstorage-credentials/s3).
2. Select the **S3 key** you want to delete, then select **Delete**.

Once an S3 key is deleted, you can no longer use it to access vStorage and it cannot be recovered.
