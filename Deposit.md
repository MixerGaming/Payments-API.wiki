This endpoint allows deposits to be made to the user's account.

### Endpoint
|Method|URL|
|:---: |:--- |
|POST|https://domain.com/api/transactions/credit|

### Headers
|Name|Type|Mandatory|Default|Description|
|:--- |:---: |:---: |:--- |:--- |
|Accept|string|Yes|application/json|Content type header. The default value should not be modified.|
|Authorization|string|Yes|Bearer [obtained token]|Token for authorization.|

### Parameters
|Name|Type|Mandatory|Description|
|:--- |:---: |:---: |:--- |
|amount|float|Yes|Amount to be deposited by the user.|
|payment_method|integer|Yes|Payment method ID obtained from the endpoint [List of payment methods](https://github.com/MixerGaming/Payments-API/wiki/2.-List-of-payment-methods).|
|currency|string|Yes|Deposit currency ISO.|

### Request example

``` curlrc
curl --location 'https://domain.com/api/transactions/credit' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9' \
--form 'amount="10"' \
--form 'payment_method="4"' \
--form 'currency="CLP"'
```

### Correct response

This response is returned when the credentials are correct.

``` json
{
    "status": "OK",
    "code": 200,
    "data": {
        "transaction": {
            "id": 1,
            "amount": "10",
            "currency_iso": "CLP",
            "payment_method_id": "4",
            "updated_at": "2023-12-10T11:21:49.000000Z",
            "created_at": "2023-12-10T11:21:49.000000Z"
        },
        "url": "https://paymentmethod.com"
    }
}
```

**Note:** The token must be stored to be used on the other endpoints.

### Invalid token

This response is returned when the oAuth token is invalid.

``` json
{
    "status": "ERROR",
    "code": 401,
    "data": {
        "message": "Unauthenticated"
    }
}
```

### Validation response

This response is returned when some mandatory parameter is not sent or does not meet the expected format.

``` json
{
    "status": "ERROR",
    "code": 422,
    "data": {
        "message": "The given data was invalid",
        "errors": {
            "amount": [
                "The amount field is required."
            ],
            "payment_method": [
                "The payment method field is required."
            ],
            "currency": [
                "The currency field is required."
            ]
        }
    }
}
```

### Internal error

This response is returned when an unexpected error occurred within the API that prevents its correct execution.

``` json
{
    "status": "FAILED",
    "code": 500,
    "data": {
        "message": "Could not load/save data"
    }
}
```