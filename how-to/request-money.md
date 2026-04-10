---
description: Requesting money to another peer using a a real time money transfer
---

# Request money

This guide is intended for banks that want to add Transfiya as a real-time payment method for requesting money (pay-ins) to other peers in TransfiYa

Each movement of money or payment is initiated by a transfer flow.&#x20;

A transfer represents a set of actions necessary to move funds from one source (such as a bank account, wallet, or company balance) to a target.

To initiate a payment it is necessary to create a [transfer](../explanations/about-transfers.md) object using the simple rest API call.&#x20;

```javascript
POST https://<baseURL>/transfiya/v2/transfers
```

The transfer object uses a simple messaging structure that forms the basis of the Minka protocol. It includes the source, target, symbol, and the amount sent. More details on the request-response and the structure can be found in the API reference.

The difference between a send (or payout) and a request (or payin) type of transfer is simply the order of the source and the target in the labels.&#x20;

```json
let action = {
    "source":    "$573504242424",  // source of the transfer, singer or wallet
    "target":    "wS1EU4AtgzD6VDtsrJyGKXmkQdvkWt9Qeq",    // target of the transfer, singer or wallet     
    "amount":    "500.000",    // amount send
    "symbol":    "$tin",       // symbol or currency used
    "labels":    {             // meta data used for the transfer
        "description": "You water utility bill payment", // description of the transfer
        "domain": "tin",
        "type": "REQUEST", // type of the transfer
        "sourceChannel": "APP", //where the transfer was initiated
        "transactionPurpose": "PAYMENY",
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

{% hint style="warning" %}
To identify a send money transfer, it is necessary to configure the labes.type to "REQUEST"
{% endhint %}

It is important to note that labels or metadata have a strict structure that needs to be respected since financial institutions use strict validations on the data. More information on data types can be found in our API reference.

The simple process of creating transfer requests can be embedded in your own UX or called directly from your middleware to disburse funds.&#x20;

The simplified transfer request flow to a wallet, representing a person's phone number, can be seen in the following diagram:

```mermaid
sequenceDiagram
    Person A->>Bank A: POST /transfer
    Bank A  -->>Transfiya: Initate transfer
    Transfiya-->>Person B: Notify via SMS
    Person B-->>Bank B: Accept request (app)
    Bank B-->>Transfiya: Accept transfer
    Transfiya-->>Bank B: POST /debit
    Transfiya-->>Bank A: POST /credit
    Transfiya ->>Person A: credit user
    
```

Since at the moment it is not possible to schedule payments, the person needs to approve the payment request in their banking app.&#x20;

{% hint style="info" %}
The transfer will be PENDING until the user accepts the request in their banking app.&#x20;
{% endhint %}

The process of acceptance is similar in most of the banks participating in the Transfiya system, and a short guide can be found on the Transifya website.&#x20;
