---
description: This page serves as a migration guide for banks to comply with SPI regulations
hidden: true
---

# SPI onboarding

This page serves as a migration guide for banks to comply with SPI regulations

> This documentation is related to parts of the system still in development and therefor volatile. While we will do our best to follow docs here, they are subject to change

In order to comply SPI regulations in Colombia (insert link), banks need to migrate all the users connected to Transiviya RTP system to use SPI-compliant aliases in centralised DICE repository.

To make this process easier, Transfiya is connected to DICE bridge, and will communicate with DICE when signers are updated or created. In order to seamlessly update or create SPI-compliant signers to Transfiya, Minka introduces SPI onboarding flow. SPI onboarding flow is designed with two goals in mind:

* Work alongside existing onboarding flow, without making breaking changes to existing onboarding endpoints
* Work in a similar way and follow similar API patterns to existing onboarding flow

In order to continue on with this guide, it is recommended to understand SPI required changes and changes to our signer data model (insert link). For this change, there are two main takeaways:

* SPI onboarded users will not have wallets attached to them in Transfiya, only signers
* Signers data model will change

#### When to trigger SPI onboarding <a href="#when-to-trigger-spi-onboarding" id="when-to-trigger-spi-onboarding"></a>

There are two usecases for which SPI onboarding needs to be triggered:

1. User is first time onboarding to Transfiya over the bank
2. User is already onboarded to Transfiya, but not for SPI regulations

The first case is easy, new users will have to go trough onboarding. But how to know if an existing user already went trough SPI onboarding process is trickier part. There are two approaches to this problem:

1. Save this information about user in the bank's database. After SPI onboarding is done for the user, that user can be flagged. All users without this flag need to go trough SPI onboarding (_recommended_)
2. Fetch user's signer from Minka, and determine if signer follow SPI standard
   1. If signer handle reference is not saved in bank's database already, it can fetched from [Get account endpoint](https://minka.gitbook.io/transfiya-for-banks/how-to/get-an-account)
      1. Note: If this is the case, that means that the bank uses wallet references instead of signer references. This will have to changes, since SPI accounts will not have wallets assigned to them. Changes to internal data structures are recommended, to save signer reference for each account
   2. When signer handle is acquired, signer details can be fetched from `GET /api/accounts/signer/:signerHandle`
   3. Once signer is fetched, it's labels can be scanned. If `aliasType`and `aliasValue` labels exist, it means a account is SPI onboarded. Otherwise, SPI onboarding must be triggered for this account

#### Trigger SPI onboard <a href="#trigger-spi-onboard" id="trigger-spi-onboard"></a>

SPI onboard is triggered by calling

Copy

```
POST /api/bridge/spi/onboard
{
    "document": "9013980694",
    "account": "291003695",
    "documentType": "CC",
    "accountType": "PERSON",
    "bankId": "123",
    "mergeStrategy": "NEW_SIGNER",
    "aliasType": "PHONE",
    "aliasValue": "99127823784"
}
```

Find exact description in the api reference. Here is a short overview of the request params:

<table><thead><tr><th width="185">Param</th><th>Required</th><th>Description</th><th>Changed</th></tr></thead><tbody><tr><td>account</td><td>Yes</td><td>maps to signer <code>bankAccountNumber</code></td><td>Yes, it is required in SPI</td></tr><tr><td>document</td><td>No</td><td>maps to signer <code>identification</code></td><td>No</td></tr><tr><td>documentType</td><td>No</td><td>maps to signer <code>proprietary</code></td><td>No</td></tr><tr><td>accountType</td><td>No</td><td>maps to signer <code>type</code></td><td>Yes, only "PERSON" is allowed for SPI</td></tr><tr><td>bankId</td><td>Yes</td><td>maps to signer <code>bankId</code></td><td>Yes, new field required by SPI</td></tr><tr><td>mergeStrategy</td><td>Yes</td><td>Read more below</td><td>Yes, new field</td></tr><tr><td>firstName</td><td>Yes</td><td>maps to signer <code>firstName</code></td><td>Yes, new field</td></tr><tr><td>secondName</td><td>No</td><td>maps to signer <code>secondName</code></td><td>Yes, new field</td></tr><tr><td>lastName</td><td>Yes</td><td>maps to signer <code>lastName</code></td><td>Yes, new field</td></tr><tr><td>secondLastName</td><td>No</td><td>maps to signer <code>secondLastName</code></td><td>Yes, new field</td></tr><tr><td>aliasType</td><td>Yes</td><td>maps to signer <code>aliasType</code>. Allowed values are PHONE, ALPHANUM, EMAIL and NRIC</td><td>Yes, new field</td></tr><tr><td>aliasValue</td><td>Yes</td><td>maps to signer <code>aliasValue</code></td><td>Yes, new field</td></tr><tr><td>phoneNumber</td><td>Yes</td><td>Phone number in the format 57XXXXXXXXXX</td><td>Yes, new field</td></tr></tbody></table>

**What happens on Minka side?**

What exactly will be done on Minka side largely depends on what is sent for the `mergeStrategy` field. The currently supported value is:

* **`NEW_SIGNER`** – The system will create a new account and signer for this account.

Banks are expected to create new signers during the onboarding process. If a user has already been onboarded in the past and there's a need to access historical data, it is advised to **store and reference the old signer** in order to retrieve past information such as transfers.

#### API changes <a href="#api-changes" id="api-changes"></a>
