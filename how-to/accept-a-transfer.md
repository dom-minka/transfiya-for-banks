---
description: Accepting a transfer from another peer using a a real time money transfer
---

# Accept a transfer

This guide is intended for banks that want to add Transfiya as a real-time payment method for accepting money (pay-ins) from other peers in TransfiYa

The acceptance of [transfer ](../explanations/about-transfers.md)is the action in which a transfer with status PENDING is accepted by the target wallet user. Accepted transfers will be processed and the amount will be deposited in the default signer of the target wallet.

To accept a payment it simply use the rest API call with the wallet handle and the transfer id.

```javascript
POST https://<baseUrl>/api/accounts/:signerHandle/transfers/:transferId/accept
```

{% hint style="warning" %}
Transfers only need to be accepted by the target user in either one of these cases:\
\- target wallet doesn't have a relationship of trust with source user signer\
\- target user wallet doesn't have a signer
{% endhint %}

Once the target has accepted the transfer, the status will be changed to ACCEPTED. After the that the transfer will be processed by the target bank and the transfer status will change to the final state of COMPLETED.

