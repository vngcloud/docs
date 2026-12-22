# Enable Windows license for an existing instance

If you created a Windows instance without the GreenNode Windows License (for example with **Bring your own license (BYOL)**), you can enable the license later on the GreenNode Portal without recreating the instance. After the license is enabled, the instance is allowed to activate Windows through the GreenNode KMS service, and you activate Windows with a few PowerShell commands.

## Requirements

The **Enable license** action is available only when all of the following are true:

| Requirement | Details |
| --- | --- |
| Operating system | Windows, created from a GreenNode OS image that supports the license and is **still offered**. Older Windows versions that are no longer offered (for example Windows Server 2008), My Images and Marketplace images are not supported |
| Licence | The instance has no license yet: **OS Licence** on the instance detail page is **No** |
| Status | The instance is **Active** or **Stopped**, has no other task in progress and is not being migrated |
| Expiry | The instance has not expired |
| Floating IP | The instance has a **floating IP**. The license is activated through this floating IP |

{% hint style="info" %}
If the instance has no floating IP, associate one first. See [Floating IP](../vpc/floating-ip.md).
{% endhint %}

## Price

The **Enable Windows license** window shows the price on the right:

* **Current** / **After enabling**: the OS licence state and the licence price before and after enabling.
* **Original price**: the Windows licence price.
* **Total**: the monthly cost of the instance after enabling the license, including the instance type, boot volume, volume encryption (if any) and the license.

If enabling the license fails, the payment is refunded.

## Step 1. Enable the license

1.  Go to [https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server](https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server) and click the name of the Windows instance.

    <figure><img src="../../../../.gitbook/assets/vserver-license-01-server-list.png" alt=""><figcaption><p>Select the Windows instance</p></figcaption></figure>
2.  In **General information**, check that **OS Licence** is **No**.

    <figure><img src="../../../../.gitbook/assets/vserver-license-02-licence-no.png" alt=""><figcaption><p>The instance has no license yet</p></figcaption></figure>
3.  Click the **⋮** icon at the top right of the page and select **Enable license**.

    <figure><img src="../../../../.gitbook/assets/vserver-license-03-menu.png" alt=""><figcaption><p>Select Enable license</p></figcaption></figure>
4.  The **Enable Windows license** window opens. If the instance has more than one floating IP, select the floating IP used to activate the license. Check the price on the right, then click **ENABLE LICENSE** and complete the payment if you are asked to.

    <figure><img src="../../../../.gitbook/assets/vserver-license-04-popup.png" alt=""><figcaption><p>Check the price and click ENABLE LICENSE</p></figcaption></figure>
5.  The license is usually enabled within a few seconds. Open the instance detail page again: **OS Licence** is now **Yes**, with the **Check Windows activation** link next to it.

    <figure><img src="../../../../.gitbook/assets/vserver-license-05-licence-yes.png" alt=""><figcaption><p>The license is enabled</p></figcaption></figure>

{% hint style="warning" %}
If enabling the license fails, the Portal shows **Enabling license failed, payment refunded**. The instance keeps its previous state and you can try again.
{% endhint %}

## Step 2. Activate Windows

Click **Check Windows activation** on the instance detail page at any time to open the activation guide.

<figure><img src="../../../../.gitbook/assets/vserver-license-06-activation-guide.png" alt=""><figcaption><p>Windows activation guide</p></figcaption></figure>

1. Connect to the instance. See [Connecting a Windows Server by Remote Desktop (RDP)](connect-to-virtual-server/2.-remote-desktop-to-windows-server-hcm-03.md).
2.  Check whether Windows is activated: open **PowerShell** and run:

    ```powershell
    cscript //nologo C:\Windows\System32\slmgr.vbs /xpr
    ```

    If the message says **Volume activation will expire** or **permanently activated**, Windows is activated and you do not need to do anything. Windows renews its activation automatically.

    If the message says **Windows is in Notification mode**, Windows is not activated yet: continue with the next step.

    <figure><img src="../../../../.gitbook/assets/vserver-license-08-ps-not-activated.png" alt=""><figcaption><p>Windows is not activated yet</p></figcaption></figure>
3.  **Only if Windows is not activated**: open **PowerShell as Administrator** (for example from **Server Manager** > **Tools** > **Windows PowerShell**) and run the commands below. The first 3 commands sync the system time (required), the last 2 point Windows to the GreenNode KMS server and activate it.

    ```powershell
    w32tm /config /manualpeerlist:time.windows.com,0x8 /syncfromflags:manual /update
    Restart-Service w32time
    w32tm /resync /force
    cscript //nologo C:\Windows\System32\slmgr.vbs /skms kms.vngcloud.vn
    cscript //nologo C:\Windows\System32\slmgr.vbs /ato
    ```
4.  Wait for **Product activated successfully**, then run the command in step 2 again. The result **Volume activation will expire** followed by a date confirms that Windows is activated.

    <figure><img src="../../../../.gitbook/assets/vserver-license-09-ps-activated.png" alt=""><figcaption><p>Windows is activated</p></figcaption></figure>

## Notes

* The license is bound to the floating IP used when it was enabled. For a Windows instance using a GreenNode license, you cannot detach this floating IP from the instance, so that Windows can keep renewing its activation.
* The instance must be able to reach `kms.vngcloud.vn` on TCP port 1688 (the default KMS port) to activate and renew the activation. Do not block this connection in the Windows firewall or in the security group.

## FAQ

* **Q. I do not see Enable license in the menu.**\
  The action is shown only for Windows instances created from a supported Windows OS image that is still offered, and only when the instance has no license yet. It is disabled when the instance is not Active or Stopped, is being migrated, or is a Marketplace instance.
* **Q. The Enable Windows license window says "This server has no floating IP".**\
  The **ENABLE LICENSE** button is disabled until the instance has a floating IP. Associate a floating IP with the instance, then try again.

  <figure><img src="../../../../.gitbook/assets/vserver-license-07-no-floating-ip.png" alt=""><figcaption><p>The instance has no floating IP</p></figcaption></figure>
* **Q. My instance was created with the GreenNode Windows License. Do I need this guide?**\
  You do not need to enable the license, the instance already has it. If Windows on the instance is not activated, follow **Step 2. Activate Windows**.
* **Q. `slmgr.vbs /ato` returns an error.**\
  Check that the instance has a floating IP, that the system time is synced (run the 3 `w32tm` commands again) and that the connection to `kms.vngcloud.vn` on TCP port 1688 is not blocked. If the error persists, contact GreenNode support with the error message.
