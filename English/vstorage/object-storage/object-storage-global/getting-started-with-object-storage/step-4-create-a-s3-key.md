# Step 4: Create a S3 Key

In the Global Region, S3 keys are created on **vIAM**, not on vStorage Portal. To create an S3 key:

1. Log in to [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) with your Root User Account.
2. Select **vStorage credentials**.
3. Select **Create a S3 key**.
4. Enter the **Name** of the S3 key you want to create.
5. For **Region**, select **Global**.
6. Select the **vStorage project** you created in Step 1.
7. Select **Create**.
8. Select **Copy** or **Download** to save the Access Key/Secret Key you have just created.

<figure><img src="../../../../.gitbook/assets/global-iam-s3-01.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Attention:**

* Save the **Access Key/Secret Key pair** right after creating it. You will not be able to get the Secret Key later.
* A new S3 key has full access to the selected project. To limit its permissions, see [Assign permissions to an S3 key](../access-management/working-with-s3-keys.md#attach-s3-key).
{% endhint %}

For details, see [Working with S3 Keys](../access-management/working-with-s3-keys.md).
