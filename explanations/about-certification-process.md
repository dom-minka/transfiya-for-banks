---
description: >-
  Considerations, tips and process to take into account for the certification
  process
---

# About Certification Process

### Introduction

The certification process consists of a series of scenarios that test the entire integration, it tests the connection to Transfiya, how the client channels such as an App or Web behave, and also how it reflects in the core movements.

The certification process is a lengthy one as there are 40+ scenarios and all of them need to be replicated live with the corresponding evidence.

This section will focus on tips and things to consider to speed up this process



### Preparation

To make the process more efficient is always good to be prepared with:

* At least 5 wallets created in Transfiya that can do transfers
* At least 5 accounts that are not registered in Transfiya, but can be onboarded
* Access to the core movements
* Access to Tin Admin
* Access to the channel that the client will use can be an App or Web, make sure you can screen share the device as it needs to be seen live in the certification



### Scenarios to consider

#### Contingencia STATUS

This refers to a contingency in case the STATUS of a transaction is not properly notified from Transfiya, for example: A transaction must be automatically rejected after 12 hours, in the normal flow Transfiya notifies the entity that the transaction changed to REJECTED but it may happen that this notification does not arrive due to some network issue, what should be considered as a contingency is a review of which transactions should be in REJECTED because they have passed the 12 hours, make a query with the GET /transfer and reverse them by verifying that the status is REJECTED.

#### Inactive or canceled account

When an account marked as default transitions to a different state than active (inactive or canceled), an incident is generated. This is because the default account marking indicates that the account is the main one to receive funds in the service. If the account becomes inactive, money flows will still attempt to use it, leading to rejections. Therefore, it is important to automatically remove the default account marking and unlink the signer from the wallet in these cases.&#x20;

This process should be run in the background using this endpoint:

[#remove-current-signer-as-default-signer-for-wallet](../references/api-reference.md#remove-current-signer-as-default-signer-for-wallet "mention")

#### Phone number change

Remember that the key to locating a user in the service should be using their phone number. When a user reports a change of phone line, we must ensure to unlink the signer from the wallet and perform a new enrollment, before that we must also remove the default account marking to prevent this signer from remaining linked to another wallet.

In other words, to change a phone number is needed to:

1. Remove default wallet: [#remove-current-signer-as-default-signer-for-wallet](../references/api-reference.md#remove-current-signer-as-default-signer-for-wallet "mention")
2. Remove the signer from the old wallet: [#remove-a-signer-from-a-wallet](../references/api-reference.md#remove-a-signer-from-a-wallet "mention")
3. Create a new signer and wallet for the new phone number: [#onboard-new-user](../references/api-reference.md#onboard-new-user "mention")

{% hint style="warning" %}
It is very important to make sure that the user has no pending transactions before doing the change of the phone, this can lead to missing money in Transfiya, so it's recommended to only allow the user to do this process if there are no pending transfers
{% endhint %}



#### Reconciliation process

An endpoint to retrieve all the actions done in a certain period of time is provided with the integration: [#get-a-list-of-actions-filtered-by-date](../references/api-reference.md#get-a-list-of-actions-filtered-by-date "mention") but it is also important to provide some clarity regarding the concepts.

A **`transfer`** is what gets created in Transfiya to send or receive money, the transfer is composed by **`actions`**, these actions are the ones that do credits and debits, so actions can be related to **`core movements`** to do a proper reconciliation process



#### Transfer status and messaging&#x20;

It's very important to know when to send messages to the end user as it should be based on the current status of a transfer.

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption><p>Transfiya status paths</p></figcaption></figure>

Some key takeaways from the previous diagram are:

* The only two final statuses are **`COMPLETED`** or **`REJECTED`**
* A transfer is finished successfully only when the status of the transfer is **`COMPLETED`**
* After a transfer is accepted it can either be **`COMPLETED`** or **`REJECTED`**
* When a transfer goes to **ERROR** it will always end up **`REJECTED`**, it can take time in some cases but will be **`REJECTED`**

