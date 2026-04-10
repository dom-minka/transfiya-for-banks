---
description: Actions belonging to the bridge for a selected timeframe
---

# Get actions

This guide is intended for banks that want to add Transfiya as a real-time payment method to get a list of actions (Core movements) from TransfiYa through the.

To get the bridge actions simply use the rest API call, with the date and pagination filters.

```
GET https://<baseUrl>/api/bridge/v2/actions?from=2022-10-09&to=2023-10-18&pagenum=1&pagesize=50
```

{% hint style="info" %}
For more information about the API call go to the [api-reference.md](../references/api-reference.md "mention") -> **Get a list of actions filtered by date**
{% endhint %}

The request will return a paginated list of all actions between the specified dates. It is possible to navigate through the result pages with the query params `pagenum` and `pagesize`.

<details>

<summary>Response example</summary>

```
{
    "entities": [
        {
            "actionId": "7e6ef20d-ec5c-49c7-bc5e-69621a22d3a5",
            "transferId": "fYZGMQJ4jU9nOjK6C",
            "sourceSigner": "wTKeMCgKZS4ytpXVnr4KhtggwDKuhiUcee",
            "sourceWallet": "$coopcentral",
            "targetSigner": "waYNqBm9D3G3uEKaumbgcs8rjABPMoGuce",
            "targetWallet": "$573888100809",
            "type": "UPLOAD",
            "date": "2023-09-28T19:11:18.053Z",
            "amount": "0.01",
            "error": {
                "code": 0,
                "message": "Success"
            }
        }
    ],
    "pagination": {
        "totalResults": 1,
        "pageNum": "1",
        "pageSize": "50"
    },
    "error": {
        "code": 0,
        "message": "Success"
    }
}
```

</details>

The actions returned correspond to all debits and credits done between the bridge and the bank core.

Each action returned has a transferId which can be used to map and reference each created transfer. With that reference, it is possible to cross-reference and conciliate all the movements done in TransfiYa and the financial institution.

It is also possible to get actions directly mapped to the transfers by using the rest API call for transfers/actions

```
GET https://<baseUrl>/api/bridge/v2/transfers/actions?from=2022-10-09&to=2023-10-18&pagenum=1&pagesize=50
```

The endpoint will list all the transfers within those dates and the corresponding actions linked to each transfer.
