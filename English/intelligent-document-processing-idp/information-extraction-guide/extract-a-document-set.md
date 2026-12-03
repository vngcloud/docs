# Extract a document set

After defining a Flow (document set), you can extract a document set that contains several document types; the system classifies and extracts the information automatically.

* **Step 1:** Open the **Extractor** menu, choose the **My Integrations** tab and select the document set. After you click **Submit**, the system classifies the document set and extracts the information automatically; the result is shown as soon as processing finishes.

<figure><img src="../../.gitbook/assets/set-04.png" alt=""><figcaption></figcaption></figure>

If a document duplicates other pages in the document set, the system shows which page it duplicates.

<figure><img src="../../.gitbook/assets/set-05.png" alt=""><figcaption></figcaption></figure>

To filter the documents in the set by type, select as shown below:

<figure><img src="../../.gitbook/assets/set-06.png" alt=""><figcaption></figcaption></figure>

**Accuracy feedback**

After a successful extraction, you can give accuracy feedback on each extracted field or table, or rate the whole document set:

* **Step 1:** The extraction result is shown right after the system finishes. To find earlier requests, open the **Requests** menu; the system shows the full request history as below. Choose the request you want to give feedback on.

<figure><img src="../../.gitbook/assets/set-07.png" alt=""><figcaption></figcaption></figure>

* **Step 2:** After you choose the request, the system shows the extraction result.

**Rate the accuracy of a document:**

To rate the accuracy of each document in the set, untick the **Is Correct** column, then click **Save**.

<figure><img src="../../.gitbook/assets/set-08.png" alt=""><figcaption></figcaption></figure>

**Feedback on table accuracy**

After extraction, choose the document that contains the table you want to give feedback on and do the following:

<figure><img src="../../.gitbook/assets/set-09.png" alt=""><figcaption></figcaption></figure>

Choose **Confirm Correct** to confirm a correct result or **Mark Wrong** to mark it as incorrect; the system saves your feedback automatically:

<figure><img src="../../.gitbook/assets/set-10.png" alt=""><figcaption></figcaption></figure>

After you give feedback on each cell, a green dot appears on cells marked correct and a red dot on cells marked incorrect:

<figure><img src="../../.gitbook/assets/set-11.png" alt=""><figcaption></figcaption></figure>

If the system misses a table or some rows, give general feedback in **Accuracy feedback for the document set** as described below.

**Accuracy feedback for the document set**

To rate the accuracy of the document set, click the **Review** button on the extraction result screen:

<figure><img src="../../.gitbook/assets/set-12.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/set-13.png" alt=""><figcaption></figcaption></figure>

**Download the processed document set**

On the extraction result screen, do the following to download the file processed by GreenNode IDP (documents sorted by type, pages ordered, duplicates removed).

<figure><img src="../../.gitbook/assets/set-14.png" alt=""><figcaption></figcaption></figure>

**Quality requirements for the document set to extract:**

The input is one document set in PDF/PNG/JPG/JPEG format.

* For a single PDF file: maximum size 50 MB.
* For images:
  * Maximum size per image file: 10 MB.
  * Minimum photo/scan size: 600x600.
  * Well lit, without glare or blur.
  * No field may be covered.

{% hint style="info" %}
Info: PDFs of 20 pages or more are processed asynchronously: the system returns the request ID immediately, and you can view the result later on the detail page or get it via API.
{% endhint %}
