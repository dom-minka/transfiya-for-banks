---
hidden: true
---

# How to migrate an existing signer

Onboarding is the process that allows the creation of a user into the Federated Directory of ACH and eventually in the Centralized Directory (DICE).

## When to migrate existing keys

If the user was already onboarded  previously, and had a signer in Transfiya, it is possible to reuse that signer and update it to a regulatory standard, instead of creating a new one.

This allows users to continue using existing Transfiya signers, and register appropriate keys to the DICE system. If the signer is reused, migration should be easier for the user, as all the historical data should still be linked to that signer.

If the existing user has not already undergone the new regulatory onboarding process, one must be triggered.

### How to trigger onboarding

The following example onboards a user to a new regulatory standard while reusing an existing account and signer on Minka.

```
POST /api/anchors/onboard
{
    "bankAccountNumber": "291003397",
    "bankAccountType": "SVGS",
    "bankId": "1233",
    "identification": "myidentification",
    "proprietary": "CE",
    "phoneNumber": "573140021847",
    "aliasType": "PHONE",
    "aliasValue": "3120131847",
    "mergeStrategy": "UPDATE_SIGNER",
    "existingSignerHandle": "wVQcDXpDft32bJiNDwf3WpkjjoADwWnXEY",
    "firstName": "John",
    "lastName": "Doe",
    "consented": "2025-03-05T16:04:00.299Z",
    "received": "2025-04-07T14:04:00.299-05:00",
    "dispatched": "2025-04-07T14:04:00.299-05:00"
}
```

**Note:** if desired effect is to reuse existing signer of already onboarded user, `mergeStrategy`with value `UPDATE_SIGNER`should be provided, and `existingSignerHandle`should be provided

{% hint style="info" %}
Reusing an existing signer is never guaranteed, since some users may not match (see matching process below). It is recommended to always save the existing and updated signer reference. \
TherResponse param `signerHandle`signals the signer that is used for that account.
{% endhint %}

#### How to know if the existing user has already undergone regulatory onboarding?

If the existing user was already onboarded and is compliant with the regulation, regulated onboarding should not be triggered. At the start, this will apply to no user, but later it might get tricky to know whether to trigger onboarding. Here are two approaches&#x20;

1. Save this information about the user in the bank's database. After new regulated onboarding is done for the user, that user can be flagged. All users without this flag need to go through the new regulated onboarding (_recommended_)
2. Fetch user's signer from Minka, and determine if the signer follow regulated standard
   1. Fetch account details from account lookup, as described in [How to retrieve the keys](how-to-retrieve-an-anchor.md)
   2. Once the signer is fetched, its labels can be scanned. If `aliasType`and `aliasValue` labels exist, it means an account is SPI onboarded. Otherwise, SPI onboarding must be triggered for this account

### How will users be matched to existing signers

The system will try to find the account in Minka, which was already onboarded to update it. It will find it by comparing sent `existingSignerHandle`and `bankAccountNumber`. If signer handle of existing user is not saved, it can be found on [account lookup](how-to-retrieve-an-anchor.md).

{% hint style="warning" %}
Account matching these two paramethers must exist, and must not have gone trough new regulatory onboarding already.
{% endhint %}

### What happens on minka side

If the user account is not matched to an existing one, very similar to [Create key flow](how-to-create-new-anchor.md). Otherwise, if account and signer are found:

* update labels to match with SPI requirements
* unlink signer from wallet
* key is created in DICE

```mermaid
sequenceDiagram
    participant User
    participant Bank
    participant Minka
    participant DICE

    User->>Bank: Logs in into existing account
    Bank->>Minka: Lookup account to confirm user state
    Minka->>Bank: Info about existing account
    Bank->>Minka: UPDATE_SIGNER onboard request
    Minka->>Minka: Creates new signer
    Minka->>DICE: Creates new key
    Minka->>Bank: Responds with signer handle
    Bank->>Bank: Saves old and updated signer reference



```
