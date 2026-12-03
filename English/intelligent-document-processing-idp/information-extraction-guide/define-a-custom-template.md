# Define a custom template

Besides the catalog of built-in templates, GreenNode IDP lets users declare a new document type for their organization's own business. The whole process happens directly in the portal: the user uploads a sample document, draws boxes around the fields to extract, the system generates a description for each field and verifies it on a second document before the template goes into use.

Users need no programming knowledge and do not have to wait for GreenNode to train a new model. A typical template takes only a few minutes to complete.

#### 1. The four stages of a template

Each template goes through four stages, shown in the status bar at the top of the screen:

| Stage    | Meaning                                    | What the user does                                           |
| -------- | ------------------------------------------ | ------------------------------------------------------------ |
| NEW      | General information has just been declared | Set the name, code and identifying titles                    |
| TEMPLATE | Fields are defined on the sample document  | Upload a sample, declare fields, draw data areas             |
| REVIEW   | Verification on a second document          | Upload another document of the same type, confirm the result |
| ACTIVE   | The template is ready                      | Use it in a workflow or call it through the Extractor        |

#### 2. Before you start

* At least two sample documents of the same type: one to define the fields and one to verify them in the Review stage.
* Documents in image or PDF format, with clear text that is not blurry or dark.
* A list of the fields to extract, with the data type of each field decided in advance.

#### 3. Steps

**Step 1 — Open the template catalog and create a new template**

* In the left navigation bar, choose **AI Models Hub**.
* Choose **Document Template** to open your organization's list of templates.
* Click **Create** in the top-right corner.

<figure><img src="../../.gitbook/assets/tpl-01.jpg" alt=""><figcaption><p><em>Document Template list and the Create dialog</em></p></figcaption></figure>

**Step 2 — Declare the template information**

Fill in the following in the Create dialog:

| **Field**   | **Required** | **Description**                                                                                                                        |
| ----------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Name        | Yes          | Template name shown in the catalog. Name it after the business for easy lookup.                                                        |
| Code        | Yes          | Template code used when calling the API and for billing reconciliation. Uppercase, no diacritics, no spaces.                           |
| Description | No           | Short description of the template's scope of use.                                                                                      |
| Titles      | Yes          | Titles that appear on the document, used by the system to classify documents in a workflow. Type each title and press Enter to add it. |
| Subtitles   | No           | Secondary titles, declared the same way as Titles.                                                                                     |

Click **Submit** to create it. The system moves to the field definition screen with the template in the TEMPLATE stage.

<figure><img src="../../.gitbook/assets/tpl-02.png" alt=""><figcaption><p align="center"><em>The Create dialog filled in</em></p></figcaption></figure>

**Step 3 — Upload a sample document**

The screen has two parts: the document area on the left and the **Fields Definition** table on the right. Both are empty at this point.

<figure><img src="../../.gitbook/assets/tpl-03.png" alt=""><figcaption><p><em>Template definition screen before a document is uploaded</em></p></figcaption></figure>

In the **Drag & drop or click to upload** box at the bottom left, drag the file in or click to choose a file.

Wait for the message **Upload file successful**.

The document appears in the central viewer. Use the zoom in/out buttons or the percentage box to see it more clearly.

<figure><img src="../../.gitbook/assets/tpl-04.png" alt=""><figcaption><p align="center"><em>Sample document uploaded successfully</em></p></figcaption></figure>

**Step 4 — Declare the fields to extract**

In the **Fields Definition** table on the right, type the field name in the **Label** box, choose the data type from the list next to it, then click the plus button to add it. Repeat for each field you need.

The system supports eight data types:

| Type    | **Used for**                                                                         |
| ------- | ------------------------------------------------------------------------------------ |
| Text    | Ordinary strings: full name, address, diagnosis.                                     |
| Number  | Numeric values: age, quantity, amount.                                               |
| Boolean | True or false values, checkboxes.                                                    |
| Date    | Dates, normalized by the system to a consistent format.                              |
| Group   | A group of sub-fields that appear together and repeat several times on the document. |
| List    | A list of rows with the same structure.                                              |
| Table   | A table with fixed rows and columns.                                                 |
| Stamp   | A stamp area.                                                                        |

<figure><img src="../../.gitbook/assets/tpl-05.png" alt=""><figcaption></figcaption></figure>

**Step 5 — Draw the data areas on the document**

* Click **Draw** on the row of the field you are declaring. The button changes to **Stop**.
* Drag the mouse to draw a box around the field's data on the document.
* The system reads the content in the box and fills it into the field's **Value** box. The box is numbered **Box #1**.
* Check the value the system read. If it is wrong, correct it directly in the **Value** box.
* Click **Stop** to finish and move on to the next field.

<figure><img src="../../.gitbook/assets/tpl-06.png" alt=""><figcaption><p align="center"><em>Drawing a box around the document title; the value is filled in automatically</em></p></figcaption></figure>

**Step 6 — Declare list or group fields**

For data repeated over several rows — such as the drug list in a prescription or the item list on an invoice — choose the **List** or **Group** type instead of Text. These fields have two extra parts:

| **Part**        | **Content**                                                                                                                             |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| TEMPLATE FIELDS | Declares the common structure of one row: the names of the sub-fields. For example, a drug row has Drug name, Quantity, Unit.           |
| GROUP INSTANCES | Each actual data row on the sample document. Click **Add Group Instance** to add a row, then draw boxes for each sub-field of that row. |

<figure><img src="../../.gitbook/assets/tpl-07.png" alt=""><figcaption><p><em>Declaring sub-fields in TEMPLATE FIELDS</em></p></figcaption></figure>

After declaring the structure, click **Add Group Instance**, then use the **Draw** button to draw a box around each sub-field on the corresponding row, as in Step 5.

<figure><img src="../../.gitbook/assets/tpl-08.png" alt=""><figcaption><p align="center"><em>Drawing boxes for each sub-field in a row</em></p></figcaption></figure>

**Step 7 — Save and generate descriptions automatically**

1. Click **Save** to save the whole configuration. The system shows **Document template updated successfully**.
2. Click **Generate Description**. The system analyzes the boxes you drew and writes a description for each field; these descriptions help the model recognize the right field on other documents with a different layout.
3. The sample document status moves through **GET\_DESCRIPTION** and then **READY\_CONFIRM**.

<figure><img src="../../.gitbook/assets/tpl-09.png" alt=""><figcaption><p align="center"><em>The system accepts the description generation request</em></p></figcaption></figure>

When the status changes to **READY\_CONFIRM**, each field has a system-generated description and the **Done** button becomes available. Read through the descriptions, edit them if needed, then click **Done** to move to the Review stage.

<figure><img src="../../.gitbook/assets/tpl-10.png" alt=""><figcaption><p align="center"><em>Automatic description of each field and the Done button ready</em></p></figcaption></figure>

**Step 8 — Verify in the Review stage**

The Review stage uses another document of the same type to check whether the template works on a different layout. This step decides the quality of the template; do not skip it.

<figure><img src="../../.gitbook/assets/tpl-11.png" alt=""><figcaption><p align="center"><em>Review stage, before a verification document is uploaded</em></p></figcaption></figure>

Upload another document of the same type but with a different layout or issuer. Wait for the system to process it through the **GET\_TEXT** status. Compare the values the system read with the content of the document. For wrong or empty fields, click **Draw** to redraw the correct area.

For group fields, add enough rows with **Add Group Instance** and draw boxes for each row.

Click **Save**, then click **Generate Description** so the system updates the descriptions with the new data.

<figure><img src="../../.gitbook/assets/tpl-12.png" alt=""><figcaption><p align="center"><em>Verification on a second document with a table layout</em></p></figcaption></figure>

When the status changes to **READY\_CONFIRM**, click **Done**. The system shows **Document template review confirmed successfully** and the verification document moves to **COMPLETED**.

**Step 9 — The template becomes ACTIVE**

After confirmation, the status bar at the top of the screen shows all four stages completed. The template is ready to use with no further action.

<figure><img src="../../.gitbook/assets/tpl-13.png" alt=""><figcaption><p align="center"><em>The template has reached ACTIVE</em></p></figcaption></figure>

**Step 10 — Use the new template**

The new template appears immediately in the document type catalog and can be used in two ways: assign it to a workflow in the **Models** tab, or call it directly through the **Extractor** to process individual files.

* Go to **Extractor** and choose **OCR Single**.
* In **Single Document Type**, choose the template you just created. You can type part of the name to filter quickly.
* Drag and drop the file to process into **Drag & Drop Files Here**, then click **Submit**.

<figure><img src="../../.gitbook/assets/tpl-14.png" alt=""><figcaption><p align="center"><em>Choosing the new template in the Extractor</em></p></figcaption></figure>

The system returns the **Extraction Result** screen with the extracted data and the confidence of each field. Compare it with the original image on the left, turn the confirmation switch on or off for each row, and send feedback with the **Feedback** button if you find errors.

<figure><img src="../../.gitbook/assets/tpl-15.png" alt=""><figcaption><p><em>Extraction result with the confidence of each field</em></p></figcaption></figure>
