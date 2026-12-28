# Working with S3 Keys

## **Overview** <a href="#tong-quan" id="tong-quan"></a>

An S3 key is a pair of access key and secret key used with S3 client tools such as s3cmd and S3 SDK. In the Global Region, S3 keys are created and authorized on **vIAM**. vStorage Portal only shows the list of S3 keys of a project.

{% hint style="info" %}
To give an application short-lived access to a single prefix, use [Temporary credentials](temporary-credentials.md) instead of an S3 key.
{% endhint %}

***

## Create an S3 key <a href="#create-s3-key" id="create-s3-key"></a>

To create an S3 key, follow the steps below:

1. Log in to [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) with your Root User Account.
2. Select **vStorage credentials**.
3. Select **Create a S3 key**.
4. Enter the **Name** of the S3 key you want to create.
5. For **Region**, select **Global**.
6. Select the **vStorage project** you want to create the S3 key for.
7. Select **Create**.
8. Select **Copy** or **Download** to save the Access Key/Secret Key you have just created.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Attention:**

* Save the **Access Key/Secret Key pair** right after creating it. You will not be able to get the Secret Key later.
* A new S3 key has **Restriction by IAM = OFF** by default. It has full access to the resources of the project you selected when creating it, and vIAM does not check its permissions.
* To limit what an S3 key can do, follow [Assign permissions to an S3 key](#attach-s3-key) below.
{% endhint %}

***

## Assign permissions to an S3 key <a href="#attach-s3-key" id="attach-s3-key"></a>

When you set **Restriction by IAM = ON**, vIAM manages the S3 key and checks its permissions, and the key has no access to any resource by default. To use it, attach it to a Service Account so that it inherits the permissions of that Service Account.

First, create a Service Account and attach policies of the product **vstorage-global** to it, as described in [Working with Service Account](working-with-service-account.md). Then follow the steps below:

1. Log in to [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) with your Root User Account.
2. Select **vStorage credentials**. On the **S3** tab, turn on **Restriction by IAM** for the S3 key you want to restrict.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-02.png" alt=""><figcaption></figcaption></figure>

3. Select the name of the S3 key, then select the **Usage** tab.
4. In the **Used by Service Account** section, select the **Service Account** you want to attach the key to.
5. Select **Done**.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-03.png" alt=""><figcaption></figcaption></figure>

You can also attach keys from the Service Account side: select **Service Account**, select the Service Account, select the **Security credentials** tab, then select **Attach** in the **vStorage credential** section and select the S3 keys.

You can attach multiple S3 keys to one Service Account, but an S3 key can only be attached to one Service Account.

***

## Permissions of an S3 key <a href="#s3-key-permissions" id="s3-key-permissions"></a>

The table below applies to S3 keys with **Restriction by IAM = ON**. Each permission of the product **vstorage-global** corresponds to one or more S3 actions. The most common ones are:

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

1. Log in to [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) with your Root User Account.
2. Select **vStorage credentials**.
3. From the list of S3 keys, select one or more **S3 keys** you want to delete.
4. Select **Delete**.

Once an S3 key is deleted, you can no longer use it to access vStorage and it cannot be recovered.
