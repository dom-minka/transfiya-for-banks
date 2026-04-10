---
description: Add or remove the default signer of a wallet
---

# Default signer

This guide is intended for banks that want to add Transfiya as a real-time payment method for setting a default signer for a wallet in TransfiYa



Transfers can have both a wallet or signer handle as the target. In the case that a transfer has a wallet handle as the target, the amount will be sent to the wallets default signer.

To set the wallet default signer simply use the rest API call

```bash
POST https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default
body:
{
    "signerHandle":"<default_signer_handle>"
}
```

The request will set the specified wallets default signer as the one specified by handle. Once the new default has been proccessed all incoming transfers with the wallet handle as target will be received by the signer used.

It is also possible to remove the signer as default for the wallet by using the rest API call.

```
DELETE https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default
```

This request will remove the signer as the default signer leaving the wallet without a default signer until a new default signer is setted either by manually setting one or a transfer acceptance.

{% hint style="info" %}
The signer can only be setted or removed as default if the auth token has permissions for the specified signer.
{% endhint %}
