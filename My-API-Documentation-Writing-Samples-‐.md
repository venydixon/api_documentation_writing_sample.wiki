This is the technical writing portfolio of Veny Dixon


# Samples Stripe API Documentation
## Introduction
 -> What is Stripe? What's this API all about; Use this API for ... finance management of online stores...
## How to Connect to the Stripe API
...To connect to the SRtip API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access

## How to Authenticate to the Stripe API
go there... do that,.. obtain the API Key
Stripe API supports the following types of authorization
 - bearer token...
give an example how it may look like:
"Authorization: Bearer 
  -u sk_test_51QjihhRpXOGkLIDCSKRPUj3D3RFiuzndR3WojaKDMw69sJDUELK6Xlibm4mnCWACfPltLO11QhR04u5BkDCnZRLO00HIwcPPZM:

## Requests and Responses of the Stripe API
what are the requests you can use...
What can you expect as a response...

200 OK

400 Bad Request

## Functionality
What can one do using the Stripe API?

As a developer using the Stripe API you can: 
- Check balance on a credit card
- ...
### 
You can use the balance request to find out what's the amount available on a credit card

`GET` operation is possible only for this request!
End-point for this operation:

**`{{baseUrl}}/v1/balance`**

Responses will return standard codes

Response Code 200: OK 




{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}


#### Parameters: 
`<Parameter1>`- this is when you should use it; type; optional/mandatory; do we have pre-fixed values; enter an example...