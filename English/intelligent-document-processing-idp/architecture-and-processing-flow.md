# Architecture and processing flow

Every document goes through 8 steps. Knowing these 8 steps is required for Support to narrow down an incident, because the Request Detail screen shows the exact status of each step with a timestamp.

| Step         | Processing                                   | Meaning when diagnosing an incident                              |
| ------------ | -------------------------------------------- | ---------------------------------------------------------------- |
| Ingested     | Document received by the system              | Missing → check the Data Source / API key                        |
| Queued       | Waiting for a worker                         | Stuck for long → queue is full, check system load                |
| Classify     | Document classification                      | Wrong type → check confidence, consider adding a custom template |
| Extract      | Data extraction                              | Missing fields → check the confidence of each field              |
| Normalize    | Data normalization                           | Wrong format → check the Normalization configuration             |
| Validate     | Apply business rules, compute the Risk Score | Failed → see which rule FAILED in the Score Breakdown            |
| Human Review | Reviewer Approves / Rejects / Escalates      | Waiting review → handle it in To Do                              |
| Decision     | Final result                                 | Not run → has not passed Human Review yet                        |
