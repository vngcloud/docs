---
description: "Call GreenNode MaaS from your VPC over the internal network through an Endpoint created on vNetwork."
---

# Private Endpoint

Call models from servers in your VPC without sending requests over the public internet, for systems whose security or compliance rules keep data off it. You create the Private Endpoint on **vNetwork** with the `maas-hcm` service; your API key, model IDs and request format stay the same.

## Prerequisites

* A VPC and Subnet in the HCM region.
* A MaaS API key with the model enabled.

## Create the Endpoint

1. Open [vNetwork → Endpoint](https://hcm-3-vnetwork.console.greennode.ai/endpoint/list) with the HCM region selected.
2. Choose **Create an Endpoint** and name the Endpoint.
3. Select a **Zone**. HCM-1C is open to all users; contact GreenNode to enable HCM-1A or HCM-1B.
4. In **Service Categories**, select **VNGEndpoint**.
5. In **Service Selection**, select **maas-hcm**.
6. Select the VPC and Subnet that will call MaaS.
7. Turn on **Enable Private DNS** if your VPC supports DNS, so you do not have to add host entries.
8. Check the price in **Summary**, then click **CREATE ENDPOINT**.

Each VPC can have only one Endpoint with **Enable Private DNS** turned on for each service. For every option, see [Create Endpoint](../../../vnetwork/endpoint/create-endpoint.md).

## Call MaaS through the Endpoint

Open the Endpoint detail page and note the **Endpoint URL** and **Endpoint IP**.

1. If your VPC does not support DNS or you did not turn on **Enable Private DNS**, add one line to `/etc/hosts` (Linux, macOS) or `C:\Windows\System32\drivers\etc\hosts` (Windows) on every machine that calls MaaS:

   ```
   <Endpoint IP>    <domain in the Endpoint URL>
   ```

2. Compare the **Endpoint URL** with the base URL `https://maas-llm-aiplatform-hcm.api.vngcloud.vn`. If the domain is the same, keep your application settings; if it differs, change the base URL to the Endpoint URL.
3. Send a test request from a machine in the VPC:

   ```bash
   curl https://<domain in the Endpoint URL>/v1/models \
     -H "Authorization: Bearer $GREENNODE_API_KEY"
   ```

{% hint style="info" %}
Call the domain name, not the Endpoint IP, so that the TLS certificate matches.
{% endhint %}

## Result

A response with the model list means machines in your VPC can reach MaaS. To confirm that requests go through the Endpoint, check that the domain resolves to the **Endpoint IP** (for example with `ping`, or `nslookup` when Private DNS is on).
