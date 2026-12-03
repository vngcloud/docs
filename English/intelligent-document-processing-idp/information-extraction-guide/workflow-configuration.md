# Workflow configuration

In the **Document processing** tab → choose **Workflow**.

A workflow defines how a document set is processed from start to finish.

### 1. Workflow list

<figure><img src="../../.gitbook/assets/wf-01.jpg" alt=""><figcaption><p align="center"><em>Workflow list</em></p></figcaption></figure>

**Each row shows:**

* The workflow name, with its code (WF…) and ID.
* The label of the running version.
* The latest version, Status, Updated/Created time.
* The number of documents processed.

Click **›** at the start of a row to see older versions.

Search by name or code; filter by status.

**The ⋮ menu** in the Actions column:

* Workflow information
* Request management
* Edit
* Activate / Archive (depending on status)

<figure><img src="../../.gitbook/assets/wf-02.jpg" alt=""><figcaption><p><em>Workflow actions menu</em></p></figcaption></figure>

**Workflow information** opens a panel on the right with:

* Name, version, status, last update and number of documents processed.
* Processing metrics: automatic / manual rate; number of files auto-approved, approved manually, auto-rejected, rejected manually.
* Processing time.
* **Integration Incident**: the status of the result delivery connection. When the connection is cut off after consecutive errors, click **Send Integration Again** to resend.

<figure><img src="../../.gitbook/assets/wf-03.jpg" alt=""><figcaption><p align="center"><em>Workflow information</em></p></figcaption></figure>

{% hint style="info" %}
* To edit a running workflow: click **New version** to create a draft, edit it, then **Activate** it. The old version automatically becomes DEPRECATED.
* A workflow must have an ACTIVE version to receive files.
{% endhint %}

***

### 2. Version lifecycle

| **Status** | **Meaning**                             | **Can move to**     |
| ---------- | --------------------------------------- | ------------------- |
| DRAFT      | Being composed; can be edited and saved | Activate, Archive   |
| ACTIVE     | Receiving files                         | Suspend, Archive    |
| SUSPENDED  | No longer receiving files               | Reactivate, Archive |
| DEPRECATED | Old version, replaced by a newer one    | —                   |
| ARCHIVED   | No longer in use                        | —                   |

***

### 3. Create a workflow

1. Click **Create new workflow**.
2. Enter a **Name** (required) and a **Description** (up to 500 characters).
3. Click **Submit**. The system opens the configuration page in DRAFT status.

<figure><img src="../../.gitbook/assets/wf-04.jpg" alt=""><figcaption><p align="center"><em>Create a new workflow</em></p></figcaption></figure>

***

### 4. Configure the 9-stage workflow

The configuration page has a stage bar at the top and buttons in the top-right corner:

* **Activate**, **Archive**, **New version**, **Save**.
* **Reset**: appears only when there are unsaved changes; use it to discard them.

{% hint style="info" %}
Note: Changes take effect only after you click **Save**. The browser temporarily keeps unsaved drafts; click **Reset** if you do not want to keep them.
{% endhint %}

**Stage 1 — General information**

* Workflow name and description.
* **Advanced configuration** (⚙ icon):

| **Parameter**                   | **Meaning**                                                    | **Default** |
| ------------------------------- | -------------------------------------------------------------- | ----------- |
| Maximum retries                 | Number of times the system automatically retries a failed step | 3           |
| Maximum days                    | Number of days to wait for someone to act after a step fails   | 3           |
| Maximum days waiting for review | Number of days to wait for a reviewer                          | 3           |

<figure><img src="../../.gitbook/assets/wf-05.jpg" alt=""><figcaption><p><em>General information stage</em></p></figcaption></figure>

**Stage 2 — Data source**

* Configure the system to fetch files for processing automatically instead of uploading them manually.
* Click **Add data source** to choose the source type (e.g. S3: bucket, region, endpoint, access/secret key, folder…).
* You can set a run schedule.
* The data source table shows: Type, Details, File type, Schedule type, Schedule value, Active.

<figure><img src="../../.gitbook/assets/wf-06.jpg" alt=""><figcaption><p><em>Data source stage</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-07.jpg" alt=""><figcaption><p align="center"><em>Choose the data source type</em></p></figcaption></figure>

**Stage 3 — Models**

1. Click **Add model** to choose the document types that the document set may contain. There are 2 tabs: Pre-trained models and Custom models (custom templates).
2. Click **Add** on each model, then click **Done**.
3. Turn options on or off for each model (or use **Edit all**):
   * Information extraction
   * Table detection
   * Signature detection
   * Stamp detection
   * Automatic spelling correction
   * Duplicate check

<figure><img src="../../.gitbook/assets/wf-08.jpg" alt=""><figcaption><p align="center"><em>Models stage</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-09.jpg" alt=""><figcaption><p align="center"><em>Add models to the workflow</em></p></figcaption></figure>

**Stage 4 — Normalization**

* Choose each model in the left column, then build a chain of normalization steps for that model's fields.
* Click **Add new step** to choose a step, for example:
  * Convert date format
  * Remove characters
  * Find and replace
  * Convert to integer / decimal
  * Change upper / lower case
  * Trim whitespace
  * Dataset lookup
  * Code
* Use **Sample input** to test a step on sample data.

<figure><img src="../../.gitbook/assets/wf-10.jpg" alt=""><figcaption><p align="center"><em>Normalization stage</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-11.jpg" alt=""><figcaption><p align="center"><em>Add a normalization step</em></p></figcaption></figure>

**Stage 5 — Validation & Review**

This stage scores risk and decides which files need a reviewer.

* **Categories**: groups of rules, each with a weight. Click **Add category** to create a group.
* **Rule list**: each rule has a code, a name, a base score (e.g. HIGH 80, MEDIUM 40) and an on/off switch.
* **Add new rule** opens the rule builder:
  * **UI**: combine AND/OR conditions.
  * **Script**: write the condition in code.
  * Choose **Trigger rule when** and **Assign score**.
  * Use **Test rule** (Generate sample automatically → Run) to try it before saving.
* **Rule impact summary**: the number of active rules by risk level, their scores and expected contribution.

<figure><img src="../../.gitbook/assets/wf-12.jpg" alt=""><figcaption><p align="center"><em>Validation &#x26; Review stage</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-13.jpg" alt=""><figcaption><p><em>Add a rule category</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-14.jpg" alt=""><figcaption><p align="center"><em>Add a new rule</em></p></figcaption></figure>

**Review** (bottom-left panel → **Configure**) assigns actions to each risk level, based on the final score from 0 to 100:

| **Risk level (example)** | **Score range** | **Available actions**                                  |
| ------------------------ | --------------- | ------------------------------------------------------ |
| Low                      | 0 – 24          | Auto-approve / Needs review / Auto-reject / Send email |
| Medium                   | 25 – 39         | Same as above                                          |
| High                     | 40 – 79         | Same as above                                          |
| Critical                 | 80 – 100        | Same as above                                          |

* For the **Needs review** action, choose the assignee (**Assign To**).
* Click **Add action** to add an action to a level.

<figure><img src="../../.gitbook/assets/wf-15.jpg" alt=""><figcaption><p><em>Review configuration by risk level</em></p></figcaption></figure>

{% hint style="info" %}
Note: Files waiting for review longer than **Maximum days waiting for review** (3 days by default) are rejected automatically (REJECTED).
{% endhint %}

**Stage 6 — Business analytics (optional, AI)**

For specialized business processes, for example health insurance claims (details: [Business analytics flow](../business-analytics-flow/)):

* **Business type**: decides which AI features apply and how documents are classified.
* **AI features (BETA)**:
  * **Insurance file summary**: adds an _Insurance claim information_ section to the result.
  * **Business analytics**: checks the file against the policy documents and gives a recommendation with cited clauses.
* **Business data lookup API**: calls the core system to get limits and insured person information.
* **Policy documents**: upload contracts/insurance rules as the basis for analysis (**Upload document**). Documents must be INDEXED before they can be used.

<figure><img src="../../.gitbook/assets/wf-16.jpg" alt=""><figcaption><p><em>Business analytics stage</em></p></figcaption></figure>

**Stage 7 — Transformation**

Defines the format of the results sent to your system:

* **Payload format**: JSON or XML.
* **Global Transform Script**: runs once after each document has been transformed.
* **Transformation rules per document type**: map Source field → Target field, with an on/off switch.

<figure><img src="../../.gitbook/assets/wf-17.jpg" alt=""><figcaption><p align="center"><em>Transformation stage</em></p></figcaption></figure>

**Stage 8 — Integration**

Configures where results are delivered. Click **Add connection** and choose the **Integration type**: REST API, Webhook, S3 or Email.

* REST/Webhook require:
  * Endpoint URL and HTTP method.
  * Authentication: none / API Key / Bearer / Basic / OAuth2.
  * Custom headers.
  * Success codes (default 200, 201) and timeout.
* **Send webhook when**: by default webhooks are sent only when the file finishes (COMPLETED, REJECTED, CANCELLED, FAILED). You can also choose intermediate steps.
* **Retry & circuit breaker policy**:
  * Maximum retries and the interval between retries.
  * Circuit breaker threshold (5 consecutive errors by default). When the circuit opens, the OWNER receives an email; use **Send Integration Again** (section 1) to resend.
* The **Webhook / REST API integration guide** describes the payload structure, headers and how to verify the signature.

<figure><img src="../../.gitbook/assets/wf-18.jpg" alt=""><figcaption><p align="center"><em>Integration stage — no connection yet</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-19.jpg" alt=""><figcaption><p align="center"><em>Form for declaring a REST API connection</em></p></figcaption></figure>

{% hint style="info" %}
Tip: Your system should de-duplicate by `request_id`, because a file may be sent more than once (retries, resends).
{% endhint %}

**Stage 9 — Testing**

Run the whole configuration on sample documents before activating:

1. Click **Add document** → **Upload from device** or **Get from S3**. Up to 50 test sets.
2. Choose the integration mode:
   * **Dry-run**: simulation; no data is sent out.
   * **Live**: really sends to the configured connections.
3. Run each file, or select several files and click **Run batch**.
4. View the results in the tabs: OCR result, Validation result, JSON result, History.

<figure><img src="../../.gitbook/assets/wf-20.jpg" alt=""><figcaption><p align="center"><em>Testing stage</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/wf-21.jpg" alt=""><figcaption><p align="center"><em>Add test documents</em></p></figcaption></figure>

When testing passes, click **Activate** to put the workflow into operation.

***

### 5. Manage a workflow's requests

In the workflow's **⋮** menu → choose **Request management**.

* The list of files for this workflow only. The **N Needs review** label shows how many files are waiting for review.
* Filter by: request ID / file name, status, source (API, S3, Email, Upload), Hide tests, date range received.
* **Export results** and **Upload file** buttons.

<figure><img src="../../.gitbook/assets/wf-22.jpg" alt=""><figcaption><p align="center"><em>Workflow request management</em></p></figcaption></figure>

Upload files manually:

1. Click **Upload file**.
2. Choose **API Keys**.
3. Choose the file type: Image / PDF / PDF + Image / ZIP.
4. Drag and drop the files. For multiple images, the system orders them by file name (alphabetically).
5. (Optional) Enter **Metadata** in JSON, for example the insured person's contract information. Metadata is passed unchanged to the Business analytics step.
6. Click **Upload file**.

<figure><img src="../../.gitbook/assets/wf-23.jpg" alt=""><figcaption><p align="center"><em>Upload files to a workflow</em></p></figcaption></figure>
