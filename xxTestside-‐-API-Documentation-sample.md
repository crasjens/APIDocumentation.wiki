Thist is just a sample of how an API Documentation could be written - a sort of cousin or blueprint to a real portfolio.

# Examples

## Intro
- What is Stripe, what is this API, Is at REST API, what is it intended for and for whom. Use Cases i.e. finacial services of online stores aso.

## How to connect
- To connect to Stripe API, you need to use the `https://api.stripe.com` base URL, register for an account on stripe.com, to be able to get full acces to the api.

## Authenticate
- Get the API key, go there ... do that ..
- Types of Authentication supported
  - Bearer Token ...example with API Key : sk_test_51SlqzuCRXcWUoAoSaSlrOVMOs6aBlQUyYcyE5R63SsgQ0GCyc7gdxUvBhrl5K00TyCKqbYU

## Requests and Responses
- Request that can be used ...
- Responsens you get back

## Functionality and Core Resources
####  (should be a sort of index on the left side of the site)
-  What can be obtained with this API 
   - Check balance of an account
   - Create charges
   - Create a costumer
   - Refunds

### Example Retrieving the Balance of an account
- `GET` operation is the only possible operation.
  - Endpoint is `{{baseUrl}}/v1/balance_transactions/:id`
- Response:
```json
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "dkk",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "dkk",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "dkk"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "dkk"
            }
        ]
    }
}
```

Response code `200: OK` 

Response code `400: Bad request` (look for url to error codes - check out the messages)

### Parameters

- `<parameter1> `  Key/Value - This should be used; the type; optional/Mandatory; Any prefixed values; enter an example;





