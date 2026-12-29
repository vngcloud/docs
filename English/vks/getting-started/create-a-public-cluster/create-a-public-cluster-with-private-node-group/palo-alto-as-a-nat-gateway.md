# Palo Alto as a NAT Gateway

Use the instructions below to work with a Private Node group through Palo Alto.

### Prerequisites <a href="#dieu-kien-can" id="dieu-kien-can"></a>

To be able to use Palo Alto as NAT Gateway for Cluster on VKS system, you need:

* A **Windows server (VM)** has been initialized on the **vServer** system with the following configuration:

| Item                | Configuration |
| ------------------- | ------------- |
| Flavor              | 2x4           |
| Volume              | 20GB          |
| VPC                 | 10.76.0.0/16  |
| Subnet              | 10.76.0.4/24  |
| Network Interface 1 | 10.76.0.3     |

* A **Palo Alto server (VM)** is initialized on the **vMarketPlace** system according to the instructions below with the following configuration:

| Item                | Configuration |
| ------------------- | ------------- |
| Flavor              | 2x8           |
| Volume              | 60GB          |
| VPC                 | 10.76.0.0/16  |
| Network Interface 1 | 10.76.255.4   |
| Network Interface 2 | 10.76.0.4     |

### Initialize Palo Alto <a href="#toc165621057" id="toc165621057"></a>

**Step 1:** Visit [https://marketplace.console.greennode.ai/](https://marketplace.console.greennode.ai/)

**Step 2:** At the main screen, search for **Palo Alto , at Palo Alto** services , select **Launch** .

**Step 3:** Now, you need to configure **Palo Alto.** Specifically, you can select the desired **Volume, IOPS, Network, Security Group . You need to choose the same VPC and Subnet as the VPC and Subnet you choose to use for your Cluster.** In addition, you also need to select an existing Server Group or select **Dedicated SOFT ANTI AFFINITY group** so we can automatically create a new server group.

**Step 4:** Proceed to pay like normal resources on GreenNode.

***

### Configure parameters for Palo Alto <a href="#toc165621058" id="toc165621058"></a>

**Step 1:** After initializing Palo Alto from vMarketPlace according to the instructions above, you can access the vServer interface here [to](https://hcm-3.console.greennode.ai/vserver/v-server/cloud-server) check if the server running Palo Alto has been initialized. **Next, open the Any rule on the Security Group for the Palo Alto server you just created. Opening the Any rule on the Security Group will allow all traffic to the Palo Alto server.**

**Step 2: After the server running Palo Alto is successfully initialized** . To access the Palo Alto GUI you need a vServer running Windows. Then you access it using IP Internal Interface with the default login name and password: **admin/admin**

Note: Go to the Network section of vServer Windows to access the Palo Alto GUI. You need to create the same VPC and use a different subnet than the subnet with priority 1 when initializing Palo Alto

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FfTVtgpMAHJkTjDwWbvcS%2F3.png?alt=media" alt=""><figcaption></figcaption></figure>

**Step 3** : After logging in, you need to change your password for the first time. Please enter a new password according to your wishes.

**Step 4:** You need to create 1 Zone Inside and 1 Zone Outside according to the instructions below:

* Select **Add pen**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fsxq4KiD45CiFnLvgvT97%2F4.png?alt=media" alt=""><figcaption></figcaption></figure>

* Name **the Zone** : **Inside** then select **OK**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fij66Mg6hfFyQgW8NUYMz%2F5.png?alt=media" alt=""><figcaption></figcaption></figure>

* Do the same for **Zone Outside**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FmT4jxTevbstzFMq2cSH4%2F6.png?alt=media" alt=""><figcaption></figcaption></figure>

**Step 5** : Configure **External Interface**

* Interface Type: **Layer 3**
* Virtual Router: **default**
* Security Zone: **Outside**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fl5BvtPhJ4aj6rKsqXgav%2F7.png?alt=media" alt=""><figcaption></figcaption></figure>

* Switch to **IPv4 Tab** and select **Add** to enter **Static IP** for **External Interface**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FmwD1RHw4lPsQaEmYKnVU%2F8.png?alt=media" alt=""><figcaption></figcaption></figure>

* To get this IP information, go to **Palo Alto** 's **Network Interface** section to view the information

* Switch to the **Advanced** tab , in the **MTU** section you need to set it to **1400**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F0gt8OgqCeBCYCiWAm8AZ%2F10.png?alt=media" alt=""><figcaption></figcaption></figure>

**Step 6:** Perform similar configuration for **Internal Interfaces**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fd7wHzLfZrljuSwLYpnpd%2F11.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **IPv4 tab:** you proceed to set up **Static IP**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FpfcMwq9l6fvqTA2lUDg4%2F12.png?alt=media" alt=""><figcaption></figcaption></figure>

* Switch to the **Advanced** tab , in the **MTU** section , set it to 1400

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FXAw0reWRA2mDWUp9WZ9a%2F13.png?alt=media" alt=""><figcaption></figcaption></figure>

**Step 7:** Create **static route**

* Go to **Network** -> **Virtual Routers** -> Select **default** -> Switch to **Static Routes**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FA2aQgd5pd9pZ3JWhJNwP%2F14.png?alt=media" alt=""><figcaption></figcaption></figure>

* Create a **route** as shown below

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FvsC8tROTQ0mky8obky6b%2F15.png?alt=media" alt=""><figcaption></figcaption></figure>

**Step 8:** Create **Security Policy Rule**

* Go to **Policies** -> **Security** -> **Add**
* On the **General** tab , you need to name the rule

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FpP5eixJyZZX8E3Yuy27v%2F16.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **Source** tab , set information such as **Source Zone** , **Source Address** , **Source User, Source Device**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F3lYCwAmMy1TITH5QHtes%2F17.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **Destination** tab , set information such as **Destination Zone, Destination Address, Destination Device**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2Fp97uUTeexfwVJTpg5fVf%2F18.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **Application** tab , set information such as **Application, Depend On**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FVgqawaODEexO0NIST1Jo%2F19.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **Service/URL Category** tab , set information such as **Service, URL Category**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FjbBinxnlUQBJi1CXOnGI%2F20.png?alt=media" alt=""><figcaption></figcaption></figure>

* At the **Actions** tab , set information such as **Action, Log, Profile, Other Settings**

**Step 9** : Create **a NAT rule** so that VMs can go out to the Internet

* Go to **Policies** -> **NAT** -> **Add**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FTHEB8RlsXB5l68dXBjeb%2F1.png?alt=media&#x26;token=8b48e79d-32ba-4020-94ca-759a10058400" alt=""><figcaption></figcaption></figure>

* On the **General** tab , name **the NAT rule**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F7l4Ou8TlDHWIGRvSdXiY%2F2.png?alt=media&#x26;token=2cdc3921-6586-47c4-ba77-7d8f44dee23c" alt=""><figcaption></figcaption></figure>

* At the **Original Packet** tab, select **Source Zone, Destination Zone, Destination Interface, Service, Source Address, Destination Address**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FjRLcya4QZ1uIpMlp6ct6%2F3.png?alt=media&#x26;token=b7676618-4884-48b5-9543-9d8e50200cc1" alt=""><figcaption></figcaption></figure>

* Create the **Translated Packet** tab and perform configuration as shown below

Note: Need to change **the IP Address to the Static IP** address that you configured in step 6

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F6HxruDAG2Dl9ewMJyH7I%2F4.png?alt=media&#x26;token=4505b24f-84d4-4a05-85d8-87a429251401" alt=""><figcaption></figcaption></figure>

**Step 10** : Proceed **to Commit**

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2FfnOw3psNPa0oobJ7jCqo%2F5.png?alt=media&#x26;token=a2137701-c8d7-4049-a548-23ce1acad88f" alt=""><figcaption></figcaption></figure>

***

### Initialize Route Table <a href="#khoitaomotpublicclustervoiprivatenodegroup-khoitaoroutetable" id="khoitaomotpublicclustervoiprivatenodegroup-khoitaoroutetable"></a>

After Palo Alto is successfully initialized and configured, you need to create a Route table to connect to different networks. Specifically, follow these steps to create a Route table:

**Step 1:** Visit [https://hcm-3.console.greennode.ai/vserver/network/route-table](https://hcm-3.console.greennode.ai/vserver/network/route-table)

**Step 2:** In the navigation menu bar, select **Network Tab/ Route table.**

**Step 3:** Select **Create Route table.**

**Step 4:** Enter a descriptive name for the Route table. Route table names can include letters (az, AZ, 0-9, '\_', '-'). The input data length is between 5 and 50. It must not include leading or trailing spaces.

**Step 5:** Select **VPC** for your Route table. If you do not have a VPC, you need to create a new VPC according to the instructions on [the VPC Page](https://docs.vngcloud.vn/pages/viewpage.action?pageId=49648039) . **The VPC used to set up the Route table must be the VPC selected for your Palo Alto and Cluster.**

**Step 6** : Select **Create** to create a new Route table.

**Step 7:** On the newly created Route table, select **Edit Routes.**

**Step 8:** In the add new **Route** section , enter the following information:

* For Destination, enter **Destination CIDR as 0.0.0.0/0**
* For Target, enter **Target CIDR as the Palo Alto Network Interface 2 IP address.**

***

### **Checking connection** <a href="#kiem-tra-ket-noi" id="kiem-tra-ket-noi"></a>

* Proceed to ping 8.8.8.8 or google.com

<figure><img src="https://3672463924-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FB0NrrrdJdpYOYzRkbWp5%2Fuploads%2F1L08GGz5kd3i8A4h6VK7%2F7.png?alt=media&#x26;token=d1959dff-38d1-49a8-a30b-718a1ec6ae77" alt=""><figcaption></figcaption></figure>
