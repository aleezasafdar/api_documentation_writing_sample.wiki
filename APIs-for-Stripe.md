Technical writing portfolio of Aleeza Safdar!

# Sample Stripe API Documentation
## Introduction
 -> What is stripe; What is the use of this API...Stripe APIs are used for financial store management

## How to connect to the Stripe API

... To connect to the stripe API you need to connect to the base URL : https://api.stripe.com
You also need to register an account on stripe.com to be able to get the full access

## How to authenticate to the stripe API

Login to stripe.com
On the dashboard, search "api"
Go to Developers > API keys
Click "Reveal Test key" and copy and paste in postman environment where you defined Secret-key

- bearer token
give an example of how it look like:

"Authorization : Bearer sk_test_51QKMB401KpEFAR8b1TpksjKnEdUaqgV04MToJ9JoaSabxOC6pQ1CknHp5FF7iCnZlc2AGtmYib4ozyiPoFkjf96U00BslAb6iz"


### Balance
Use get call to know the balance/amount available on a credit card

`GET` operation is possible only for this request!

End-point for this operation:

``{{baseUrl}}/v1/balance``

Responses would return standard codes:

Code `200 : OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "aed",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "aed",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`
