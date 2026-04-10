---
description: Rejecting a transfer from another peer using a a real time money transfer
---

# Reject a transfer

This guide is intended for banks that want to add Transfiya as a real-time payment method for rejecting money (pay-ins) from other peers in TransfiYa

The rejection of [transfer ](../explanations/about-transfers.md)is the action in which a transfer with status PENDING is rejected by the target wallet user. Any rejected transfer will return the amount to the source signer.

To accept a payment it simply use the rest API call with the wallet handle and the transfer id.

```javascript
POST https://<baseUrl>/api/accounts/:signerHandle/transfers/:transferId/reject
```

{% hint style="warning" %}
Transfers can only be rejected by the target user in either one of these cases:\
\- target wallet doesn't have a relationship of trust with source user signer\
\- target user wallet doesn't have a signer
{% endhint %}

Once the target has rejected the transfer, the final status will be changed to REJECTED. The transfer will then be processed and the money will be returned to the source account.

