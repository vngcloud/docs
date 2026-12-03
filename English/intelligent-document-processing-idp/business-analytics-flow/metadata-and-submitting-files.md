# Metadata and submitting files

## Metadata: structure and how to fill it in

Metadata is **a JSON object** sent with a file when it is submitted to the workflow, and passed **unchanged** to the Business analytics step. Metadata is **not** used by the File summary step and **not** used by the lookup API script.

### Default template

When you open **Upload file** from a workflow that has Business analytics enabled, the Metadata tab is pre-filled with:

```json
{
  "insured_person": {
    "contract_number": null,
    "package_code": "",
    "effective_date": null,
    "package_name": ""
  },
  "benefits": null
}
```

### Fields

`insured_person` — the insured person:

| Field             | Required?   | Meaning and how to fill it in                                                                                                                                                                                           |
| ----------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| contract\_number  | Recommended | Contract number. Must match the number of an INDEXED Contract document in the workflow (see the Contract no. column or View document). If null, AI reads the number from the claim form.                                |
| package\_code     | Recommended | Benefit package code. Enter the exact package card name from the contract's Benefits & limits list (for example N1). Matching ignores case.                                                                             |
| package\_name     | Optional    | Package name. When package\_code does not match, AI uses this name to guess the package. If it cannot guess, AI uses the first package and adds a warning.                                                              |
| effective\_date   | Recommended | The date this person joined the insurance, in dd/mm/yyyy format (or yyyyMMdd). Used to compute waiting periods. If null, the contract's effective date is used.                                                         |
| contract\_history | Optional    | Array of contract history (each element has effective\_date). AI takes the earliest effective date as the enrollment date, so people who renew continuously do not have to wait again. Place it inside insured\_person. |

`benefits` — remaining limits from the core system (optional):

| Field                               | Meaning                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| benefit\_code                       | Benefit code in the core system                                                      |
| benefit\_name                       | Benefit name (helps AI match it with the benefit in the contract)                    |
| annual\_amount\_limit               | Annual amount limit                                                                  |
| remaining\_annual\_amount\_limit    | Remaining annual amount limit — AI uses this number and does not subtract on its own |
| daily\_occurrence\_limit            | Maximum occurrences per day (0 = unlimited)                                          |
| remaining\_daily\_occurrence\_limit | Remaining occurrences                                                                |
| copayment\_rate, waiting\_period    | Copayment rate, waiting period                                                       |

Leave `benefits` as `null` when there is no data: AI treats the used limits as **unknown** and applies the full limits from the contract.

{% hint style="info" %}
**Info:** Keys other than those listed above are ignored and do not cause errors.
{% endhint %}

### Examples

**Minimal** — only specifies the contract and package:

```json
{
  "insured_person": {
    "contract_number": "P-26/ABC/XYZ/0001/000001",
    "package_code": "N1",
    "effective_date": "01/01/2026",
    "package_name": "Package N1"
  },
  "benefits": null
}
```

**Full** — with contract history and remaining limits (sample data):

```json
{
  "insured_person": {
    "contract_number": "P-26/ABC/XYZ/0001/000001",
    "package_code": "N1",
    "package_name": "Package N1",
    "effective_date": "01/01/2026",
    "contract_history": [
      {
        "contract_number": "P-25/ABC/XYZ/0001/000001",
        "effective_date": "01/01/2025"
      }
    ]
  },
  "benefits": [
    {
      "benefit_code": "69.0202.0000",
      "benefit_name": "Outpatient treatment",
      "annual_amount_limit": 20000000,
      "remaining_annual_amount_limit": 18500000,
      "daily_occurrence_limit": 1,
      "remaining_daily_occurrence_limit": 1,
      "copayment_rate": 20,
      "waiting_period": 30
    }
  ]
}
```

### Check before submitting

* `contract_number` matches the number of an **INDEXED** Contract document in **this same workflow**
* `package_code` matches a package card name in that contract's Benefits & limits list
* `effective_date` is in `dd/mm/yyyy` format
* The JSON is valid and its root is an **object** (not an array)
* The active workflow version has the **lookup API turned off** (if you want AI to use the metadata)

## Submit files with metadata to a workflow

| Method                           | Metadata field?             | Notes                                 |
| -------------------------------- | --------------------------- | ------------------------------------- |
| Request management → Upload file | Yes — separate Metadata tab | Recommended for testing on the tool   |
| Extractor → Workflow             | Via the Extra params field  | Wrap the metadata in a "metadata" key |
| API POST /api/v2/ingest          | Yes — metadata field        | For integrated systems                |
| Workflow Test stage              | No                          | Metadata cannot be entered            |
| S3 / Email data sources          | No                          | Metadata is not sent                  |

### Request management → Upload file (recommended)

1. Go to **Workflow**, click **⋮** on the workflow you want → **Request management**. (Open it from the right workflow so the Metadata tab is pre-filled with the default template.)
2. Click **Upload file**.
3. Choose **API Keys**, choose the file type (**Image / PDF / PDF + Image / ZIP**) and drag and drop the document set.
4. Open **Additional data (Optional)**. It has 2 tabs:
   * **Extra params** — additional data used by rule validation scripts; leave empty if not used.
   * **Metadata** — data for the Business analytics step.

<figure><img src="../../.gitbook/assets/ba-11.jpg" alt=""><figcaption><p>Additional data — Extra params tab</p></figcaption></figure>

5. Choose the **Metadata** tab and fill it in as described in **Metadata: structure and how to fill it in** in **JSON** mode…

<figure><img src="../../.gitbook/assets/ba-12.jpg" alt=""><figcaption><p>Metadata tab — JSON mode</p></figcaption></figure>

…or switch to **Key–Value** to fill in each field: choose the type (Object, String, Number, Null…), **Add field**, **Add object**.

<figure><img src="../../.gitbook/assets/ba-13.jpg" alt=""><figcaption><p>Metadata tab — Key–Value mode</p></figcaption></figure>

6. The section header shows **Metadata · N fields**. If the JSON is invalid, the label changes to **Additional data has errors** and the upload button is locked. Common errors: invalid JSON format, JSON root must be an object.
7. Click **Upload file**. The system immediately opens the request detail page so you can follow it.

{% hint style="warning" %}
**Note:** Metadata **cannot be edited after it has been sent**. To change the metadata, submit the file again.
{% endhint %}

### Extractor → Workflow

**Path:** Extractor → **Workflow** → choose the API KEY and Workflow → upload the file → **Extra params (Optional)** field.

This field has no separate Metadata tab. Wrap the metadata in a `"metadata"` key:

```json
{
  "metadata": {
    "insured_person": {
      "contract_number": "P-26/ABC/XYZ/0001/000001",
      "package_code": "N1",
      "effective_date": "01/01/2026"
    },
    "benefits": null
  }
}
```

<figure><img src="../../.gitbook/assets/ba-14.jpg" alt=""><figcaption><p>Extractor — Extra params field</p></figcaption></figure>

### Via API

Send `multipart/form-data` to `POST /api/v2/ingest` with the `API-KEY` header:

| Form field     | Meaning                                                                          |
| -------------- | -------------------------------------------------------------------------------- |
| workflow\_code | Workflow code (WF…)                                                              |
| file\_type     | IMAGE, PDF, MIXED or ZIP                                                         |
| file           | File of the document set (repeat for several files)                              |
| metadata       | JSON object string as described in **Metadata: structure and how to fill it in** |
| extra\_params  | (Optional) JSON string for validation scripts                                    |

```bash
curl -X POST "https://<IDP-address>/api/v2/ingest" \
  -H "API-KEY: $IDP_API_KEY" \
  -F "workflow_code=WF00000025" \
  -F "file_type=PDF" \
  -F "file=@claim_file.pdf" \
  --form-string 'metadata={"insured_person":{"contract_number":"P-26/ABC/XYZ/0001/000001","package_code":"N1","effective_date":"01/01/2026"},"benefits":null}'
```

{% hint style="warning" %}
**Note:** Via API, **invalid** metadata (invalid JSON, an array, or an empty object) is **ignored without an error**. Check the JSON before sending.
{% endhint %}
