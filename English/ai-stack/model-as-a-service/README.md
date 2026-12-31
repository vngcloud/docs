---
description: >-
  AI Platform provides Model as a Service (MaaS), enabling developers and
  enterprises to easily integrate powerful AI models into their applications.
---

# Model as a Service (MaaS)

Access the [Models ](https://aiplatform.console.greennode.ai/models)section in AI Platform. Your balance is shown at the top in **credits** (`1 credit = 1 VND`).

* To use and enable any model, you need an API key. [See more details](../ai-platform/getting-started-with-ai-platform.md).

You can filter and sort models right on the Models page: **Context length**, **Hosting mode**, **API compatibility**, **Input modality**, **Provider**, plus **Sort by** and **Search models by name**. See [Models and Model detail pages](portal/models.md) for each filter, the model card and the detail page.

### Enable / Disable Models

1. Click the **Enable / disable models** button. Users must activate billing to enable models. For Prepaid users, quota must be added before enabling models, while Postpaid users can enable and use models immediately. Refer to [pricing details](pricing.md).\
   ![](<../../.gitbook/assets/image (390).png>)
2. Model Selection: A popup window will appear, allowing you to search and filter models by Provider, Status, or Type.
3. Enable/disable models individually or in bulk. You can also flip the switch on the right of a model card.
4. Save your changes.

<figure><img src="../../.gitbook/assets/image (391).png" alt=""><figcaption></figcaption></figure>

To start experimenting and comparing models before integration, you can use the [Playground](playground.md)

<figure><img src="../../.gitbook/assets/image (392).png" alt=""><figcaption></figcaption></figure>

### Experiment with AI Platform Playground

Before integrating into your application, explore model capabilities in the Playground:

* Compare different models based on latency, accuracy, and capabilities.
* Send test requests interactively and evaluate outputs.
* Fine-tune parameters to find the best model for your specific use case.

[**Build with AI Platform MaaS API**](maas-api.md)

After testing in the Playground, you can access models via AI Platform MaaS:

* Supports both synchronous requests and streaming for real-time applications.

### Call MaaS over a private network

If requests must not go over the public internet, create a [Private Endpoint](features/private-endpoint.md) on vNetwork for your VPC.

### Data Security and Privacy

* Data in transit is encrypted with **TLS 1.2 or later**.
* Prompts and outputs are processed in memory only, and are not stored or used by GreenNode to train models. See [Data, Privacy, and Security](data-privacy-and-security.md) for details.
