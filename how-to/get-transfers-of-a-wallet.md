---
description: Transfers of a selected wallet
---

# Get transfers of a wallet

This guide is intended for banks that want to add Transfiya as a real-time payment method for getting a list of transfers for a wallet in TransfiYa

To get a wallets transfers simply use the rest API call, with the wallets handle.

```
GET https://<baseUrl>/api/accounts/:walletHandle/transfers?status=:transferStatus
```

The request will return a paginated list of all transactions with the specified status. It is possible to navigate through the result pages with the query params `pageSize` and `page`.

<details>

<summary>Response example</summary>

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
            "idQr":"CO.COM.ACH.TRXID6A1AB61E0E8ADAB4BB9",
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

</details>

The list of transactions corresponds to the all signers assigned to the wallet handle provided.
