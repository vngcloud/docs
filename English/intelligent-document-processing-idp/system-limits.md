# System limits

| Item                                       | Default limit                                                 |
| ------------------------------------------ | ------------------------------------------------------------- |
| Image formats                              | .jpg, .jpeg, .png, .bmp, .tif, .tiff                          |
| Image                                      | 2 KB – 10 MB per image                                        |
| PDF                                        | 2 KB – 100 MB                                                 |
| ZIP                                        | 1 file, up to 50 MB                                           |
| Total size per request                     | 100 MB                                                        |
| Convert to Word/PDF                        | Up to 50 pages; 20 pages or more are processed asynchronously |
| Workflow testing                           | Up to 50 document sets                                        |
| Re-run OCR                                 | 3 times per request, only while waiting for review            |
| Bulk Excel export                          | 1,000 requests per export                                     |
| Usage history                              | Up to 31 days per filter                                      |
| Automatic retry of a failed step           | 3 times (configurable)                                        |
| Waiting for review / action after an error | 3 days (configurable)                                         |
| Data / file retention                      | 90 days (default)                                             |
| API calls to create requests               | 100 requests/minute per API Key                               |
| API calls to get/update results            | 200 requests/minute per API Key                               |
| Web UI                                     | 1,000 requests/minute per IP address                          |

When a rate limit is exceeded, the system returns error 429. Wait a moment and retry, increasing the interval between retries.
