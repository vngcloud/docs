# Stop POC

Before learning how to Stop POC for your resources on VKS, you should clearly understand the concepts and actions you can take on POC resources. For more details, refer [here](https://docs.vngcloud.vn/vng-cloud-document/v/vn/quan-ly-hoa-don-chi-phi-and-tai-nguyen-tren-vng-cloud/trai-nghiem-billing-and-kenh-thanh-toan/ve-billing-and-payment/quan-ly-vong-doi-tai-nguyen/tai-nguyen-poc) .

**Before your POC wallet for Cluster expires, you have two main options:**

* Delete this POC Cluster and recreate another normal Cluster.
* Perform Stop POC to renew the POC Cluster into a normal Cluster.

**To continue using the resource that just stopped POC as a normal resource (for the purpose of keeping the configuration intact), the user can do:**

**Step 1:** Access [VKS Portal](https://vks.console.greennode.ai/k8s-cluster) , select the Cluster where you want to Stop POC.

**Step 2:** Select the **Stop POC** button on the top right corner of the screen.

**Step 3:** At this time, the screen displays a list of all Servers and Volumes in the Cluster ( **including the Boot Volume and PVC that you attached to the node in your Cluster)** that have POC status. You can check the information then select **Stop POC**

**Step 4** : Proceed to pay for resources with real money, you can select **the desired usage cycle, turn on and off Auto-renew, enter Coupon** if available and select **Continue** to make Resource Payment

**Step 5** : Make payment using credit balance or other forms of payment if available.

**To ensure VKS works correctly, Stop POC implementation needs to be performed on VKS Portal instead of doing it individually on each resource server or volume on vServer Portal.** If you have previously performed an individual POC stop for each resource on vServer Portal, you still **need to perform a POC Stop** for the Cluster at VKS Portal. At this time, the screen will display as follows. Please press **Stop** to turn off the POC option for your Cluster.

{% hint style="info" %}
**Attention:**

* After stopping POC on VKS, the "Stop POC" button will continue to display if there are still resources that have not been Stop POC after doing so on VKS Portal. You can continue to select and execute Stop POC until all resources are converted to real resources.
* Currently, VKS only applies payment by POC for Server and Volume and has not yet applied payment for Load Balancer and Snapshot by POC. Therefore, you do not need to perform Stop POC for these two resource types Load Balancer and Snapshot.c
{% endhint %}
