# Introduction

> This documentation is related to parts of the system still in development and therefor volatile. While we will do our best to follow docs here, they are subject to change

This section focuses on the changes needed to implement the regulatory changes coming to Colombia for the interoperability of real-time payments, this process starts with the support of multiple alias (llaves) types

The changes performed to the bridge have two goals in mind:

* Work alongside existing flows, without making breaking changes to the existing endpoints
* Work and follow similar API patterns to the existing flows

To continue with this guide, it is recommended to read and understand the regulation changes and changes to our **signer** data model. For this change, there are two main takeaways:

* SPI onboarded users will not have **wallets** attached to them in Transfiya, only **signers**, this means that the concept of **wallet** will get entirely removed
* **Signers** data model will change



{% content-ref url="how-to-guides/how-to-create-new-anchor.md" %}
[how-to-create-new-anchor.md](how-to-guides/how-to-create-new-anchor.md)
{% endcontent-ref %}



