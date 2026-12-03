# Getting started with IDP

### Sign in

GreenNode IDP uses your GreenNode account; you do not need a separate account.

1. Go to [https://idp.console.greennode.ai/](https://idp.console.greennode.ai/)
2. The system redirects you to the GreenNode sign-in page.
3. Choose **Sign in with Root User Account** (account owner) or **Sign in with IAM User Account** (sub-account), enter your credentials and complete authentication.
4. After signing in, you land on the Dashboard.

***

### Steps to process your first document

**Step 1 — Enable AI models**

1. The top of the page shows your Current plan, Activated models (used / limit) and Status.
2. Search for a model by name or code, or filter by group, category (Structured, Semi-structured, Complex) or status.
3. Turn on the switch in the **Activate** column to enable a model.

**Step 2 — Create a Document type**

Go to **Documents & Models** → **Document types** → **In use** tab. The In use tab lists the document types your tenant is using (Name, Code, Status, Created time).

<figure><img src="../.gitbook/assets/document-types-in-use.jpg" alt=""><figcaption><p align="center"><em>Document types — In use</em></p></figcaption></figure>

1. Click **Create**. The window for choosing from the list of supported models opens.
2. Filter by Tags (Banking, Business, ID, Insurance, Popular) or search by keyword.
3. Click the matching model card → enter a **Name** and **Code** for the document type → **Submit**.

<figure><img src="../.gitbook/assets/choose-model.jpg" alt=""><figcaption><p align="center"><em>Choose a model to create a document type</em></p></figcaption></figure>

{% hint style="info" %}
Tip: The **+ New document template** button in the top-right corner of the window creates a [custom template](information-extraction-guide/define-a-custom-template.md).
{% endhint %}

**Step 3 — Create an API Key**

Go to the **Management** tab → **API Keys** tab.

An API Key is required: every function in the Extractor and every API call from your system needs an API Key to be selected or sent.

1. Click **Create**.
2. Fill in:
   * **Name** and **Description** (required).
   * **Webhook** (optional): the address that receives results, chosen from the webhooks you have declared.
   * **Status**: ACTIVE / INACTIVE.
   * **Expires at** (optional): must be in the future. Leave empty if the key should not expire.
   * **Permission scope** (optional).
3. Click **Submit**.

<figure><img src="../.gitbook/assets/create-api-key.jpg" alt=""><figcaption><p align="center"><em>Create an API Key</em></p></figcaption></figure>

The API Key list shows keys partially masked, with a copy button and a quick on/off switch.

<figure><img src="../.gitbook/assets/api-key-list.jpg" alt=""><figcaption><p align="center"><em>API Key list</em></p></figcaption></figure>

{% hint style="info" %}
API Key security: do not send keys by email or chat, and do not put them in public source code. If you suspect a key has leaked, turn off the old key and create a new one. When calling the API, send the key in the `API-KEY` header.
{% endhint %}

**Step 4 — Process your first document**

Go to the **Document processing** tab → **Extractor** → **Single document**.

1. Choose the API KEY you just created.
2. Choose the single document type you created in Step 2.
3. Choose Image or PDF, then drag and drop the file into the upload area (or click **Choose file**).
4. Click **Submit**. The system opens the result page of the request.

{% hint style="info" %}
Details: [Extract a single document](information-extraction-guide/extract-a-single-document.md) or [Extract a document set](information-extraction-guide/extract-a-document-set.md).
{% endhint %}
