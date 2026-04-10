# How to update anchor information

Two operations can be done with the anchor update endpoint: it can be used to update user information, or it can be used to change the status of the key in the `centralized directory`&#x20;

In this section, we will talk about updating user information, and to see how to update and change statuses, refer to [how-to-change-anchor-status.md](how-to-change-anchor-status.md "mention")



Not every field can be updated, this is the list based on the current version of the regulation mapped to the fields in Transfiya

| Transfiya Label         | Regulation Name                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| bankAccountType         | Type of payment method                                                                        |
| bankAccountNumber       | Payment method identification                                                                 |
| firstName               | Natural person first name                                                                     |
| secondName              | Natural person middle name                                                                    |
| lastName                | Natural person last name                                                                      |
| secondLastName          | Natural person second last name                                                               |
| mobile                  | NA                                                                                            |
| consented               | Date/time of user consent                                                                     |
| participantReactivation | Distinguish whether the reactivation is triggered by the user (false) or by the entity (true) |
| diceId                  | NA                                                                                            |
| targetSpbviCode         | Target SPBVI code                                                                             |



This means that only user naming and account information are modifiable in the Centralized Directory; any other information will not be allowed to be changed. Mobile is the only field that is unique in Transfiya, this will update the phone number where SMS are received.

It is important to mention that the `Status` is not sent in this request, status changes should be sent by themselves, even though it's the same Update Anchor endpoint, status changes should be handled on their own as shown in the [how-to-change-anchor-status.md](how-to-change-anchor-status.md "mention") section



**Example**

```
PUT /api/anchors/wde5rSVBiiGhmS8ixyDsJyv3SuTbVbWjRA
{
    "bankAccountType": "SVGS"
    "bankAccountNumber": "1234321"
    "firstName": "Jane",
    "lastName": "Does",
}
```
