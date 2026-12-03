# Policy documents

Policy documents are the "knowledge base" that AI checks against: each policyholder's contract and the insurance rules. Documents are OCR'd, split by clause and then indexed. **Every conclusion in the Business analytics tab must cite the original clause.**

| Type                              | Requirement                                                                                                          |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Contract                          | Required. Each file must match the number of an INDEXED contract in the workflow; a workflow can have many contracts |
| Insurance rules (Policy document) | Recommended. Each workflow uses one set of rules — the most recently uploaded one                                    |

{% hint style="info" %}
**Info:** Policy documents are attached to the **workflow code**, so they are **shared by all versions** of that workflow. You do not need to upload them again when you create a new version.
{% endhint %}

## Document list

<figure><img src="../../.gitbook/assets/ba-08.jpg" alt=""><figcaption><p><em>Policy document list</em></p></figcaption></figure>

* Counter **N/100 documents** (up to 100 documents per workflow).
* Warning **N duplicate contract numbers**: hover to see which contract numbers have several documents.
* Columns: Document, Document type, Status, Contract no./Decision no., Policyholder, Version, Validity.
* Status: **QUEUED** (waiting) → **INDEXING** (being indexed) → **INDEXED** (ready) or **FAILED** (error). The status updates automatically.

## Upload documents

1. Click **Upload document**.
2. Choose the **Document type**: Contract (on its own), or a combination of Policy document, Exclusion list, Drug & supplies list, Assessment guidelines.
3. For contracts: enter the **Contract number** if you want to specify it. **Leave empty** and the system reads the contract number after OCR; a manually entered value always takes priority.
4. (Optional) enter a **Version**.
5. Drag and drop files: PDF, DOCX, XLSX, TXT; up to 50 MB per file, 100 MB per upload.
6. Click **Upload & index**. Indexing runs in the background.

<figure><img src="../../.gitbook/assets/ba-09.jpg" alt=""><figcaption><p>Upload policy documents</p></figcaption></figure>

{% hint style="warning" %}
**Note:** If the **contract number already exists**, the system asks **Continue and replace**: the old document with the same number is **deleted** before the new document is indexed.
{% endhint %}

## View, re-index, delete

The **⋮** menu on each row:

* **View document** — view the file and the extracted information: Contract number, Policyholder, Valid from/to, Signing date and the **Benefits & limits list** for each package.
* **Re-index** — for INDEXED or FAILED documents.
* **Delete** — deletes the document and all data indexed from it (cannot be undone).

<figure><img src="../../.gitbook/assets/ba-10.jpg" alt=""><figcaption><p>View a contract document</p></figcaption></figure>

{% hint style="success" %}
**Tip:** The **package card name** in the Benefits & limits list (for example `N1`) is the **package code** to put in `package_code` in the metadata ([Metadata and submitting files](metadata-and-submitting-files.md)).
{% endhint %}
