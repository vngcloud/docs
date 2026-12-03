# Preparation and configuration

## Before you configure

| Item                          | Requirement                                                                                                                                                            |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AI models                     | The insurance document models you need are enabled (Claim form, VAT invoice, Prescription, Itemized bill, Discharge paper…)                                            |
| Workflow                      | A workflow in DRAFT status is available for editing (only drafts can be edited)                                                                                        |
| Contracts and insurance rules | The contract of each policyholder must be uploaded to the workflow and reach INDEXED; uploading the applicable insurance rules is recommended. PDF/DOCX/XLSX/TXT files |
| Insured person data           | One of the two: the lookup API of the insurance core system, or metadata sent with the file (see [Metadata and submitting files](metadata-and-submitting-files.md))    |
| API Key                       | To submit files from the UI or via API                                                                                                                                 |

{% hint style="warning" %}
**Note:** In the **Claim form** model, enable extraction of the **contract number**: it is the fallback source for finding the contract when there is no lookup API and no metadata.
{% endhint %}

## Configure the Business analytics stage

**Path:** Workflow → open the workflow (draft) → **Business analytics** stage

<figure><img src="../../.gitbook/assets/ba-02.jpg" alt=""><figcaption><p>Business analytics stage</p></figcaption></figure>

### Business type

| Option                                 | Effect                                                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| None                                   | Hides all the configuration below and turns off both AI features                                        |
| Health insurance claim (health\_claim) | Enables File summary and Business analytics; files are classified using the medical document flow (ICD) |

{% hint style="info" %}
**Info:** The business type is **fixed for each file at the time it is received**. Changing the business type does not affect files already submitted.
{% endhint %}

### AI features (BETA)

* **Insurance file summary** — turn on to get Insurance claim information in the file's Business analytics tab.
* **Business analytics** — turn on to run the check against contracts/rules. When off, the workflow skips the analysis step and does not show the Business analytics tab; the previous configuration is kept.

The two features are turned on and off independently.

### Business data lookup API (optional)

Use this when the company has an insurance core system that provides an API to look up **insured person information, benefits and remaining limits**. Turn on **Business data lookup API** and declare:

| Field                          | Meaning                                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------------------------- |
| Endpoint \*                    | API address (http/https)                                                                          |
| Method \*                      | Only POST is supported                                                                            |
| Authentication                 | No authentication / API Key / Bearer Token / Basic Auth / OAuth2 (Client Credentials or Password) |
| API key header / API key value | For the API Key type (default header x-api-key)                                                   |
| Timeout (ms)                   | 1,000 – 60,000 ms; leave empty to use 8,000 ms                                                    |

<figure><img src="../../.gitbook/assets/ba-03.jpg" alt=""><figcaption><p>Business data lookup API</p></figcaption></figure>

Open **Transform configuration and test run** to declare how the API is called:

1. **Sample documents** — a JSON array that simulates OCR'd documents (each element has `doc_type`, `values`…), used for test runs.
2. **Request transform script** — a `run(documents)` function (TypeScript) that receives the list of OCR'd documents and returns the **body sent to the API**. The sample script takes the full name, date of birth and citizen ID number from the claim form and the earliest visit date from the medical documents. The script runs for at most 3 seconds.
3. **Response normalization script** (optional, turned on with a switch) — receives `{ code, body }` and returns `{ is_success, error_message }` so you can decide when a call counts as failed (for example HTTP 200 but the body reports an error). When off: HTTP 200/201/202 means success.

<figure><img src="../../.gitbook/assets/ba-04.jpg" alt=""><figcaption><p>Sample documents and request transform script</p></figcaption></figure>

{% hint style="warning" %}
**Note:** The request transform script **receives only OCR data**, not the metadata sent with the file.
{% endhint %}

4. **Response mapping** — maps the API response to the **fixed standard English schema** that AI understands:
   * **Response root object**: the wrapping key to strip, for example `data`. Leave empty to use the whole response.
   * **3 source groups**: insured person object → `insured_person`; benefits array → `benefits[]`; enrollment history array → `contract_history[]`.
   * Each **leaf field**: enter the field name in the customer's response that corresponds to the standard field (for example `so_hd` → `insured_person.contract_number`). **Leave empty** if the response field has the same name as the standard field.
   * Field names may contain only letters, digits and underscores; they cannot start with a digit or be duplicated within a group.

<figure><img src="../../.gitbook/assets/ba-05.jpg" alt=""><figcaption><p>Response mapping</p></figcaption></figure>

5. **Test run** — transforms the sample documents, **makes a real call** to the customer's API and shows: HTTP status, time, the request/response script results and the **normalized response** (`insured_person`, `benefits`, `contract_history`). The customer's raw response is not shown.

<figure><img src="../../.gitbook/assets/ba-06.jpg" alt=""><figcaption><p>Test run button</p></figcaption></figure>

{% hint style="warning" %}
**Note:** If the lookup API is **on** and the real call fails or returns no insured person, the file moves to **Waiting for insured person information** and **AI does not analyze it yet** (see [Reading the analysis results](reading-the-analysis-results.md)). When the lookup API is on and returns data successfully, AI uses that data and **ignores the metadata**.
{% endhint %}

### Time limits

**Path:** **General information** stage → **Advanced configuration** (⚙ icon)

<figure><img src="../../.gitbook/assets/ba-07.jpg" alt=""><figcaption><p>Advanced configuration</p></figcaption></figure>

| Parameter                                   | Meaning for Business analytics                                                                                                                  |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Maximum days waiting for business analytics | How long to wait for AI to return a result, and how long a failed analysis step waits for someone to click Re-run. 0 = no limit; empty = 3 days |
| Maximum days                                | Deadline for processing the whole file, counted from when the workflow starts. When exceeded, the file is CANCELLED and no webhook is sent      |

{% hint style="success" %}
**Tip:** Set **Maximum days** higher than **Maximum days waiting for business analytics**; otherwise a file waiting for insured person information may be cancelled before it can be re-analyzed.
{% endhint %}

### Save and activate

1. Click **Save** after configuring.
2. Upload the policy documents ([Policy documents](policy-documents.md)) and wait until all of them reach **INDEXED**.
3. Click **Activate**. Files are only submitted to the **active version** of the workflow.

{% hint style="warning" %}
**Note:** You cannot change the workflow status while any policy document is still **QUEUED/INDEXING**.
{% endhint %}
