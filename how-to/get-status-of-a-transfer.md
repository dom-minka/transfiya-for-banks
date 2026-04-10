---
description: Status of the initiated payment transfer
---

# Get status of a transfer

When you initiate a transfer on TransfiYa platform, it is assigned a unique transferId, which can be used to track the status of the transfer.&#x20;

This means that you can easily check if the transfer is being processed, and if there are any issues or errors that need to be addressed.&#x20;

So, the transferId serves as a unique identifier for each transfer and enables you to monitor its progress in real-time using a simple GET http request.&#x20;

```javascript
GET https://<baseURL>/transfiya/v2/transfers/<transferId>
```

The details of the request and the response can be found in our [API reference. ](../references/api-reference.md)

The transfer status is managed by the lables.status field and the transfers statuses are:

| label.status  | Description                                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| **CREATED**   | Transfer is received and queued for processing.                                                                      |
| **INITIATED** | Transfer main action is created                                                                                      |
| **PENDING**   | Transfer is valid and is waiting for target to accept it.                                                            |
| **ACCEPTED**  | Transfer has been accepted by the target and they payment is pending processing in target bank.                      |
| **COMPLETED** | Valid and completely processed payment. The payment is visible on the receiving bank account.                        |
| **REJECTED**  | Payment was rejected. Check [error object ](../references/error-reference.md)in response for details of error.       |
| **ERROR**     | Payment generated an error. Check [error object](../references/error-reference.md) in response for details of error. |

The basic state machine of the transfer can be found here:

```mermaid
---
title: Transfer status
---
stateDiagram-v2
    [*] --> CREATED
    CREATED --> INITIATED
    INITIATED --> PENDING
    PENDING --> ACCEPTED
    ACCEPTED --> ERROR
    ACCEPTED --> COMPLETED
    PENDING --> ERROR
    ERROR --> REJECTED
   
```

The transfer object has two possible final statuses: **COMPLETED**, indicating that the money has been deposited to the final target, and **REJECTED**, indicating that the money has been returned to the source.

In some cases, an unexpected error during processing can cause a transfer to have a status of **ERROR**. This is usually due to a banking core error on the target bank, and these transfers are rare. If this occurs, the transfer has 12 hours to be reversed in the system by ACH operations or the target bank.

All other transfer statuses are temporary. It is recommended to wait for the final status of the transfer before reconciling the operation as final.

### Webhooks

It is also possible to get transfer statuses through webhooks. The information provided by the webhooks messages is more limited than the transfer status get request but they inform of the basic transfer status update in real time as well as the transfer Id. In which case if more information about the transfer is required you can always check the previous GET request.

To create a webhook you can use the POST request for webhooks.

```javascript
POST https://<baseURL>/api/webhooks
```

The details of the request and the response can be found in our [API reference. ](../references/api-reference.md)

Webhook notifies the moment a transfer status change reaches the API and both source and target wallet webhooks (if created) are triggered.

On creation, the webhook response contains a hash key value which is later used to validate the origin of any and all webhook messages sent.\
All post messages have a header named

```
x-minka-signature
```

The header is the result of encrypting the body of the post message with the hashKey by using an HMAC-sha256 encryption.

To validate the message, simply encrypt the body of the request with the hashKey provided at the webhook creation and compare it with the 'x-minka-signature' header. They should be the same.

Transfer status notification example:

```json
{   
    "transferId":"dAJeontzLRl3jHsBr",   
    "sourceSigner":"waAGzRotSP2RphziVDsHXzRcDEnigEu2NA",   
    "sourceWallet":"$573138100809",   
    "targetWallet":"$573051000002",   
    "type":"SEND",   
    "amount":"20.00",   
    "status":"PENDING",   
    "reqeustId":"49d64f1e-0406-44c5-bc24-11dc971b00f4"
}
```
