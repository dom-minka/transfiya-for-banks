---
description: A bank, business or a person representation.
---

# About Wallets

This object holds metadata about all entities in the ecosystem: domain owner (usually ACH), **banks**, companies, and people.

Most of the wallets in the system represent user's phone number and use the simple GSM format for phone numbers. Example of a walletId:

```
$573504242424
```

A wallet serves as a container for Signers that represent accounts. Since the transfers are created directly to a wallet, the owners of the wallet, usually a person, can choose their default signer to avoid sharing banking details.&#x20;

One Wallet is related to multiple Signers.&#x20;

A Wallet can reference multiple singers, therefore multiple bank accounts.
