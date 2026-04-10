---
description: Cloud balance movements
---

# About Actions

The `action` endpoint is used to confirm and sign actions related to cloud balance movements. Those actions don’t affect the banking core in any way, only `debit` and `credit` endpoints are used to modify balances in external systems.

This endpoint is required because banks own the signers belonging to the accounts of their users, so even cloud balance movements need to be signed by banks.

This endpoint is very simple, it only requires us to send an IOU to the Minka Ledger. This is the entire code of the `action`handler:

There are many types of actions that represent movements of money in the system, the current setup includes the following:

{% hint style="info" %}
Actions are currently not visible to businesses in the system.&#x20;
{% endhint %}
