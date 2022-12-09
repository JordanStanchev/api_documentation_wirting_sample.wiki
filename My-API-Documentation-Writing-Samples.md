This is the technical writing portfolio of Jordan Stanchev. 


# Sample Stripe API Documentaiton
## Introduction 
 -> what is Stripe; What's this API all about; Use this API for ... finance management of online stores...
## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL. 
You also need to register for an account on stripe.com, to be able to get full access... 

## How to Authenticate to the Stripe API
go there... do that ... obtain the API Key. 
Stripe API supports the following types of authentication:
- bearer token ....
give an example of how it may look like: 
"Authorization: Bearer sk_test_51MD5fJIKqGepvEqghszNVi0n1TbFWKSASBDe2suzfWNzD7cfJCX2pcbR8fyXLGLcKIxBL1JJAA22WbLdTcP5Im4B00nCRyL1RX"

## Requests and Responses of the Stripe API

what at the requests you can use....
what can you expect as a response..
200 OK...
400 Bad Request... 


## Functionality
What can one do using the Stripe API?

As a developer using the Stripe API you can:
- Check the balance on a credit card
- ...
### Balance
You can use the balance request to find out what's the amount available on a credit card... 


`GET `operation is possible only for this request!
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK `

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "bgn",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "bgn",
            "source_types": {
                "card": 0
            }
        }
    ]
}`



#### Parameters:

`parameter1 `- this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example... 


  