# How to create new anchor

Onboarding is the process that allows the creation of a user into Transfiya's Federated Directory, once the Directorio Centralizado (DICE) comes into place, the same endpoints will be reused

## When to create new anchors

There are two cases where anchors should be onboarded:

1. **New user:** First-time users that have not used Transfiya yet, and do not have a **signer**
2. **Existing user:** The user already used Transfiya in the past, and needs to update their **signer** to support multi anchors flows

### New user flow

```mermaid
sequenceDiagram
    participant u as User
    participant b as Bank
    participant br as Bridge
    participant t as Transfiya

    u->>b: Links an account to a key
    b->>br: NEW_SIGNER onboard request
    br->>t: Creates new signer
    t->>br: Successful registration
    br->>br: Store signer credentials
    br->>b: Responds with signer handle
    b->>b: Saves signer information
    b->>u: Registration successful
    b->>br: Send timestamps



```

The following example onboards the user to a new regulatory standard while creating a new account and signer on Minka.

```javascript
POST /api/anchors/onboard
{
    "bankAccountNumber": "291003397",
    "bankAccountType": "SVGS",
    "bankId": "1233",
    "identification": "myidentification",
    "proprietary": "CE",
    "mobile": "573140021847",
    "aliasType": "PHONE",
    "aliasValue": "3120131847",
    "mergeStrategy": "NEW_SIGNER",
    "firstName": "John",
    "lastName": "Doe",
    "targetSpbviCode": "TFY", // possible values: "TFY", "SRV", "ENT," "CRB", "VIS"
    "consented": "2025-03-05T16:04:00.299Z",
    "received": "2025-04-07T14:04:00.299-05:00", // Moment when a participant received a user's request to join.
    "dispatched": "2025-04-07T14:04:00.299-05:00" // Moment when a participant send the request to Federated Directory
}
```

The response from this request will be information about the onboarded account. The signer handle from the response should be saved for future reference and queries.

{% hint style="info" %}
&#x20;if the desired effect is to create a new signer for an already onboarded user, `mergeStrategy`with a value `NEW_SIGNER`should be provided
{% endhint %}

{% hint style="info" %}
It is recommended to save the signer and wallet reference of existing users before onboarding, especially if `NEW_SIGNER`is provided. It could be used for historical queries after regulatory update
{% endhint %}

The bank needs to make an additional call after the creation operation was completed:

```javascript
POST /api/anchors/onboard/:signerHandle/timestamps
{
    received: "2024-10-11T11:59:22.241-05:00",
    dispatched: "2024-10-11T11:59:22.517-05:00"
}
```

The timestamp fields sent at this specific point are:

* `received` : is a timestamp of exact time when the bank has received an answer from the federated directory.
* `dispatched` : is a timestamp of exact time when the bank has sent the answer to the client.

### What happens on minka side

* new signer and account are open on Minka
* key is created in DICE
