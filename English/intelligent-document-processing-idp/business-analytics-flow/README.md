# Business analytics flow

## What is Business analytics

Business analytics is an AI stage that runs after a file has gone through OCR and rule validation. For the **health insurance claim** business type, this stage has 2 features:

| Feature                | Result                                                                                                                                                                                                |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Insurance file summary | AI compiles the Insurance claim information: insured person, claimant, contract & contact, payee bank, summary and the course of each visit.                                                          |
| Business analytics     | AI checks the file against the uploaded contracts and insurance rules, and gives a recommendation with cited clauses, a cost table by benefit, the estimated payable amount and the remaining limits. |

### Position in the workflow

<figure><img src="../../.gitbook/assets/ba-position-in-workflow.png" alt=""><figcaption><p>Position of Business analytics in the workflow</p></figcaption></figure>

* **File summary** runs right after the Validate step, before manual review. If the summary fails, the file **still continues**.
* **AI analysis** runs only on files that have passed review (auto-approved or approved by a reviewer). Files rejected at the Validate step or at review are **not analyzed**.
* **AI result review** is currently **approved automatically** by the system: the analysis is a suggestion for the claims assessor and does not block the file.

### Required steps

1. The workflow selects the **Business type** health insurance claim and turns on **Business analytics** ([Preparation and configuration](preparation-and-configuration.md)).
2. Open the workflow → **Business analytics** stage → **Policy documents** → **Upload document** ([Policy documents](policy-documents.md)):
   * The policyholder's **contract** — **required**.
   * **Insurance rules** (Policy document type) — recommended; each workflow uses one set of rules.
3. Wait until the documents reach the **INDEXED** status.
4. **Activate** the workflow version.
5. Submit files whose **contract number matches** an INDEXED contract — sent via metadata ([Metadata and submitting files](metadata-and-submitting-files.md)) or present on the claim form.

{% hint style="warning" %}
**Note:** If no contract has been uploaded and INDEXED in the workflow, or the file's contract number does not match, the analysis step **fails** with the error `CONTRACT NOT FOUND`.
{% endhint %}

## Contents

* [Preparation and configuration](preparation-and-configuration.md)
* [Policy documents](policy-documents.md)
* [How the system finds the contract](how-the-system-finds-the-contract.md)
* [Metadata and submitting files](metadata-and-submitting-files.md)
* [Reading the analysis results](reading-the-analysis-results.md)
* [Troubleshooting](troubleshooting.md)
