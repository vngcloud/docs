# Auto-scale Quota

The Auto-scale Quota feature in vStorage allows you to set up automatic storage expansion based on your usage and needs. This guide will provide details on how to configure and manage this feature through the vStorage Portal.

To set up automatic growth for a project, you can:

1. Log in to [https://vstorage.console.greennode.ai](https://vstorage.console.greennode.ai/storage/list).
2. In the project that needs to set Auto-scale Quota, select the icon <img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fxle5SMO5J6MplFpJZC74%2Fimage.png?alt=media&#x26;token=e9cdb754-9a75-4868-90bf-67e670048eb5" alt="" data-size="line"> then select **Auto-scale** and continue to select **Configure Auto-scale** or select the icon <img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fs6DACNvZx3OSJhJDO654%2Fimage.png?alt=media&#x26;token=3164ca6e-fc29-4fd0-b88a-34a960d4cde0" alt="" data-size="line"> then select **Set Auto-scale**.
3. **At the Auto-scale** configuration screen , set up the necessary parameters for **Auto Scale** . Specifically:

* **Set Quota Unit:** you can choose 1 of 2 types of units including **GB** or **Percent**.
* **Set Quota Threshold or Quota Remain:** If you choose **Quota Unit** as **Percent** , here you will enter the percentage of usage threshold that when reached will trigger the quota increase. If you choose **Quota Unit** as **GB** , here you will enter the remaining quota that when reached will trigger the quota increase.
* **Set Quota Increment Level** : enter desired increment level in **GB** or **Percent**.

4. **Choose to receive email** notification when quota increase is successful if desired.
5. Enable **Auto-scale** at the icon <img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FjlLW0mG9Z7he3tym9yeH%2Fimage.png?alt=media&#x26;token=247a3e39-731f-4fdb-a2f4-08b6bf8bbf2d" alt="" data-size="line">. When this icon becomes <img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FVGMWqFlP5OOPvrycdMrg%2Fimage.png?alt=media&#x26;token=94d216a5-2e33-489e-884d-f837683920c6" alt="" data-size="line">it means you have successfully enabled **Auto-scale.**

{% hint style="info" %}
**Attention:**

* **The vStorage system will perform a 5-minute** auto-scaling check to automatically increase capacity based on the set threshold.
* The price is applied according to the **standard vStorage** price list , the feature only increases capacity without changing the Storage Class.
* Users need to ensure that they have **sufficient credit balance** for their account (prepaid) before performing Auto-scaling.
* If the capacity increase **fails** , the user will receive an email notification. After two consecutive auto-scaling failures, our system will stop sending email notifications to you. You need to proactively access vStorage to manually resize the project according to the instructions above.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/Screenshot from 2026-05-04 15-49-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../../.gitbook/assets/Screenshot from 2026-05-04 15-49-10.png" alt=""><figcaption></figcaption></figure>
