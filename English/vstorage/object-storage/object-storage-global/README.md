# Object storage (Global)

GreenNode introduces the **Global Region** for vStorage, built on our latest-generation storage platform with a multi-zone architecture. The standout features of this region include:

* **Multi-zone architecture with smart routing**: You use one single endpoint. GeoDNS automatically routes requests to the nearest zone, and data is replicated across zones.
* **Superior performance**: The platform is powered by Ceph Tentacle (v20) and handles workloads with many small objects and high concurrency more efficiently.
* **Enhanced security**: The Global Region supports SSE-S3 and SSE-C encryption, and [temporary credentials](access-management/temporary-credentials.md) limited to one object prefix.
* **Flexible packages**: We offer a variety of storage packages such as Gold and Instant Archive to suit your workloads.

Get started with vStorage in the Global Region by following [these instructions](getting-started-with-object-storage/README.md).

{% hint style="info" %}
Some screenshots in this section were taken in other vStorage regions. The Global Region may look slightly different; follow the written steps when they differ.
{% endhint %}

***

## **Region information** <a href="#farm" id="farm"></a>

<table data-full-width="true"><thead><tr><th>Region</th><th>Region ID</th><th>vStorage endpoint</th><th>Description</th></tr></thead><tbody><tr><td>Global</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9000</td><td>https://VSTORAGE_GLOBAL_ENDPOINT</td><td>Multi-zone region with one single endpoint for all zones.</td></tr></tbody></table>

{% hint style="info" %}
`VSTORAGE_GLOBAL_ENDPOINT` in this documentation stands for the S3 endpoint of the Global Region. Replace it with the `host_base` value shown in the **Connection information** tab of your project on vStorage Portal.
{% endhint %}

***

## **Zone** <a href="#zone" id="zone"></a>

A zone is a separate storage location within the Global Region. You choose a zone when you [create a project](getting-started-with-object-storage/step-1-create-a-project.md); it becomes the **primary zone** of that project's buckets. You always connect through the same endpoint, whichever zone you choose.

You can see the zone of each project in the project list, and the **Primary zone** of a bucket on the bucket details page. To get the list of zones through API, see [API Developers](api-developers.md#zones).

***

## Differences from the HAN02 and HCM04 regions <a href="#differences" id="differences"></a>

<table data-full-width="true"><thead><tr><th>Feature</th><th>Global</th><th>HAN02 / HCM04</th></tr></thead><tbody><tr><td>Zone selection when creating a project</td><td>Yes</td><td>No</td></tr><tr><td>Temporary credentials (STS)</td><td>Yes</td><td>No</td></tr><tr><td>Creating S3 keys and assigning their permissions</td><td>On vIAM</td><td>On vStorage Portal</td></tr><tr><td>Bucket Policy for IAM User Accounts and Service Accounts</td><td>No, use IAM Policy</td><td>Yes</td></tr><tr><td>Event notification</td><td>No</td><td>Yes</td></tr></tbody></table>

***

## Resource quota

See [Resource quota](resource-quota.md).

***

## **Storage class** <a href="#storage-class" id="storage-class"></a>

<table data-full-width="true"><thead><tr><th>Storage class</th><th>Designed for</th></tr></thead><tbody><tr><td>Gold</td><td>Frequently accessed data that requires low latency and high throughput.</td></tr><tr><td>Instant Archive</td><td>Long-term data that still needs to be retrieved in milliseconds.</td></tr></tbody></table>
