---
description: Error structure and codes in TransfiYa
---

# Error reference

**Code**

> error code sent in the error response body, this is not an HTTP status code

**Name**

> name of the error in Minka codebase (class name). Empty name means that this code is currently not raised by Minka codebase, this usually means that it can come from external systems.

**Message**

> error message example, some errors have a fixed message and some have a dynamic message. Message should not be used to identify errors, error code should be used for this purpose.

Error ranges:

* **1xx** - Errors that happen in Minka services
* **2xx** - Unused
* **3xx** - Errors that happen outside of third-party services, for example on the bank side
* **4xx** - Client errors, used in case a client incorrectly calls the Minka API
* **5xx** - Server errors, used in cases when a third-party service returns an internal error
* **7xx** - Internal flow error, used for errors that occur in the flow orchestrator

| Error Code | HTTP Status | Description                                                                                                                              |
| ---------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 99         | 400         | Unexpected server error                                                                                                                  |
| 100        | 401         | Provided token doesn't have permission to perform the operation                                                                          |
| 101        | 401         | Unauthorised request, invalid or expired token                                                                                           |
| 102        | 400         | <p>Labels object is <br>invalid or missing</p>                                                                                           |
| 103        | 400         | <p>Transfer or action <br>source is invalid</p>                                                                                          |
| 106        | 400         | Error about configuration in some entity                                                                                                 |
| 107        | 400         | <p>Transfer or action <br>target is invalid</p>                                                                                          |
| 108        | 400         | Invalid symbol handle or address                                                                                                         |
| 109        | 400         | Invalid amount                                                                                                                           |
| 110        | 400         | Action type isn't supported for provided source and/or target                                                                            |
| 115        | 400         | Action hash is invalid                                                                                                                   |
| 118        | 400         | <p>Resource schema <br>validation error</p>                                                                                              |
| 120        | 400         | Request timed out                                                                                                                        |
| 121        | 400         | <p>Resource doesn't <br>exist in the system</p>                                                                                          |
| 122        | 400         | Resource exists, trying to create a duplicate resource                                                                                   |
| 123        | 400         | A transfer exceeds configured business rules                                                                                             |
| 124        | 400         | Route not found                                                                                                                          |
| 125        | 400         | Attempting to process a transfer that has already been processed                                                                         |
| 127        | 400         | Attempting to sign an action that is not in the PENDING state                                                                            |
| 128        | 400         | Transfer is in an invalid state for the request in question                                                                              |
| 137        | 400         | Transfer rejected due to onboarding                                                                                                      |
| 141        | 400         | Default Error in ledger that is not mapped                                                                                               |
| 142        | 400         | Deadline defined by x-minka-deadline header is exceeded in the request chain.                                                            |
| 143        | 400         | Used for unsettled search money cases                                                                                                    |
| 144        | 429         | Rate limit error                                                                                                                         |
| 171        | 400         | Invalid keypair mapped from 141-address-publickey-mismatch                                                                               |
| 172        | 400         | Used when iou hash is missing or doesn't match recalculated hash                                                                         |
| 173        | 400         | Used when iou action is not supported                                                                                                    |
| 174        | 400         | Used when an invalid signer address is detected in source or target of an iou                                                            |
| 175        | 400         | Used when no public keys are found to verify whether the address matches                                                                 |
| 176        | 400         | Used when a signature with an invalid format is encountered                                                                              |
| 177        | 400         | Used when one more more required signatures are not present                                                                              |
| 178        | 400         | Used when a received Iou has a duplicate hash to an existing Iou. This usually indicates that an Iou was mistakenly sent multiple times. |
| 179        | 400         | Used when a received Transaction has a duplicate hash to an existing Transaction.                                                        |
| 198        | 400         | The service is unavailable due to maintenance                                                                                            |
| 199        | 400         | The service is unavailable.                                                                                                              |
| 300        | 400         | Transfer timeout                                                                                                                         |
| 301        | 400         | Source has rejected the transfer                                                                                                         |
| 302        | 400         | <p>Target has rejected <br>the transfer</p>                                                                                              |
| 303        | 400         | Access data invalid in the bank                                                                                                          |
| 304        | 400         | Transfer information is invalid                                                                                                          |
| 305        | 400         | <p>User abandoned <br>transaction in bank</p>                                                                                            |
| 306        | 400         | Seizure account                                                                                                                          |
| 307        | 400         | Inactive account                                                                                                                         |
| 308        | 400         | Cancelled account                                                                                                                        |
| 309        | 400         | Account does not exist                                                                                                                   |
| 310        | 400         | Account not enabled                                                                                                                      |
| 311        | 400         | <p>Account has not <br>been assigned</p>                                                                                                 |
| 312        | 400         | Account paid off                                                                                                                         |
| 313        | 400         | User exceeds the transactional limit authorized by the bank                                                                              |
| 314        | 400         | Bank is not available                                                                                                                    |
| 315        | 400         | Insufficient funds                                                                                                                       |
| 316        | 400         | Transactional data is not consistent                                                                                                     |
| 317        | 400         | Financial entity does not confirm transaction status                                                                                     |
| 318        | 400         | Transaction not included in the bank                                                                                                     |
| 319        | 400         | Transfer was marked as fraud                                                                                                             |
| 320        | 400         | User does not have TIN payments enabled                                                                                                  |
| 321        | 400         | Transaction status changed                                                                                                               |
| 322        | 400         | Transaction declined by fraud                                                                                                            |
| 323        | 400         | Transfer expired                                                                                                                         |
| 324        | 400         | User does not show any activity in TIN (timeout)                                                                                         |
| 325        | 400         | Bank does not accept transaction initialization                                                                                          |
| 329        | 400         | Transaction limit exceeded by the user                                                                                                   |
| 330        | 400         | Cannot connect to the financial entity                                                                                                   |
| 331        | 400         | Transaction deadline exceeded                                                                                                            |
| 332        | 400         | Unexpected error happened when calling financial entity.                                                                                 |
| 400        | 400         | Invalid API call from the bank, or bank returned an invalid response                                                                     |
| N/A        | 502         | Unable to get a valid response from a target service                                                                                     |
| N/A        | 503         | The server is not ready to handle the request. Common causes are a server that is down for maintenance or that is overloaded.            |
