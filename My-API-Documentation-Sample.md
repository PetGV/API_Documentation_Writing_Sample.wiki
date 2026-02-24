This is my API technical writing sample

# Sample Stripe API Documentation
## Introduction
  -> What is Stripe; What is this API all about; Use this API for financial services

## How to Connect to the Stripe API
  -> To connect to the Strip API, you need to use the https://api.stripe.com base URL. You also need to create an account on stripe.com to get full access.

## How to Authenticate to the Stripe API
  -> Go to https://api.stripe.com
  -> Do the following:
  -> Obtain the API key
  -> Stripe API supports the following types of authentication
     * Bearer token (example on how they look)
Authorization: Bearer sk_test_51SteGOLjXEi7NQ0uWEBup5LgCjFFvLT94SZ7BkpG3Or3XeZlDu8DfytdlPJ0eVyu5BW8XwouIRVxjlOUhthWeqgg00QGSWek2o

## Requests and Responses API
  -> What requests you can make
  -> What responses to expect

## Functionality
  -> What can you do with Stripe API
  -> As a developer, you can
  * Check balance on credit card
### Balance
You can use the balance request to get the available or remaining amount on a credit card

`GET` operation is only possible for this request
End-point for this operation is

`[/v1/balance_transactions]`

Response will return standard codes:
Response Code 200: `resource__missing`

`{
  "error": {
    "code": "resource_missing",
    "doc_url": "https://stripe.com/docs/error-codes/resource-missing",
    "message": "No such balance transaction: 'txn_1MiN3gLkdIwHu7ixxapQrznl'",
    "param": "id",
    "request_log_url": "https://dashboard.stripe.com/acct_1SteGOLjXEi7NQ0u/test/workbench/logs?object=req_bf4f2BQ93gLqYL",
    "type": "invalid_request_error"
  }
}`
