---
description: Sending transfers in regulated flow
---

# How to send a transfer

The process for sending a transfer in a **regulated flow** requires additional steps compared to the unregulated flow. Specifically, it involves the inclusion and later reporting of timestamps for traceability and regulatory compliance.

You can find the base (unregulated) flow here:

{% content-ref url="../../how-to/send-money.md" %}
[send-money.md](../../how-to/send-money.md)
{% endcontent-ref %}

### Step 1: Create the transfer (with timestamps)

When Creating a transfer in the regulated flow, you must include timestamps (received and dispatched)

```javascript
POST https://<baseURL>/transfiya/v2/transfers
{
    "source":    "wS1EU4AtgzD6VDtsrJyGKXmkQdvkWt9Qeq",  // source of the transfer, signer or wallet
    "target":    "$573504242424",    // target of the transfer, singer or wallet     
    "amount":    "500.000",    // amount send
    "symbol":    "$tin",       // symbol or currency used
    "labels":    {             // meta data used for the transfer
        "description": "Loan for electrical bicycle minka", // description of the transfer
        "domain": "tin",
        "type": "SENDMOL", // type of the transfer, for regulation value should be SENDMOL
        "sourceChannel": "APP", //where the transfer was initiated
        "tx_id": "20250114890915944TFY123456789012345", // A unique identifier for the transfer.
        "received": "2024-10-11T11:59:22.241-05:00",//The participant receives the payment instruction from the client.
        "dispatched": "2024-10-11T11:59:22.517-05:00",//The participant sends the instruction to the SPBVI after authorization.
        "transactionPurpose": "TRANSFER",
        "numberOfTransactions": "1",
        "deviceFingerPrint": { // mobile device data
            "hash": "26fff5af6441f8e15a71e8d62c361714484b1b308c99e8eb68ca85e2a7e0dc58",
            "ipAddress": "2001:0db8:85a3:0000:0000:8a2e:0370:7334",
            "country": "Colombia",
            "city": "Bogotá",
            "mobileDevice": "990000862471854",
            "SIMCardId": "8991101200003204510",
            "model": "Huawei Mate 20 Pro",
            "operator": "Bharti Airtel Limited"
        }
    }
}
```

The timestamp fields sent at this specific point are:

* **received**: The participant receives the payment instruction from the client.
* **dispatched**: The participant sends the instruction to the SPBVI after authorization.

### Step 2: Report final timestamps

After the transfer reaches a terminal state (`COMPLETED` or `REJECTED`), an additional call is required to report the final **dispatched** timestamp.

```javascript
POST /transfiya/v2/transfers/:transferId/timestamps
{
    dispatched: "2024-10-11T11:59:22.517-05:00"
}
```

**Timestamp field:**

* **dispatched**: Timestamp when the participant notified the user of the transfer result.

> ⚠️ **Note:**\
> The `received` timestamp no longer needs to be sent. This value is now automatically recorded by the Bridge component and sent to Transfiya.
