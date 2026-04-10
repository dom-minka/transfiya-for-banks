# How to retrieve an anchor

Transfiya corresponds anchors as signers. To get details for a anchor, two lookup endpoints are exposed, where signers are searched based on the references

### Lookup by alias value

This endpoint is useful to know if specific `aliasValue`that is trying to be onboarded already exists.

#### Request

Following example will lookup if a anchor with alias value 3120131847 exists

```javascript
POST /api/anchors/lookup/3120131847
{
    "received": "2025-04-07T14:04:00.299-05:00", //The participant receives the key resolution request from the originator.
    "dispatched": "2025-04-07T14:04:00.299-05:00" //The participant sends the key resolution request to the federated directory.
}
```

Alias value looked up is sent in the URL. It represents the value of the anchor of the user, such as phone number, email, alphanumeric, etc. `received` and `dispatched` params are required by regulation and will be forwarded to DICE on lookup.

{% hint style="info" %}
If signer is found (already registered), it will be returned in the response. If the signer is not registered, the endpoint will return `121` (not found) error.
{% endhint %}



After receiving the response, regardless of whether it's successful or not, the bank must make a second call, sending 2 new timestamps:

```javascript
POST /api/anchors/lookup/:requestId/timestamps
{
    received: "2024-10-11T11:59:22.241-05:00",
    dispatched: "2024-10-11T11:59:22.517-05:00"
}
```

The meaning of the three fields mentioned here is:

* `requestId` : is a part of the response from the initial request. When the anchor was not found, this value will be inside the error object: `error.details.requestId`
* `received` : is a timestamp of exact time when the bank has received an answer from the federated directory.
* `dispatched`: is a timestamp of exact time when the bank has sent the answer to the client.

### Account lookup

This endpoint is useful in case the bank needs to fetch some properties for the account that are needed for the onboarding flow. It returns accounts that are connected to sent references.

Example use cases:

* Check if the account number already has an account in Minka, and is it compliant with the new regulatory standard
* The signer handle is not saved, but is required for some flow. Fetch it either by wallet handle or account number

{% hint style="info" %}
This endpoint works with the bridge's database, and searches for onboarded accounts. It should be used for fetching data of existing users, or confirming that those users are onboarded. It is not intended for key lookup in DICE system.
{% endhint %}



#### Request

The following request will find the account connected to a signer handle:

```javascript
POST /api/accounts/lookup
{
    "signerHandle": "wLUMibsmgYESVGtx7xFtNjocRk5iDyNN8s"
}
```

{% hint style="info" %}
While all the params are optional, at least one param needs to be sent
{% endhint %}

{% hint style="info" %}
If multiple params are sent, an OR operation is applied for multiple conditions
{% endhint %}

In response, a list of account details will be sent. _Ideally, only one account would be onboarded matching these conditions. However, this is not a guarantee, since multiple onboarding requests could have been made for the same account number._

{% hint style="info" %}
Bank should always save signer handle for the accounts, to be able to fetch data about it from Minka
{% endhint %}
