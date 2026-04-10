# Error reference

For general error reference and response structure in case of errors, please refer to [General error reference](../references/error-reference.md) page. This page aims to list error codes relevant to the Regulation changes.

| Error code | Message                    | Description                                                                                                                                                                                                                                                                                                |
| ---------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 100        | ForbiddenError             | DICE error: You do not have sufficient privileges to perform this operation.                                                                                                                                                                                                                               |
| 118        | ResourceValidationError    | This can happen if various fields are incorrectly sent or missing. See the [API reference](https://app.gitbook.com/o/-LOmXS6BU74V8fNmxGsm/s/X3U39N7UuoMAxU2P3Y5K/~/changes/87/regulation-changes/api-reference) for descriptions on how each field should be formatted. List of reasons can be found below |
| 121        | ResourceNotFound           | Bridge error: Happen if account with provided bank account number and signer handle does not exist in UPDATE\_SIGNER flow                                                                                                                                                                                  |
| 121        | ResourceNotFound           | DICE error: Keys not found or inactive                                                                                                                                                                                                                                                                     |
| 123        | DomainRuleViolationError   | Find list of reasons below                                                                                                                                                                                                                                                                                 |
| 136        | ApiError                   | Find list of reasons below                                                                                                                                                                                                                                                                                 |
| 145        | RejectOnboardingRequest.   | This will happen if `existingSignerHandle` provided was already has an account that was onboarded to the new regulatory standard                                                                                                                                                                           |
| 146        | RejectAnchorUpdateRquest.  | This could happen if key is not onboarded yet                                                                                                                                                                                                                                                              |
| 3XX        |                            | Error coming from the bank-specific integration during validating account number. Refer to [General error reference](../references/error-reference.md) for possible issues                                                                                                                                 |

Reasons operations may fail with **118 (ResourceValidationError):**

* DICE error: NIT must be 9 digits long
* DICE error: Payment method number exceeds 34 digits
* DICE error: Payment method type must be one of the registered in the global dictionary
* DICE error: EASPBV must be one of the registered in the global dictionary
* DICE error: Document type must be one of the registered in the global dictionary
* DICE error: Person type must be one of the registered in the global dictionary
* DICE error: For natural person, at least the first name and last name must be filled in. In Dsplnm and Nn, a 'N' must be entered
* DICE error: For legal person, the name must be the same in Dsplnm and Nn. The fields for the names of natural persons must be empty
* DICE error: Exceeds the length for the name of a natural or legal person
* DICE error: The key must comply with the additional rules
* DICE error: Field AllowSecIDUpdate must be Y or N in DEAC operation.
* DICE error: The EASPBV code does not exist
* DICE error: The key type must be one of those registered in the global dictionary
* DICE error: The participant cannot be determined

Reasons operations may fail with **123 (DomainRuleViolationError):**

* DICE error: The key has been canceled and does not meet the minimum number of days to register again.
* DICE error: Keys suspended by customer
* DICE error: Key suspended by participant
* DICE error: Key already registered by the same financial entity but different account number
* DICE error: Key registered by another financial entity
* DICE error: Key already registered with same account number
* DICE error: Duplicate Detected

Reasons operations may fail with **136 (ApiError):**

* DICE error: Tenant ID not found (_Signals a_ _problem on minka's side_)
* DICE error: Session error
* DICE error: Channel not open
* DICE error: Message sent by an inappropriate channel (_Signals a problem on minka's side_)

