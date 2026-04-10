---
description: >-
  This section lists the endpoints that the financial entity needs to expose in
  order to connect to the bridge
---

# Bank endpoints

The next list of endpoints is a guide used in the system, they are used to do the basic operations of debits, credits, refunds, and user validation

## Generate access token

<mark style="color:green;">`POST`</mark> `/token`

This endpoint handles the authorization, JWT is an example but not the only authorization type that can be handled

**Body**

| Name         | Type   | Description      |
| ------------ | ------ | ---------------- |
| clentId      | string | Name of the user |
| clientSecret | number | password         |

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJoYW5kbGUiOiIkbWlua2EiLCJjbGllbnRJZCI6IjgwNDE2ZWFmYjU3NmM1MGJlNmU3OTkyYjA2NGMwOWJkIiwiaWF0IjoxNzE2OTA0ODU4LCJleHAiOjE3MTY5MDg0NTh9.kOokkev3i_7dYOpTExJq5fPsG-0_NNfHnXKV-GLJQuk",
    "expiry": "1h"
}
```
{% endtab %}
{% endtabs %}



## Credit

<mark style="color:green;">`POST`</mark> `/credit`

This endpoint handles credit operations

**Body**

<table><thead><tr><th width="159">Name</th><th width="207">Type</th><th width="294">Description</th><th data-type="checkbox">Required</th></tr></thead><tbody><tr><td>transactionId</td><td>string</td><td>Unique ID of the credit transaction in Transfiya</td><td>true</td></tr><tr><td>target</td><td>string</td><td>Account to be credited</td><td>true</td></tr><tr><td>amount</td><td>number</td><td>Amount to credit</td><td>true</td></tr><tr><td>description</td><td>string</td><td>Description of the transactions</td><td>false</td></tr><tr><td>transferId</td><td>string</td><td>Unique id of the transfer in Transfiya</td><td>true</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "coreId": "CR-10101010",
        "amount": "100000",
        "status": "SUCCESS"
    }
}
```
{% endtab %}
{% endtabs %}



## Debit

<mark style="color:green;">`POST`</mark> `/debit`

This endpoint handles debit operations

**Body**

<table><thead><tr><th width="159">Name</th><th width="129">Type</th><th>Description</th><th data-type="checkbox">Required</th></tr></thead><tbody><tr><td>transactionId</td><td>string</td><td>Unique ID of the debit transaction in Transfiya</td><td>true</td></tr><tr><td>target</td><td>string</td><td>Account to be debited</td><td>true</td></tr><tr><td>amount</td><td>number</td><td>Amount to debit</td><td>true</td></tr><tr><td>description</td><td>string</td><td>Description of the transactions</td><td>false</td></tr><tr><td>transferId</td><td>string</td><td>Unique id of the transfer in Transfiya</td><td>true</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "coreId": "TRA-TY-00000919111",
        "amount": "100000",
        "status": "SUCCESS"
    }
}
```
{% endtab %}
{% endtabs %}



## Transaction status

<mark style="color:green;">`GET`</mark> `/status/:coreId`

This endpoint returns the status of a given transaction it can be credit or debit operations

#### URL params

<table><thead><tr><th width="159">Name</th><th width="207">Type</th><th>Description</th><th data-type="checkbox">Required</th></tr></thead><tbody><tr><td>coreId</td><td>string</td><td>Unique id of the transaction</td><td>true</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "status": "SUCCESS"
    }
}
```
{% endtab %}
{% endtabs %}



## Refund

<mark style="color:green;">`POST`</mark> `/refund`

This endpoint handles refund operations, the implementation can have a unique refund endpoint or one specific for credit and one for debit operations

**Body**

<table><thead><tr><th width="212">Name</th><th width="207">Type</th><th>Description</th><th data-type="checkbox">Required</th></tr></thead><tbody><tr><td>originalTransactionId</td><td>string</td><td>Unique id of the transaction to be reversed</td><td>true</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "coreIdRefund": "TRA-ACH-00000919111",
        "status": "SUCCESS"
    }
}
```
{% endtab %}
{% endtabs %}



## Account verification

<mark style="color:green;">`GET`</mark> `/account/verification/:accountId`

This endpoint validates the status of the bank account of a user to check weather it can receive or do transactions

#### URL params

<table><thead><tr><th width="159">Name</th><th width="207">Type</th><th>Description</th></tr></thead><tbody><tr><td>accountId</td><td>string</td><td>Unique id of the user account</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "target": "3203470034",
        "status": "ACTIVE"
    }
}
```
{% endtab %}
{% endtabs %}



## Get user info

<mark style="color:green;">`GET`</mark> `/user/info/:userId`

This endpoint retrieves the user information to create it in Transfiya, these are the required fields by the system

#### URL params

<table><thead><tr><th width="182">Name</th><th width="207">Type</th><th>Description</th></tr></thead><tbody><tr><td>userId</td><td>string</td><td>Unique id of the user</td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": {
        "bankAccountNumber": "10101010",
        "documentType": "CC",
        "documentNumber": "1098633329",
        "name": "MONICA LILIANA",
        "lastName": "GARCIA HERRERA"
        "email": "moni91811@gmail.com",
        "phoneNumber": "3156353020",
        "accounts": [
            {
                "target": "3156353020",
                "status": "ACTIVE"
            }
        ]
    }
}
```
{% endtab %}
{% endtabs %}





## Status notification

<mark style="color:green;">`POST`</mark> `/status`

This endpoint is exposed by the entity so that the bridge can notify the entity about status changes of the transfers

**Body**

<table><thead><tr><th width="182">Name</th><th width="207">Type</th><th>Description</th></tr></thead><tbody><tr><td>transactionId</td><td>string</td><td>Unique id of the transfer in Transfiya (transferId)</td></tr><tr><td>target</td><td>string</td><td>TY Signer to be debited/credited</td></tr><tr><td>amount</td><td>number</td><td>Amount to debit/credit</td></tr><tr><td>description</td><td>string</td><td>Description of the transactions</td></tr><tr><td>status</td><td>string</td><td><p>Status of the specified transfer, the statuses can be:</p><ul><li>ACCEPTED</li><li>REJECTED</li><li>COMPLETED</li></ul><p>COMPLETED and REJECTED are the final statuses that a transfer can have</p></td></tr></tbody></table>

**Response**

{% tabs %}
{% tab title="200" %}
```json
Response
{
    "code": "00",
    "message": "Acción realizada con éxito",
    "data": null
}
```
{% endtab %}
{% endtabs %}











