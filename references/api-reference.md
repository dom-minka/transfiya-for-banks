---
description: API reference for the TransfiYa API interface
---

# API reference

An example of the request and response using the transfer object can be found here.&#x20;



{% file src="../.gitbook/assets/baas-bridge-banks.postman_collection.json" %}
Bridge api postman collection
{% endfile %}

{% file src="../.gitbook/assets/baas-bridge-env-vars.json" %}
env vars template
{% endfile %}

## Generate bank access token

<mark style="color:green;">`POST`</mark> `https://<baseUrl>/login`

#### Request Body

| Name                                       | Type   | Description             |
| ------------------------------------------ | ------ | ----------------------- |
| username<mark style="color:red;">\*</mark> | String | Bank username for login |
| password<mark style="color:red;">\*</mark> | String | Bank user password      |

{% tabs %}
{% tab title="200: OK Successfull token generation" %}
```
RESPONSE 200 LOGGED IN
NO ERROR
STATUS: LOGGED IN

{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJoYW5kbGUiOiJNaW5rYSIsImNsaWVudElkIjoiNzk1ZjY5NWU1NjkwZDIxZGRjNmJkNmI1MGUwMzEwMDQiLCJpYXQiOjE2ODc5ODQ4MzksImV4cCI6MTY4Nzk4ODQzOX0.TVqs1xdPgocMWq4M-rjjy3RhED3EtgJZmZgBngUHVcw",
    "expiry": "1h"
}

```
{% endtab %}

{% tab title="401: Unauthorized Invalid credentials" %}
```
RESPONSE 401 INVALID CREDENTIALS
ERROR
STATUS: NOT LOGGED IN

{
    "error": {
        "code": 101,
        "message": "Invalid credentials"
    }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location 'https://<baseUrl>/login' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'username=username@minka.io' \
--data-urlencode 'password=thisispassword'
```

</details>



## Generate business access token

<mark style="color:green;">`POST`</mark> `https://<baseUrl>/transfiya/oauth/token`

#### Request Body

| Name                                             | Type   | Description                   |
| ------------------------------------------------ | ------ | ----------------------------- |
| client\_id<mark style="color:red;">\*</mark>     | String | client Id of the business     |
| client\_secret<mark style="color:red;">\*</mark> | String | client secret of the business |

{% tabs %}
{% tab title="201: Created A successful Token generation" %}
<pre class="language-json"><code class="lang-json">RESPONSE 200 LOGGED IN
NO ERROR
STATUS: LOGGED IN

<strong>{
</strong>    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJoYW5kbGUiOiJNaW5rYSIsImNsaWVudElkIjoiNzk1ZjY5NWU1NjkwZDIxZGRjNmJkNmI1MGUwMzEwMDQiLCJpYXQiOjE2ODc5ODQ4MzksImV4cCI6MTY4Nzk4ODQzOX0.TVqs1xdPgocMWq4M-rjjy3RhED3EtgJZmZgBngUHVcw",
    "expiry": "1h"
}

</code></pre>
{% endtab %}

{% tab title="401: Unauthorized Incorrect credentials" %}
```json

RESPONSE 401 ERROR, UNAUTHORIZED
ERROR 101
VALIDATION ERROR, INVALID CREDENTIALS
{
    "error": {
        "code": 101,
        "message": "Invalid credentials"
    }
}

```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash

curl --location --request POST '<baseUrl>/transfiya/oauth/token' 


--header 'Content-Type: application/json'
--data '{
    client_id=8c0c2DFb45B22536090Cc1e369AE9FGa,
    client_secret=2aFd49E742fE4e9691A66cDCe98E63A8bb5E767A1De40AV2
    }'
```

</details>



## Onboard new user

<mark style="color:green;">`POST`</mark> `https://<baseURL>/api/bridge/v2/onboard`

#### Headers

| Name                                        | Type   | Description              |
| ------------------------------------------- | ------ | ------------------------ |
| x-api-key<mark style="color:red;">\*</mark> | String | Bank integration api key |

#### Request Body

| Name                                           | Type   | Description                                                                                 |
| ---------------------------------------------- | ------ | ------------------------------------------------------------------------------------------- |
| document<mark style="color:red;">\*</mark>     | String | Document number of the user                                                                 |
| documentType<mark style="color:red;">\*</mark> | String | <p>Document type of the user:<br>['CC', 'CE', 'PA', 'TI', 'NUIP', 'NIT', 'OTR' (other)]</p> |
| account<mark style="color:red;">\*</mark>      | String | Bank account number                                                                         |
| accountType<mark style="color:red;">\*</mark>  | String | type of the account to be onboarded \['BUSINESS','PERSON']                                  |

{% tabs %}
{% tab title="200: OK User onboarded" %}
```json
RESPONSE 200 ONBOARDED
NO ERROR
STATUS: ONBOARDED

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
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```powershell
curl --location --post 'https://<baseUrl>/api/bridge/v2/onboard'
--header 'x-api-key: <bank_api_key>'
--header 'Content-Type: application/json'
--data '{
    "document": "9013980694",
    "account": "291003675",
    "documentType": "N",
    "accountType": "PERSON"
}'
```

</details>



## Create business credentials

<mark style="color:green;">`POST`</mark> `https://<baseURL>/api/business`

#### Request Body

| Name                                     | Type   | Description     |
| ---------------------------------------- | ------ | --------------- |
| handle<mark style="color:red;">\*</mark> | String | Business handle |
| wallet<mark style="color:red;">\*</mark> | String | Wallet handle   |
| signer<mark style="color:red;">\*</mark> | String | Signer handle   |

{% tabs %}
{% tab title="200: OK Business Created" %}
```json
RESPONSE 201 CREATED
NO ERROR
STATUS: CREATED

{
    "id": 7,
    "handle": "$bank.business",
    "apiKey": "d582f1f76ab48b7b445ff2bf6b20fa048a8cf68d81d41b0190c8e4ba",
    "clientId": "1d47910270abc02aeaee5f161b0a68ff",
    "clientSecret": "25254637a6d6abf6b1714ad4b6a779a56b7806ee42b1ed16",
    "wallet": "$573138100809",
    "signer": "wbrPVwD3buStshp6M8hrXhTWE7BDFxp46b",
    "created": "2023-08-30T20:56:57.997Z"
}
```
{% endtab %}

{% tab title="400: Bad Request Missing parameter" %}
```json
RESPOSNE 400 ERROR
MISSING WALLET
STATUS: ERROR

{
    "error": {
        "code": 23502,
        "message": "null value in column \"wallet\" of relation \"business\" violates not-null constraint"
    }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request POST 'https://<baseUrl>/api/businesses' 
--header 'Authorization: Bearer <auth_token>' \
--header 'Content-Type: application/json' 
--data '{
    "handle": "bankCredential",
    "wallet": "$573138100809",
    "signer": "wbrPVwD3buStshp6M8hrXhTWE7BDFxp46b"
}'
```

</details>



## Create a new payment transfer

<mark style="color:green;">`POST`</mark> `https://<baseURL>/transfiya/v2/transfers`

The transfer object POST uses a body to share the parameters.&#x20;

#### Headers

| Name                                            | Type   | Description              |
| ----------------------------------------------- | ------ | ------------------------ |
| Authorization<mark style="color:red;">\*</mark> | String | JWT access token         |
| x-api-key<mark style="color:red;">\*</mark>     | String | Bank integration api key |

#### Request Body

| Name                                                                    | Type         | Description                                                                                                                                                                                                                                                                                                         |
| ----------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| source<mark style="color:red;">\*</mark>                                | String (64)  | Source wallet or signer of the transfer.                                                                                                                                                                                                                                                                            |
| target<mark style="color:red;">\*</mark>                                | String (64)  | Target wallet or signer of the transfer.                                                                                                                                                                                                                                                                            |
| amount<mark style="color:red;">\*</mark>                                | String (17)  | Amount of the transfer.                                                                                                                                                                                                                                                                                             |
| symbol<mark style="color:red;">\*</mark>                                | String (16)  | <p>Currency of the transfer. <br>Default "tin".</p>                                                                                                                                                                                                                                                                 |
| labels.type<mark style="color:red;">\*</mark>                           | String (16)  | <p>Type of the transfer.<br>[SEND,REQUEST]</p>                                                                                                                                                                                                                                                                      |
| labels.domain<mark style="color:red;">\*</mark>                         | String (64)  | The network you are sending the money too. Default "tin"                                                                                                                                                                                                                                                            |
| labels.description<mark style="color:red;">\*</mark>                    | String (255) | Description of the transfer                                                                                                                                                                                                                                                                                         |
| labels.tx\_id                                                           | String (35)  | Unique transaction id. Needs to be unique to avoid duplicate transfers                                                                                                                                                                                                                                              |
| labels.idQr                                                             | String       | <p>Optional.</p><p>It corresponds to the QR ID assigned by the Entity that generated the QR. The construction of this field must be the concatenation of the value of the “data” field (subtag 00) and the value of the “data” field (subtag 01).</p><p><br></p><p>Example: CO.COM.ACH.TRXID6A1AB61E0E8ADAB4BB9</p> |
| labels.sourceChannel<mark style="color:red;">\*</mark>                  | String (3)   | <p>Original channel source. <br>APP: Mobile App<br>WEB: Web Site<br>WTP: WhatsApp<br>FBK: Facebook<br>OTR: Other channel</p>                                                                                                                                                                                        |
| labels.transactionPurpose<mark style="color:red;">\*</mark>             | String (64)  | <p>Transaction purpose code.<br>[TRANSFER,ONBOARDING,PAYMENT]</p>                                                                                                                                                                                                                                                   |
| labels.numberOfTransactions<mark style="color:red;">\*</mark>           | String (34)  | <p>Indicates the total number transfers sent. <br>Default "1"</p>                                                                                                                                                                                                                                                   |
| labels.deviceFingerPrint<mark style="color:red;">\*</mark>              | String       | Information about the device that generates the transfer                                                                                                                                                                                                                                                            |
| labels.deviceFingerPrint.mobileDevice<mark style="color:red;">\*</mark> | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.city<mark style="color:red;">\*</mark>         | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.country                                        | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.ipAddress<mark style="color:red;">\*</mark>    | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.hash<mark style="color:red;">\*</mark>         | String       | Id of the device                                                                                                                                                                                                                                                                                                    |
| labels.deviceFingerPrint.operator<mark style="color:red;">\*</mark>     | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.model<mark style="color:red;">\*</mark>        | String       |                                                                                                                                                                                                                                                                                                                     |
| labels.deviceFingerPrint.SIMCardId                                      | String       |                                                                                                                                                                                                                                                                                                                     |

{% tabs %}
{% tab title="201: Created A successful SEND transfer." %}
```json
RESPONSE 201 CREATED
NO ERROR
STATUS: CREATED

{
    "transferId": "NBz0r0XAGlya1oyKg",
    "source": "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
    "target": "$573002414263",
    "symbol": "$tin",
    "amount": "200000.00",
    "labels": {
        "description": "Loan 6676532982",
        "domain": "tin",
        "type": "SEND",
        "sourceChannel": "WTP",
        "tx_id": "1234567890",
        "idQr":"CO.COM.ACH.TRXID6A1AB61E0E8ADAB4BB9",
        "invoiceId": "6676532982",
        "invoiceDetail": "23412342134",
        "transactionPurpose": "PAYMENT",
        "numberOfTransactions": "1",
        "tx_ref": "NBz0r0XAGlya1oyKg",
        "flowId": "NBz0r0XAGlya1oyKg",
        "status": "CREATED",
        "created": "2022-03-16T18:03:27-05:00",
        "updated": "2022-03-16T18:03:27-05:00"
    },
    "snapshot": null,
    "_auth": {
        "owner": "lTmBEuI6uhvdANiH9ji3",
        "realm": "organization",
        "domain": "$tin",
        "organization": "lTmBEuI6uhvdANiH9ji3"
    },
    "error": {
        "code": 0,
        "message": "Success"
    }
}
```
{% endtab %}

{% tab title="400: Bad Request Validation error example" %}
```json
RESPONSE 400 ERROR, BAD REQUEST
ERROR 118
VALIDATION ERROR, TRANSFER NOT CREATED

{
    "error": {
        "code": 118,
        "message": "Flow name not found in tin domain"
    }
}
```
{% endtab %}

{% tab title="400: Bad Request A transfer rejected by the target bank or user. " %}
```json
RESPONSE 400 BAD REQUEST
ERROR 400
STATUS: REJECTED

{
    "transferId": "NBz0r0XAGlya1oyKg",
    "source": "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
    "target": "$573002414263",
    "symbol": "$tin",
    "amount": "200000.00",
    "labels": {
        "hash": "PENDING",
        "type": "SEND",
        "tx_id": "1234567890",
        "domain": "tin",
        "flowId": "NBz0r0XAGlya1oyKg",
        "status": "REJECTED",
        "tx_ref": "NBz0r0XAGlya1oyKg",
        "created": "2022-03-16T18:03:29-05:00",
        "updated": "2022-03-16T18:03:32-05:00",
        "invoiceId": "6676532982",
        "description": "Loan 6676532982",
        "invoiceDetail": "23412342134",
        "sourceChannel": "WTP",
        "transactionPurpose": "PAYMENT",
        "numberOfTransactions": "1"
    },
    "snapshot": {
        "source": {
            "signer": {
                "handle": "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
                "labels": {
                    "mobile": "570009990001",
                    "created": "2022-03-16T18:01:05-05:00",
                    "bankName": "Banco Rojo",
                    "bankBicfi": "7095",
                    "createdBy": "lTmBEuI6uhvdANiH9ji3",
                    "routerFormat": "ISO20022",
                    "identification": "1010101010",
                    "bankAccountType": "SVGS",
                    "routerReference": "$bancorojo",
                    "bankAccountNumber": "12345654321",
                    "countryOfResidence": "CO"
                }
            },
            "wallet": {
                "handle": "$570009990001",
                "labels": {
                    "type": "BUSINESS",
                    "created": "2022-03-16T18:01:29-05:00",
                    "updated": "2022-03-16T18:02:14-05:00",
                    "channelSms": "570009990001"
                },
                "signer": [
                    "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
                ],
                "default": "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
            }
        },
        "symbol": {
            "signer": {
                "handle": "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d",
                "labels": {
                    "created": "2018-10-19T20:23:22.041Z",
                    "createdBy": "ZhrQA3vcm17h2RRO4LrJ"
                }
            },
            "wallet": {
                "handle": "$tin",
                "labels": {
                    "type": "symbol",
                    "created": "2018-10-19T20:22:48.350Z",
                    "updated": "1970-01-01T15:38:20-05:00"
                },
                "signer": [
                    "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
                ],
                "default": "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
            }
        },
        "target": {
            "signer": {},
            "wallet": {
                "handle": "$573002414263",
                "labels": {
                    "type": "PERSON",
                    "created": "2022-03-16T16:31:49-05:00",
                    "updated": "2022-03-16T16:59:55-05:00",
                    "channelSms": "573002414263"
                },
                "signer": [
                    "wToin6NqnZGUiXPMmzQ8Qb55LJXTSLXY2H"
                ]
            }
        }
    },
    "_auth": null,
    "error": {
        "code": 400,
        "message": "Bank API error"
    }
}
```
{% endtab %}

{% tab title="201: Created A succesful REQUEST transfer" %}
```json
RESPONSE 201 CREATED
NO ERROR
STATUS: CREATED

{
    "transferId": "NBz0r0XAGlya1oyKg",
    "source": "$573002414263",
    "target": "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
    "symbol": "$tin",
    "amount": "200000.00",
    "labels": {
        "description": "Electricity bill payment",
        "domain": "tin",
        "type": "REQUEST",
        "sourceChannel": "WTP",
        "tx_id": "1234567890",
        "invoiceId": "6676532982",
        "invoiceDetail": "23412342134",
        "transactionPurpose": "PAYMENT",
        "numberOfTransactions": "1",
        "tx_ref": "NBz0r0XAGlya1oyKg",
        "flowId": "NBz0r0XAGlya1oyKg",
        "status": "CREATED",
        "created": "2022-03-16T18:03:27-05:00",
        "updated": "2022-03-16T18:03:27-05:00"
    },
    "snapshot": null,
    "_auth": {
        "owner": "lTmBEuI6uhvdANiH9ji3",
        "realm": "organization",
        "domain": "$tin",
        "organization": "lTmBEuI6uhvdANiH9ji3"
    },
    "error": {
        "code": 0,
        "message": "Success"
    }
}
```
{% endtab %}

{% tab title="429: Too Many Requests Too many requests" %}
```
RESPONSE 429 RATE LIMIT
RATE LIMIT ERROR

{
  "error": {
    "code": 144,
    "message": "Too many requests"
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request POST '<baseUrl>/transfiya/v2/transfers' 
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
--data '{
    "source": "<businessSigner>",    
    "target": "$573051004402",    
    "symbol": "$tin",    
    "amount": "0.01",    
    "labels": {        
        "type": "SEND",        
        "description": "Send ",        
        "domain": "tin",              
        "tx_id": "<txId>"
        "numberOfTransactions": "1",
        "sourceChannel": "OTR",
        "transactionPurpose": "TRANSFER"   
    }}'

```



</details>



## Get a status of a specific transfer using transferId

<mark style="color:blue;">`GET`</mark> `https://<baseURL>/transfiya/v2/transfers/:transferId`

#### Path Parameters

| Name                                         | Type   | Description         |
| -------------------------------------------- | ------ | ------------------- |
| transferId<mark style="color:red;">\*</mark> | String | Transfer identifier |

{% tabs %}
{% tab title="200: OK Status pending" %}
```json
RESPONSE 200 OK
NO ERROR
STATUS: PENDING

{
   "entities":[
      {
         "transferId":"NBz0r0XAGlya1oyKg",
         "source":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
         "target":"$573002414263",
         "symbol":"$tin",
         "amount":"200000.00",
         "labels":{
            "hash":"PENDING",
            "type":"SEND",
            "tx_id":"1234567890",
            "idQr":"CO.COM.ACH.TRXID6A1AB61E0E8ADAB4BB9",
            "domain":"tin",
            "flowId":"NBz0r0XAGlya1oyKg",
            "status":"PENDING",
            "tx_ref":"NBz0r0XAGlya1oyKg",
            "created":"2022-03-16T18:03:29-05:00",
            "updated":"2022-03-16T18:03:32-05:00",
            "invoiceId":"6676532982",
            "description":"Loan 6676532982",
            "invoiceDetail":"23412342134",
            "sourceChannel":"WTP",
            "deviceFingerPrint":{
               "city":"Bogotá",
               "hash":"26fff5af6441f8e15a71e8d62c361714484b1b308c99e8eb68ca85e2a7e0dc58",
               "model":"Huawei Mate 20 Pro",
               "country":"Colombia",
               "operator":"Bharti Airtel Limited",
               "SIMCardId":"8991101200003204510",
               "ipAddress":"2001:0db8:85a3:0000:0000:8a2e:0370:7334",
               "mobileDevice":"990000862471854"
            },
            "transactionPurpose":"PAYMENT",
            "numberOfTransactions":"1"
         },
         "snapshot":{
            "source":{
               "signer":{
                  "handle":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
                  "labels":{
                     "mobile":"570009990001",
                     "created":"2022-03-16T18:01:05-05:00",
                     "bankName":"Banco Rojo",
                     "bankBicfi":"7095",
                     "createdBy":"lTmBEuI6uhvdANiH9ji3",
                     "routerFormat":"ISO20022",
                     "identification":"1010101010",
                     "bankAccountType":"SVGS",
                     "routerReference":"$bancorojo",
                     "bankAccountNumber":"12345654321",
                     "countryOfResidence":"CO"
                  }
               },
               "wallet":{
                  "handle":"$570009990001",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T18:01:29-05:00",
                     "updated":"2022-03-16T18:02:14-05:00",
                     "channelSms":"570009990001"
                  },
                  "signer":[
                     "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
                  ],
                  "default":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
               }
            },
            "symbol":{
               "signer":{
                  "handle":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d",
                  "labels":{
                     "created":"2018-10-19T20:23:22.041Z",
                     "createdBy":"ZhrQA3vcm17h2RRO4LrJ"
                  }
               },
               "wallet":{
                  "handle":"$tin",
                  "labels":{
                     "type":"symbol",
                     "created":"2018-10-19T20:22:48.350Z",
                     "updated":"1970-01-01T15:38:20-05:00"
                  },
                  "signer":[
                     "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
                  ],
                  "default":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
               }
            },
            "target":{
               "signer":{
                  
               },
               "wallet":{
                  "handle":"$573002414263",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T16:31:49-05:00",
                     "updated":"2022-03-16T16:59:55-05:00",
                     "channelSms":"573002414263"
                  },
                  "signer":[
                     "wToin6NqnZGUiXPMmzQ8Qb55LJXTSLXY2H"
                  ]
               }
            }
         },
         "_auth":null,
         "error":{
            "code":0,
            "message":"Success"
         }
      }
   ],
   "pagination":{
      "pageNum":"0",
      "pageSize":"50",
      "totalResults":1
   },
   "error":{
      "code":0,
      "message":"Success"
   }
}
```
{% endtab %}

{% tab title="200: OK Status completed" %}
```json
RESPONSE 200 OK
NO ERROR
STATUS: PENDING

{
   "entities":[
      {
         "transferId":"NBz0r0XAGlya1oyKg",
         "source":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
         "target":"$573002414263",
         "symbol":"$tin",
         "amount":"200000.00",
         "labels":{
            "hash":"PENDING",
            "type":"SEND",
            "tx_id":"1234567890",
            "domain":"tin",
            "flowId":"NBz0r0XAGlya1oyKg",
            "status":"PENDING",
            "tx_ref":"NBz0r0XAGlya1oyKg",
            "created":"2022-03-16T18:03:29-05:00",
            "updated":"2022-03-16T18:03:32-05:00",
            "invoiceId":"6676532982",
            "description":"Loan 6676532982",
            "invoiceDetail":"23412342134",
            "sourceChannel":"WTP",
            "deviceFingerPrint":{
               "city":"Bogotá",
               "hash":"26fff5af6441f8e15a71e8d62c361714484b1b308c99e8eb68ca85e2a7e0dc58",
               "model":"Huawei Mate 20 Pro",
               "country":"Colombia",
               "operator":"Bharti Airtel Limited",
               "SIMCardId":"8991101200003204510",
               "ipAddress":"2001:0db8:85a3:0000:0000:8a2e:0370:7334",
               "mobileDevice":"990000862471854"
            },
            "transactionPurpose":"PAYMENT",
            "numberOfTransactions":"1"
         },
         "snapshot":{
            "source":{
               "signer":{
                  "handle":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
                  "labels":{
                     "mobile":"570009990001",
                     "created":"2022-03-16T18:01:05-05:00",
                     "bankName":"Banco Rojo",
                     "bankBicfi":"7095",
                     "createdBy":"lTmBEuI6uhvdANiH9ji3",
                     "routerFormat":"ISO20022",
                     "identification":"1010101010",
                     "bankAccountType":"SVGS",
                     "routerReference":"$bancorojo",
                     "bankAccountNumber":"12345654321",
                     "countryOfResidence":"CO"
                  }
               },
               "wallet":{
                  "handle":"$570009990001",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T18:01:29-05:00",
                     "updated":"2022-03-16T18:02:14-05:00",
                     "channelSms":"570009990001"
                  },
                  "signer":[
                     "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
                  ],
                  "default":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
               }
            },
            "symbol":{
               "signer":{
                  "handle":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d",
                  "labels":{
                     "created":"2018-10-19T20:23:22.041Z",
                     "createdBy":"ZhrQA3vcm17h2RRO4LrJ"
                  }
               },
               "wallet":{
                  "handle":"$tin",
                  "labels":{
                     "type":"symbol",
                     "created":"2018-10-19T20:22:48.350Z",
                     "updated":"1970-01-01T15:38:20-05:00"
                  },
                  "signer":[
                     "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
                  ],
                  "default":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
               }
            },
            "target":{
               "signer":{
                  
               },
               "wallet":{
                  "handle":"$573002414263",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T16:31:49-05:00",
                     "updated":"2022-03-16T16:59:55-05:00",
                     "channelSms":"573002414263"
                  },
                  "signer":[
                     "wToin6NqnZGUiXPMmzQ8Qb55LJXTSLXY2H"
                  ]
               }
            }
         },
         "_auth":null,
         "error":{
            "code":0,
            "message":"Success"
         }
      }
   ],
   "pagination":{
      "pageNum":"0",
      "pageSize":"50",
      "totalResults":1
   },
   "error":{
      "code":0,
      "message":"Success"
   }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request GET '<baseUrl>/transfiya/v1/wallet/:walletHandle/signers'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
```

</details>



## Get account details

<mark style="color:blue;">`GET`</mark> `https://<baseUrl>/api/accounts/:walletHandle`

#### Path Parameters

| Name                                           | Type   | Description          |
| ---------------------------------------------- | ------ | -------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet |

{% tabs %}
{% tab title="200: OK Successful retrieval of the account details" %}
```json
RESPONSE 200 OK
NO ERROR

{
    "wallet": {
        "handle": "$573888100809"
    },
    "accounts": [
        {
            "accountNumber": "291003695",
            "signer": {
                "handle": "waYNqBm9D3G3uEKaumbgcs8rjABPMoGuce",
                "isDefault": false
            }
        }
    ]
}
```
{% endtab %}

{% tab title="404: Not Found Account not found" %}
```json
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request GET '<baseUrl>/api/accounts/:walletHandle'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
```

</details>



## Get a list of transfers from a wallet

<mark style="color:blue;">`GET`</mark> `https://<baseUrl>/api/accounts/:walletHandle/transfers`

Paginated list of transactions for a given wallet

#### Path Parameters

| Name                                           | Type   | Description                   |
| ---------------------------------------------- | ------ | ----------------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet to query |

#### Query Parameters

| Name         | Type   | Description                                                                             |
| ------------ | ------ | --------------------------------------------------------------------------------------- |
| pageSize     |        | Amount of transactions per page                                                         |
| status       | String | <p>Transfer status for query<br>[INITIATED,PENDING,CREATED,ACCEPTED,REJECTED,ERROR]</p> |
| page         | String | Page number to retrieve                                                                 |
| signerHandle | String | Handle of the specific signer to query                                                  |
| from         | String | Start date filter (YYYY-MM-DD)                                                          |
| to           | String | End date filter (YYYY-MM-DD)                                                            |

{% tabs %}
{% tab title="200: OK Succesful list of transfers" %}
```json
RESPONSE 200 OK
NO ERROR
STATUS: OK

{
   "entities":[
      {
         "transferId":"NBz0r0XAGlya1oyKg",
         "source":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
         "target":"$573002414263",
         "symbol":"$tin",
         "amount":"200000.00",
         "labels":{
            "hash":"PENDING",
            "type":"SEND",
            "tx_id":"1234567890",
            "domain":"tin",
            "flowId":"NBz0r0XAGlya1oyKg",
            "status":"PENDING",
            "tx_ref":"NBz0r0XAGlya1oyKg",
            "created":"2022-03-16T18:03:29-05:00",
            "updated":"2022-03-16T18:03:32-05:00",
            "invoiceId":"6676532982",
            "description":"Loan 6676532982",
            "invoiceDetail":"23412342134",
            "sourceChannel":"WTP",
            "deviceFingerPrint":{
               "city":"Bogotá",
               "hash":"26fff5af6441f8e15a71e8d62c361714484b1b308c99e8eb68ca85e2a7e0dc58",
               "model":"Huawei Mate 20 Pro",
               "country":"Colombia",
               "operator":"Bharti Airtel Limited",
               "SIMCardId":"8991101200003204510",
               "ipAddress":"2001:0db8:85a3:0000:0000:8a2e:0370:7334",
               "mobileDevice":"990000862471854"
            },
            "transactionPurpose":"PAYMENT",
            "numberOfTransactions":"1"
         },
         "snapshot":{
            "source":{
               "signer":{
                  "handle":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
                  "labels":{
                     "mobile":"570009990001",
                     "created":"2022-03-16T18:01:05-05:00",
                     "bankName":"Banco Rojo",
                     "bankBicfi":"7095",
                     "createdBy":"lTmBEuI6uhvdANiH9ji3",
                     "routerFormat":"ISO20022",
                     "identification":"1010101010",
                     "bankAccountType":"SVGS",
                     "routerReference":"$bancorojo",
                     "bankAccountNumber":"12345654321",
                     "countryOfResidence":"CO"
                  }
               },
               "wallet":{
                  "handle":"$570009990001",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T18:01:29-05:00",
                     "updated":"2022-03-16T18:02:14-05:00",
                     "channelSms":"570009990001"
                  },
                  "signer":[
                     "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
                  ],
                  "default":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
               }
            },
            "symbol":{
               "signer":{
                  "handle":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d",
                  "labels":{
                     "created":"2018-10-19T20:23:22.041Z",
                     "createdBy":"ZhrQA3vcm17h2RRO4LrJ"
                  }
               },
               "wallet":{
                  "handle":"$tin",
                  "labels":{
                     "type":"symbol",
                     "created":"2018-10-19T20:22:48.350Z",
                     "updated":"1970-01-01T15:38:20-05:00"
                  },
                  "signer":[
                     "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
                  ],
                  "default":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
               }
            },
            "target":{
               "signer":{
                  
               },
               "wallet":{
                  "handle":"$573002414263",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T16:31:49-05:00",
                     "updated":"2022-03-16T16:59:55-05:00",
                     "channelSms":"573002414263"
                  },
                  "signer":[
                     "wToin6NqnZGUiXPMmzQ8Qb55LJXTSLXY2H"
                  ]
               }
            }
         },
         "_auth":null,
         "error":{
            "code":0,
            "message":"Success"
         }
      },
      {
         "transferId":"chR5JvYAGltj1vy79",
         "source":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
         "target":"$573002414263",
         "symbol":"$tin",
         "amount":"1000.00",
         "labels":{
            "hash":"COMPLETED",
            "type":"SEND",
            "tx_id":"1234567890",
            "domain":"tin",
            "flowId":"NBz0r0XAGlya1oyKg",
            "status":"PENDING",
            "tx_ref":"NBz0r0XAGlya1oyKg",
            "created":"2022-03-16T18:03:29-05:00",
            "updated":"2022-03-16T18:03:32-05:00",
            "invoiceId":"6676532982",
            "description":"Loan 6676532982",
            "invoiceDetail":"23412342134",
            "sourceChannel":"WTP",
            "deviceFingerPrint":{
               "city":"Bogotá",
               "hash":"26fff5af6441f8e15a71e8d62c361714484b1b308c99e8eb68ca85e2a7e0dc58",
               "model":"Huawei Mate 20 Pro",
               "country":"Colombia",
               "operator":"Bharti Airtel Limited",
               "SIMCardId":"8991101200003204510",
               "ipAddress":"2001:0db8:85a3:0000:0000:8a2e:0370:7334",
               "mobileDevice":"990000862471854"
            },
            "transactionPurpose":"PAYMENT",
            "numberOfTransactions":"1"
         },
         "snapshot":{
            "source":{
               "signer":{
                  "handle":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro",
                  "labels":{
                     "mobile":"570009990001",
                     "created":"2022-03-16T18:01:05-05:00",
                     "bankName":"Banco Rojo",
                     "bankBicfi":"7095",
                     "createdBy":"lTmBEuI6uhvdANiH9ji3",
                     "routerFormat":"ISO20022",
                     "identification":"1010101010",
                     "bankAccountType":"SVGS",
                     "routerReference":"$bancorojo",
                     "bankAccountNumber":"12345654321",
                     "countryOfResidence":"CO"
                  }
               },
               "wallet":{
                  "handle":"$570009990001",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T18:01:29-05:00",
                     "updated":"2022-03-16T18:02:14-05:00",
                     "channelSms":"570009990001"
                  },
                  "signer":[
                     "wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
                  ],
                  "default":"wSjXPK5uocHQdY81THFG3VL8G5vN6mU7Ro"
               }
            },
            "symbol":{
               "signer":{
                  "handle":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d",
                  "labels":{
                     "created":"2018-10-19T20:23:22.041Z",
                     "createdBy":"ZhrQA3vcm17h2RRO4LrJ"
                  }
               },
               "wallet":{
                  "handle":"$tin",
                  "labels":{
                     "type":"symbol",
                     "created":"2018-10-19T20:22:48.350Z",
                     "updated":"1970-01-01T15:38:20-05:00"
                  },
                  "signer":[
                     "wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
                  ],
                  "default":"wMxKCAzsQBiUURDU3xD3xuSbVo1S9jmf3d"
               }
            },
            "target":{
               "signer":{
                  
               },
               "wallet":{
                  "handle":"$573002414263",
                  "labels":{
                     "type":"PERSON",
                     "created":"2022-03-16T16:31:49-05:00",
                     "updated":"2022-03-16T16:59:55-05:00",
                     "channelSms":"573002414263"
                  },
                  "signer":[
                     "wToin6NqnZGUiXPMmzQ8Qb55LJXTSLXY2H"
                  ]
               }
            }
         },
         "_auth":null,
         "error":{
            "code":0,
            "message":"Success"
         }
      }
   ],
   "pagination":{
      "pageNum":"0",
      "pageSize":"50",
      "totalResults":2
   },
   "error":{
      "code":0,
      "message":"Success"
   }
}
```
{% endtab %}

{% tab title="404: Not Found Account not found" %}
```json
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request GET '<baseUrl>/api/accounts/:walletHandle/transfers?status=COMPLETED'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
```

</details>



## Get a list of actions filtered by date

<mark style="color:blue;">`GET`</mark> `https://<baseUrl>/api/bridge/v2/actions`

Paginated list of actions in a timeframe

#### Query Parameters

<table><thead><tr><th>Name</th><th width="249">Type</th><th>Description</th></tr></thead><tbody><tr><td>from<mark style="color:red;">*</mark></td><td>String</td><td>Start date for the timeframe query (YYYY-MM-DD)</td></tr><tr><td>to<mark style="color:red;">*</mark></td><td>String</td><td>End date for the timeframe query (YYYY-MM-DD)</td></tr><tr><td>pagenum<mark style="color:red;">*</mark></td><td>String</td><td>Number of the page to retrieve</td></tr><tr><td>pagesize<mark style="color:red;">*</mark></td><td>String</td><td>Number of records to return in a page</td></tr></tbody></table>

{% tabs %}
{% tab title="200: OK Succesful list of actions" %}
```
RESPONSE 200 OK
NO ERROR
RETRIEVED LIST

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
{% endtab %}

{% tab title="401: Unauthorized Unauthorized error" %}
```
RESPONSE 401 NOT OK
UNAUTHORIZED ERROR

{
    "error": {
        "code": 101,
        "message": "You must be authorized"
    }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location 'localhost:8117/api/bridge/v2/actions?from=2022-10-09&to=2023-10-18&pagenum=1&pagesize=50' \
--header 'x-api-key: <apikey>' \
--header 'Authorization: Bearer <access_token>'
```

</details>



## Get a list of transfers with actions

<mark style="color:blue;">`GET`</mark> `https://<baseUrl>/api/bridge/v2/transfers/actions`

Paginated list of transfers with linked actions in a timeframe

#### Query Parameters

| Name                                   | Type   | Description                                     |
| -------------------------------------- | ------ | ----------------------------------------------- |
| from<mark style="color:red;">\*</mark> | String | Start date for the timeframe query (YYYY-MM-DD) |
| to<mark style="color:red;">\*</mark>   | String | End date for the timeframe query (YYYY-MM-DD)   |
| page<mark style="color:red;">\*</mark> | String | Number of the page to retrieve                  |
| size<mark style="color:red;">\*</mark> | String | Number of records to return in a page           |

**Response**

{% tabs %}
{% tab title="200" %}
```json

{
    "entities": [
         {
            "transferId": "Sk8dE1oHnUnFrBnVR",
            "sourceSigner": null,
            "sourceWallet": "$573592292926",
            "targetSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
            "targetWallet": "$573185548929",
            "status": "REJECTED",
            "type": "REQUEST",
            "date": "2023-10-13T15:42:08-05:00",
            "amount": "0.01",
            "error": {
                "code": 331,
                "message": "Transaction deadline exceeded"
            },
            "actions": []
        },
        {
            "transferId": "JWdV3gP6Y0M1pdgHh",
            "sourceSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
            "sourceWallet": "$573018151198",
            "targetSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
            "targetWallet": "$573168118991",
            "status": "COMPLETED",
            "type": "SEND",
            "date": "2023-10-13T16:16:13-05:00",
            "amount": "1000.00",
            "error": {
                "code": 0,
                "message": "Success"
            },
            "actions": [
                {
                    "actionId": "db2e36ee-0e01-4dfc-b616-d24e063c8ed7",
                    "transferId": "JWdV3gP6Y0M1pdgHh",
                    "sourceSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
                    "sourceWallet": "$bancoamarillo",
                    "targetSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
                    "targetWallet": "$573018121812",
                    "status": "COMPLETED",
                    "type": "UPLOAD",
                    "date": "2023-10-13T16:16:13-05:00",
                    "amount": "1000.00",
                    "error": {
                        "code": 0,
                        "message": "Success"
                    }
                },
                {
                    "actionId": "ec13eb74-55e7-4bad-b724-b62c32a862b7",
                    "transferId": "JWdV3gP6Y0M1pdgHh",
                    "sourceSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
                    "sourceWallet": "$573166111091",
                    "targetSigner": "wMXMpPwbQ7qhuoSYoqMVNamC3VNobmJc9s",
                    "targetWallet": "$bancoamarillo",
                    "status": "COMPLETED",
                    "type": "DOWNLOAD",
                    "date": "2023-10-13T16:16:59-05:00",
                    "amount": "1000.00",
                    "error": {
                        "code": 0,
                        "message": "Success"
                    }
                }
            ]
        }
    ],
    "pagination": {
        "totalResults": 39,
        "pageNum": "1",
        "pageSize": "50"
    },
    "error": {
        "code": 0,
        "message": "Success"
    }
}
```
{% endtab %}

{% tab title="401" %}
```json
RESPONSE 401 NOT OK
UNAUTHORIZED ERROR

{
    "error": {
        "code": 101,
        "message": "You must be authorized"
    }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location 'localhost:8117/api/bridge/v2/transfers/actions?from=2022-10-09&to=2023-10-18&pagenum=1&pagesize=50' \
--header 'x-api-key: <apikey>' \
--header 'Authorization: Bearer <access_token>'
```

</details>

## Accept a specific transfer to a wallet

<mark style="color:green;">`POST`</mark> `https://<baseUrl>/api/accounts/:walletHandle/transfers/:transferId/accept`

#### Path Parameters

| Name                                           | Type   | Description                  |
| ---------------------------------------------- | ------ | ---------------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet         |
| transferId<mark style="color:red;">\*</mark>   | String | Id of the transfer to accept |

#### Request Body

| Name                                           | Type   | Description                          |
| ---------------------------------------------- | ------ | ------------------------------------ |
| signerHandle<mark style="color:red;">\*</mark> | String | Singer handle to accept the transfer |

{% tabs %}
{% tab title="200: OK Successfully accepted the transfer" %}
```
RESPONSE 200 OK
NO ERROR
STATUS: ACCEPTED
```
{% endtab %}

{% tab title="404: Not Found Wallet/transfer not found" %}
```
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}

{% tab title="400: Bad Request Error accepting transfer" %}
```
RESPONSE 400 NOT OK
UNEXPECTED ERROR

{
  "error": {
    "code": 99,
    "message": "Unexpected error."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request POST 'https://<baseUrl>/api/accounts/:walletHandle/transfers/:transferId/accept'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
--date '{}'
```

</details>



## Reject a specific transfer to a wallet

<mark style="color:green;">`POST`</mark> `https://<baseUrl>/api/accounts/:walletHandle/transfers/:transferId/reject`

#### Path Parameters

| Name                                           | Type   | Description                  |
| ---------------------------------------------- | ------ | ---------------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet         |
| transferId<mark style="color:red;">\*</mark>   | String | Id of the transfer to reject |

{% tabs %}
{% tab title="200: OK Succesfully rejected transfer" %}
```
RESPONSE 200 OK
NO ERROR
STATUS: REJECTED
```
{% endtab %}

{% tab title="400: Bad Request Error accepting transfer" %}
```
RESPONSE 400 NOT OK
UNEXPECTED ERROR

{
  "error": {
    "code": 99,
    "message": "Unexpected error."
  }
}
```
{% endtab %}

{% tab title="404: Not Found Wallet/transfer not found" %}
```
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request POST 'https://<baseUrl>/api/accounts/:walletHandle/transfers/:transferId/reject'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
--date '{}'
```

</details>



## Set wallets default signer to specified signer

<mark style="color:green;">`POST`</mark> `https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default`

#### Path Parameters

| Name                                           | Type   | Description          |
| ---------------------------------------------- | ------ | -------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet |

#### Request Body

| Name                                           | Type   | Description                             |
| ---------------------------------------------- | ------ | --------------------------------------- |
| signerHandle<mark style="color:red;">\*</mark> | String | Handle of the signer to set as default. |

{% tabs %}
{% tab title="200: OK Successfully setted default signer" %}
```
RESPONSE 200 OK
NO ERROR
DEFAULT SIGNER SETTED
```
{% endtab %}

{% tab title="400: Bad Request Error setting default signer" %}
```
RESPONSE 400 NOT OK
UNEXPECTED ERROR

{
  "error": {
    "code": 99,
    "message": "Unexpected error."
  }
}
```
{% endtab %}

{% tab title="404: Not Found Wallet not found" %}
```bash
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request POST 'https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
--data '{
        "signerHandle":"xdHSDdssfdawDS"
    }'
```

</details>



## Remove current signer as default signer for wallet

<mark style="color:red;">`DELETE`</mark> `https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default`

Default signer can only be removed if current default signer is the same one as in the access token.

#### Path Parameters

| Name                                           | Type   | Description          |
| ---------------------------------------------- | ------ | -------------------- |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet |

{% tabs %}
{% tab title="200: OK Successfully removed default signer" %}
```
RESPONSE 200 OK
NO ERROR
DEFAULT SIGNER REMOVED
```
{% endtab %}

{% tab title="400: Bad Request Error removing default signer" %}
```
RESPONSE 400 NOT OK
UNEXPECTED ERROR

{
  "error": {
    "code": 99,
    "message": "Unexpected error."
  }
}
```
{% endtab %}

{% tab title="404: Not Found Wallet not found" %}
```
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```bash
curl --location --request DELETE 'https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/default'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
--data '{}'
```

</details>



## Remove a signer from a wallet

<mark style="color:red;">`DELETE`</mark> `https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/:signerHandle`

#### Path Parameters

| Name                                           | Type   | Description                    |
| ---------------------------------------------- | ------ | ------------------------------ |
| walletHandle<mark style="color:red;">\*</mark> | String | Handle of the wallet           |
| signerHandle<mark style="color:red;">\*</mark> | String | Handle of the signer to remove |

{% tabs %}
{% tab title="200: OK Successfully removed signer" %}
```
RESPONSE 200 OK
NO ERROR
SIGNER REMOVED
```
{% endtab %}

{% tab title="400: Bad Request Error removing signer" %}
```
RESPONSE 400 NOT OK
UNEXPECTED ERROR

{
  "error": {
    "code": 99,
    "message": "Unexpected error."
  }
}
```
{% endtab %}

{% tab title="404: Not Found Wallet/signer not found" %}
```
RESPONSE 404 NOT OK
NOT FOUND ERROR

{
  "error": {
    "code": 404,
    "message": "Entity not found."
  }
}
```
{% endtab %}
{% endtabs %}

<details>

<summary>Example</summary>

```
curl --location --request DELETE 'https://<baseUrl>/api/accounts/:walletHandle/wallets/signers/:signerHandle'
--header 'x-api-key: <api-key>' 
--header 'Authorization: Bearer <token>' 
--header 'Content-Type: application/json'
```

</details>

