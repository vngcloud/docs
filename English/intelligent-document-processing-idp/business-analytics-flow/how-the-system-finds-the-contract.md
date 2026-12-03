# How the system finds the contract

## Where the contract number comes from

AI takes the contract number in order of priority; **the first source that has a value is used**:

| Priority | Source                                               | When available                                               |
| -------- | ---------------------------------------------------- | ------------------------------------------------------------ |
| 1        | insured\_person.contract\_number from the lookup API | The lookup API is on and returns data successfully           |
| 2        | insured\_person.contract\_number in metadata         | The lookup API is off and the metadata has a contract number |
| 3        | Contract number read from the claim form             | Neither of the above                                         |

AI then looks for an **INDEXED contract in the same workflow** with a matching number. Matching ignores case and spaces and normalizes dashes. If several documents share a contract number, the most recently updated one is used. Insurance rules are taken from the workflow's latest policy document.

| Result                                             | Message in History                                            |
| -------------------------------------------------- | ------------------------------------------------------------- |
| No contract number from any of the 3 sources       | CONTRACT NUMBER NOT FOUND                                     |
| A number exists but matches no INDEXED contract    | CONTRACT NOT FOUND: No indexed contract matches number \[...] |
| The numbers read match several different contracts | CONTRACT\_AMBIGUOUS                                           |

## Where insured person information and limits come from

| Situation                           | Data used by AI                                                                                             |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Lookup API on and successful        | Data from the API (insured person, benefits, contract history). Metadata is ignored.                        |
| Lookup API on but failing / no data | Not analyzed — the file waits for insured person information                                                |
| Lookup API off                      | Metadata sent with the file                                                                                 |
| Lookup API off, no metadata         | Only the contract number read from the claim form; the package, enrollment date and used limits are unknown |

{% hint style="info" %}
**Testing on the tool without a core system:** create a workflow version with the **lookup API turned off**, activate it, then submit files **with metadata** as described in [Metadata and submitting files](metadata-and-submitting-files.md). This is the only way for AI to get the correct contract number, package and limits without a core system.
{% endhint %}
