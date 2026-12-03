# Reading the analysis results

## Workflow progress

The request detail page shows the additional steps **File summary**, **AI analysis** and **AI result review**.

<figure><img src="../../.gitbook/assets/ba-15.jpg" alt=""><figcaption><p>Progress with the AI steps</p></figcaption></figure>

## Business analytics tab

**Insurance claim information** (compiled by AI):

* **Insured person**: full name, date of birth, gender, citizen ID/ID card, phone, address.
* **Claimant**: full name, relationship to the insured person, citizen ID/ID card, phone, email.
* **Contract & contact**: contract number, contact person, phone, email.
* **Payee bank**: bank, account number, account holder.
* The **%** next to each field is the AI's **confidence**; fields below 80% are flagged with **⚑** for review.
* **Summary**, **Course of visits and treatment** (date, hospital · department, type, diagnosis, related documents) and **Total amount claimed**.

<figure><img src="../../.gitbook/assets/ba-16.jpg" alt=""><figcaption><p>Insurance claim information</p></figcaption></figure>

**Business analytics:**

* 3 indicators: **Amount claimed**, **Estimated payable amount** (with the number of visits, the covered portion and the copayment), **Risk score** (from the rule validation step).
* **Business recommendation** — proposed by AI and to be confirmed by the claims assessor: conclusion, confidence, summary and reasons.

<figure><img src="../../.gitbook/assets/ba-17.jpg" alt=""><figcaption><p>Indicators and business recommendation</p></figcaption></figure>

* **Each visit**: a cost table by Benefit · group · item with Document, quantity, unit price, Amount, social health insurance, copayment; the deductions (over limit, waiting period, rule violations, copayment) and the **Proposed payment**. The **Compare image** button opens the original document side by side.

<figure><img src="../../.gitbook/assets/ba-18.jpg" alt=""><figcaption><p>Cost table by benefit</p></figcaption></figure>

* **Whole-file summary** by visit and **Limit details by benefit**: the contract limit, the portion used by this file and the remaining amount.
* **Export report** downloads an Excel file with the sheets Summary, Visits, Costs, Limits.

<figure><img src="../../.gitbook/assets/ba-19.jpg" alt=""><figcaption><p>Summary and limit details</p></figcaption></figure>

## Status of the analysis step

| Status                                 | Display                              | What to do                                                                                                                    |
| -------------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Running                                | Analysis in progress message         | Wait; the page updates automatically                                                                                          |
| Waiting for insured person information | The lookup API has not returned data | Fix the OCR data used by the lookup script (the system looks up again), or click Re-analyze once the core system has the data |
| Business analytics step failed         | Detailed error message               | Fix the cause ([Troubleshooting](troubleshooting.md)) and click Re-analyze                                                    |
| Completed                              | Full results                         | —                                                                                                                             |

<figure><img src="../../.gitbook/assets/ba-20.jpg" alt=""><figcaption><p>Analysis step failed</p></figcaption></figure>

The **History** tab records the detailed errors of the analysis step (filter by **Error**):

<figure><img src="../../.gitbook/assets/ba-21.jpg" alt=""><figcaption><p>History — CONTRACT NOT FOUND error</p></figcaption></figure>

## Receiving results via API and webhook

* `GET /api/v2/ingest/{request_id}?result_type=transformed` and the webhook/REST payload contain 2 additional blocks at the root:
  * `claim_summary` — the claim information summarized by AI.
  * `ai_analytics` — `status` (RUNNING, WAITING\_POLICY, COMPLETED, FAILED), `error_message`, run time and `report` (recommendation, total amount, visits, benefits).
* In the **Integration** stage, **Send webhook when** lets you also choose the steps: `SUMMARY` (summary finished), `ANALYTICS` (analysis finished), `WAITING_INSURED_INFO` (waiting for insured person information). By default webhooks are only sent when the file finishes.
* The metadata sent with the file is **not** returned in the results or the webhook.
