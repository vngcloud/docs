# Pfsense as a NAT Gateway

Use the instructions below to work with Private Node groups through Pfsense

### Prerequisites <a href="#dieu-kien-can" id="dieu-kien-can"></a>

To be able to use Pfsense as NAT Gateway for Cluster on VKS system, you need:

* A **Pfsense server (VM)** is initialized on the **vMarketPlace** system according to the instructions below with the following configuration:

| Item                | Configuration |
| ------------------- | ------------- |
| Flavor              | 2x4           |
| Volume              | 80 GB         |
| VPC                 | 10.3.0.0/16   |
| Network Interface 1 | 10.3.0.3      |

***

### Initialize Pfsense <a href="#khoi-tao-pfsense" id="khoi-tao-pfsense"></a>

**Step 1:** Visit [https://marketplace.console.greennode.ai/](https://marketplace.console.greennode.ai/)

**Step 2:** At the main screen, search for **Pfsense , at Pfsense** service , select **Launch** .

**Step 3:** Now, you need to configure **Pfsense.** Specifically, you can select the desired **Volume, IOPS, Network, Security Group . You need to choose the same VPC and Subnet as the VPC and Subnet you choose to use for your Cluster.** In addition, you also need to select an existing Server Group or select **Dedicated SOFT ANTI AFFINITY group** so we can automatically create a new server group.

**Step 4:** Proceed to pay like normal resources on GreenNode.

***

### Configure parameters for Pfsense <a href="#toc165621058" id="toc165621058"></a>

**Step 1:** After initializing Pfsense from vMarketPlace according to the instructions above, you can access the vServer interface here [to](https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server) check whether the server running Pfsense has been initialized. **Next, open the Any rule on the Security Group for the Pfsense server you just created. Opening the Any rule on the Security Group will allow all traffic to the Pfsense server.**

**Step 2: After the server running Pfsense is successfully initialized** . To access the Pfsense GUI, you need to use the IP address of the External Interface to log in with the default Username and password **admin/pfsense.**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FbbVNJkzv3hhZ6C9034WR%2Fp1.png?alt=media&#x26;token=d667ab22-d617-46d4-a99f-cbc85ff3dd69" alt=""><figcaption></figcaption></figure>

* To get this IP information, go to **the Network Interface** section of **Pfsense** to view the information

**Step 3** : Open **the rule** on **the firewall**

* Proceed to **Add rule**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FCntDihHTlHJilLIJAJK6%2Fimage.png?alt=media&#x26;token=906ef5b8-5e6d-4ba3-b32f-43ff133d9899" alt=""><figcaption></figcaption></figure>

* You can open the rule as below to access the GUI using **External Interface** .

**Attention:**

* You should limit the IP Range allowed to connect to the Pfsense GUI to limit users allowed to access the Pfsense GUI.

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F1Zeen4sOULEmrHjwrcrQ%2Fimage.png?alt=media&#x26;token=bb00138f-ac91-47ae-ac27-67142b1b9145" alt=""><figcaption></figcaption></figure>

* Select **Save**
* Then select **Apply changes**

**Step 4** : Proceed with **General Setup** , please do as below

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FsaXi7UMyCgCl4j8d797O%2Fimage.png?alt=media&#x26;token=1c37e049-40f5-4242-8098-e147eebb3945" alt=""><figcaption></figcaption></figure>

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FMBP0zsOGXfCRysPZpQ59%2Fimage.png?alt=media&#x26;token=639d2870-32b3-4d14-88fc-c35641f8c6e3" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (244).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F0gDLcWa36cpUJo2iSnyG%2Fimage.png?alt=media&#x26;token=5eadf23d-e50a-4b63-8465-fa0edd6b11e6" alt=""><figcaption></figcaption></figure>

* Configure **WAN Interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FhZ0X19fth88XDhHUJ56A%2Fimage.png?alt=media&#x26;token=bf32c3c6-38c3-452f-8623-97be9b77f0b0" alt=""><figcaption></figcaption></figure>

* Change **password** in **GUI**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FaUrrBKufnvXEyJhoWiOV%2Fimage.png?alt=media&#x26;token=268706ad-69f9-40bb-a9aa-338c698fb3eb" alt=""><figcaption></figcaption></figure>

* Proceed **to reload**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FvTTcLpMz1cNYT31EBezk%2Fimage.png?alt=media&#x26;token=f0e49146-14b8-41fc-aa7a-2bf9813182b8" alt=""><figcaption></figcaption></figure>

* **General Setup** completed

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FszmG5h1aYsKtVP9fpje2%2Fimage.png?alt=media&#x26;token=8d133fed-5d7d-4849-8cba-52baa20242c6" alt=""><figcaption></figcaption></figure>

**Step 5:** Configure **LAN Interface**

* Go to **Interfaces** -> **Assignments** to add **a LAN Interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FYLVRkwlX48bQdWV62Gvy%2Fimage.png?alt=media&#x26;token=ed8aa676-be31-41ca-9461-09f67e9068cf" alt=""><figcaption></figcaption></figure>

* Click **Add**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FR59LdFDHFMWepP3ngkNV%2Fimage.png?alt=media&#x26;token=08a8c52d-6b10-4efa-a635-8797ce2908dd" alt=""><figcaption></figcaption></figure>

* Then click **Save**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FD5NYmMS03fnTrthP2XVq%2Fimage.png?alt=media&#x26;token=75e3890c-8af9-4ca4-af18-bc4999975a97" alt=""><figcaption></figcaption></figure>

* Go to **Interfaces** -> **Assignments** to **enable LAN Interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FpRJKN10OrBMO411xPBEI%2Fimage.png?alt=media&#x26;token=4fa1f5e8-78e7-4dea-80fb-6f3ec9fd3b5e" alt=""><figcaption></figcaption></figure>

* You make the configuration as below

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FN5ZWCkDRUFv5jOkhEP9j%2Fimage.png?alt=media&#x26;token=654937a0-bf5b-4ed2-9c2a-c64c8655f5cf" alt=""><figcaption></figcaption></figure>

* Configure **IP** for **LAN**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F94s15OONsfcvojKMUlX9%2Fimage.png?alt=media&#x26;token=dbbbdc7d-b0f3-4441-aefa-4337f3a1befe" alt=""><figcaption></figcaption></figure>

* Then proceed to **Add a new gateway:** enter **Gateway for LAN Interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FVjKTmeyShyeMWcXsTGbf%2Fimage.png?alt=media&#x26;token=061efbf8-6e92-435f-b922-b8cc6f4f040c" alt=""><figcaption></figcaption></figure>

* To get this IP information, go to the **Network Interface** section of the Pfsense server to view the information

* Proceed to **Save** again

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F6PB2z5gv559YWtNQ3KvI%2Fimage.png?alt=media&#x26;token=c6f9ddf0-b3de-4a0e-b522-ce35334f682c" alt=""><figcaption></figcaption></figure>

**Step 6** : Review configuration information

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fz3pi4Ek7jgPlfUjitqCW%2Fimage.png?alt=media&#x26;token=4fffa2b4-ee5b-4a7b-aaaa-b183d2b8215b" alt=""><figcaption></figcaption></figure>

**Step 7 : Open the Internet** outbound rule for **the LAN interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FmbtufOcDh1nLJHVc52QM%2Fimage.png?alt=media&#x26;token=083b87c2-9c71-425a-b5c6-b8fb9a5f9195" alt=""><figcaption></figcaption></figure>

* At source, select the **IP** range that is allowed to go out to **the Internet**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FuL4w0EAYoLRN2PqZKuy4%2Fimage.png?alt=media&#x26;token=78cb6cee-099d-4558-a267-8acf9d9a4b07" alt=""><figcaption></figcaption></figure>

**Step 8:** Configure **NAT** so that **vServers** can go out to **the Internet**

* Go to **Firewall** -> **NAT**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FK4bMcpQ0AVn326TwaeWZ%2Fimage.png?alt=media&#x26;token=42265735-5805-492d-a0ec-df7bb395103b" alt=""><figcaption></figcaption></figure>

* Select **NAT** mode then proceed to configure **NAT**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fpl6UBUNx7LhQ2s14CxgM%2Fimage.png?alt=media&#x26;token=521208a2-eee2-41a4-9cf4-62dd34903bc1" alt=""><figcaption></figcaption></figure>

* Click **Add** to add **the rule**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FH0suT2MbGSjBtb2sPrzk%2Fimage.png?alt=media&#x26;token=eeab42e3-cdcd-4fbb-ab37-e031847be2ec" alt=""><figcaption></figcaption></figure>

* Select **source** , **destination NAT**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FLi2mKDVOQ0kcqf0HBFh8%2Fimage.png?alt=media&#x26;token=8ed841eb-e1c5-439c-a0d1-30932ccbfe77" alt=""><figcaption></figcaption></figure>

***

### Initialize Route Table <a href="#khoitaomotpublicclustervoiprivatenodegroup-khoitaoroutetable" id="khoitaomotpublicclustervoiprivatenodegroup-khoitaoroutetable"></a>

After Pfsense is successfully initialized and configured, you need to create a Route table to connect to different networks. Specifically, follow these steps to create a Route table:

**Step 1:** Visit [https://hcm-3.console.greennode.ai/vserver/network/route-table](https://hcm-3.console.greennode.ai/vserver/network/route-table)

**Step 2:** In the navigation menu bar, select **Network Tab/ Route table.**

**Step 3:** Select **Create Route table.**

**Step 4:** Enter a descriptive name for the Route table. Route table names can include letters (az, AZ, 0-9, '\_', '-'). The input data length is between 5 and 50. It must not include leading or trailing spaces.

**Step 5:** Select **VPC** for your Route table. If you do not have a VPC, you need to create a new VPC according to the instructions on [the VPC Page](https://docs.vngcloud.vn/pages/viewpage.action?pageId=49648039) . **The VPC used to set up the Route table must be the VPC selected for your Pfsense and Cluster.**

**Step 6** : Select **Create** to create a new Route table.

**Step 7:** On the newly created Route table, select **Edit Routes.**

**Step 8:** In the add new **Route** section , enter the following information:

* For Destination, enter **Destination CIDR as 0.0.0.0/0**
* For Target, enter **Target CIDR as the Pfsense Network Interface 2 IP address.**

***

### **Checking connection** <a href="#kiem-tra-ket-noi" id="kiem-tra-ket-noi"></a>

Proceed to ping google.com or 8.8.8.8 to check

* Before **Enable NAT** the server could not access the internet

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fz64tUO9hdPhoJyFGCp1Q%2Fimage.png?alt=media&#x26;token=b3c240e6-b46a-4f2c-a27a-a401cce52aa0" alt=""><figcaption></figcaption></figure>

* After **configuring NAT,** ping 8.8.8.8 to check

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FqYJBLX69Fu0jdwJPoQX7%2Fimage.png?alt=media&#x26;token=e082cc4a-e9ac-40ee-8707-e64dceb7c706" alt=""><figcaption></figcaption></figure>
