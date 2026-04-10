---
description: Create a new user in TransfiYa
---

# Onboard a user

This guide is intended for banks that want to add Transfiya as a real-time payment method for onboarding new users.

A user is represented by a wallet and signer/s within TransfiYa. Specifically the wallet represents a person while the signer represents a persons account.

It is necessary to onboard an user to create the wallet and signer needed to make transactions  in TransfiYa through the bridge.

To onboard a user, simply use the rest API call

```bash
POST https://<baseURL>/api/bridge/v2/onboard
```

The data necessary to onboard the user varies from bank to bank. Some examples of POST request body look like this:

```json
{
    "document": "9013980694",
    "account": "291003695",
    "documentType": "CC",
    "accountType": "PERSON"
}
```

and this:

```json
{
    "phoneNumber": "3777000004",
    "pin": "1111"
}
```

The response of the rest API call is a JSON with the information of the onboarded user including the newly created wallet and signer.

```json
{
    "accountNumber": "291003695",
    "walletHandle": "$573138100809",
    "signerHandle": "wbrPVwD3buStshp6M8hrXhTWE7BDFxp46b",
    "publicKey": "0427c916df146504826102b2ca84a2c7928bcd7871bfd046cadcc3993e56afbe8a3df24f7184494bca365742dcb706cf2ef09880b28724331e52623b7eca065678",
    "privateKey": "d5cf31a35d6307e57c1bc95c6869e7b8ec438b7b952bdae8ebdacecaec86dbaca99fa5ec31d4e703a1e0da13beab8062de31e9e0fd3b4b89ebc2df96e57ac875a00450421463c3eab835af342abd8de2",
    "scheme": "ecdsa-ed25519",
    "deleted": null,
    "id": 5,
    "created": "2023-03-01T14:42:42.618Z"
}
```

{% hint style="info" %}
If a wallet already exists with the given phone number, a new signer will be created for the account and assigned to the existing wallet.
{% endhint %}

If the account needs to be canceled or flagged as inactive it is necessary to remove the signer from the wallet.

To remove a signer from a wallet use the rest API call:

```bash
DELETE https://<baseURL>/api/accounts/:walletHandle/wallets/signers/:signerHandle
```

This endpoint will unbind the specified signer from the wallet and soft delete the signer from the bridge so no money can be sent to the inactive account througth TransfiYa.

{% hint style="warning" %}
Once a signer has been removed it is not possible to onboard the corresponding account again
{% endhint %}
