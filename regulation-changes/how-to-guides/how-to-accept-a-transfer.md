# How to accept a transfer

The new **regulated** model requires the receiving bank to validate:

* That the destination account exists.
* That the account is active and enabled to receive payments.
* That the account currency matches the transfer currency.
* That the transfer amount does not exceed the predefined limits.

The bank must enable the `POST /status` notification [endpoint](../../references/bank-endpoints.md#status-notification), which will be invoked when the transfer is in a PENDING state (the transfer is awaiting acceptance from the destination bank). Once the notification is received, the bank must perform the respective validations and either accept or reject the transfer.

### The bank accept the PENDING transfer:

```javascript
POST https://<baseUrl>/api/accounts/:signerHandle/transfers/:transferId/accept

{
    "received": "2025-01-14T20:42:00.252-05:00",
    "dispatched": "2025-01-14T20:42:00.552-05:00",
    "signerhandle": "wRFmYXS2sP9ho9VCZ3j4FuP1j55ABeFvsF"
}
```

### The bank reject the PENDING transfer:

```json
POST https://<baseUrl>/api/accounts/:signerHandle/transfers/:transferId/reject

{
    "received": "2025-01-14T20:42:00.252-05:00",
    "dispatched": "2025-01-14T20:42:00.552-05:00",
    "error": {
        "code": 304,
        "message": "Transfer information is invalid"
    }
}
```

{% hint style="danger" %}
In the **regulated** process, when accepting a transfer, the receiving bank guarantees that the credit transaction will be approved and must be prepared to apply the transaction when the credit arrives
{% endhint %}
