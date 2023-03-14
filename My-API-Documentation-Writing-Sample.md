This is the technical portfolio of Laure Riglet

# Sample Stripe API Documentation

## Introduction
-> what is Stripe; what's this API all about; Use this API for finance management of online stores...

## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to Authenticate to the Stripe API
go there... do that... obtain the API Key.
Stripe API supports the following types of authentication:
- bearer token ...
give an example of how it may look like:
"Authorization: Bearer sk_test_51MDSFJIKqGepvEqghszvien1TbFKSASB0e2suz fiz07cf3CX2pcbRBFyXLGLCKIxBL133AA22wbLdTcPSIn48eenCRYL1RX

## Requests and Responses of the Stripe API
what are the requests you can use ...
what can you expect as a response ...

## Functionnality
What can one do using the Stripe API?

As a developper using the Stripe API you can:
- Check the balance on a credit card
- ...

### Balance
You can use the balance request to find out what amount is available on a credit card ...

`GET` is the only operation for this request.

Endpoint for this functionnality:

`{{baseUrl}}/v1/balance`

Responses will return standard code.

Code `200: OK`

```json
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}
```

Code `400: Bad Request`

```json
{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: parameter1",
        "param": "parameter1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_AfJ57XfZWRgyUK?t=1678805227",
        "type": "invalid_request_error"
    }
}
```

#### Parameters

parameter1 - this is when you should use it; type; optional/required; do we have predixed values, enter an example