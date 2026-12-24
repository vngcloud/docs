# Access Management

In the Global Region, you can use the following types of accounts and credentials to access vStorage:

* **Root User Account:** The first account [created](https://register.greennode.ai/signup) on GreenNode, with full access to all resources.
* **IAM User Account, Service Account:** Accounts created under a Root User Account. Their access depends on the policies set by the Root User Account.
* **S3 keys:** A pair of access key and secret key for S3 client tools such as s3cmd and S3 SDK. In the Global Region, S3 keys are created and authorized on vIAM.
* **Temporary credentials:** A short-lived access key, secret key and session token, limited to one object prefix in a bucket.

<table data-full-width="true"><thead><tr><th>Type</th><th>Access channel</th><th>Created on</th><th>Default permission</th><th>Granting permission</th></tr></thead><tbody><tr><td>Root User Account</td><td>vStorage Portal</td><td>GreenNode registration</td><td>Full rights on projects and buckets</td><td>Not required</td></tr><tr><td><a href="working-with-iam-user-account.md">IAM User Account</a></td><td>vStorage Portal</td><td>vIAM</td><td>No access</td><td>IAM Policy</td></tr><tr><td><a href="working-with-service-account.md">Service Account</a></td><td>vStorage API</td><td>vIAM</td><td>No access</td><td>IAM Policy</td></tr><tr><td><a href="working-with-s3-keys.md">S3 keys</a></td><td>S3 API, 3rd party software</td><td>vIAM</td><td>Full rights on the project selected when creating the key</td><td>Turn on Restriction by IAM and attach the key to a Service Account</td></tr><tr><td><a href="temporary-credentials.md">Temporary credentials</a></td><td>S3 API, 3rd party software</td><td>vStorage Portal, vStorage API</td><td>According to the selected permission mode, on one prefix</td><td>Permission mode chosen at creation</td></tr></tbody></table>

{% hint style="info" %}
When you create an IAM Policy for the Global Region, select the product **vstorage-global**. Policies of the product **vstorage** do not apply to S3 keys of the Global Region.
{% endhint %}
