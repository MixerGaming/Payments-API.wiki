This endpoint allows you to register the basic user data necessary for the operation of the payment gateway.

### Endpoint
|Method|URL|
|:---: |:--- |
|POST|https://domain.com/api/users/store|

### Headers
|Name|Type|Mandatory|Default|Description|
|:--- |:---: |:---: |:--- |:--- |
|Accept|string|Yes|application/json|Content type header. The default value should not be modified.|
|Authorization|string|Yes|Bearer [obtained token]|Token for authorization.|

### Parameters
|Name|Type|Mandatory|Description|
|:--- |:---: |:---: |:--- |
|user|string|Yes|User ID on the client platform.|
|username|string|Yes|Username on the client platform.|
|password|string|Yes|Password so that the user can log in to the Payments API. It should not be the user's actual password but a random value. It is recommended to use a UUID.|
|email|string|No|User email on the client platform.|

### Request example

``` curlrc
curl --location 'https://domain.com/api/users/store' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9' \
--form 'user="123456"' \
--form 'username="username"' \
--form 'password="e9cbb74a-a3df-44fd-a6c0-a6a4c5212c1f"' \
--form 'email="username@domain.com"'
```

### Correct response

This response is returned when the credentials are correct.

``` json
{
    "status": "OK",
    "code": 200,
    "data": {
        "user": {
            "id": 1,
            "external_user": "123456",
            "username": "username",
            "oauth_client_id": "1",
            "email": "username@domain.com",
            "updated_at": "2023-12-10T11:21:49.000000Z",
            "created_at": "2023-12-10T11:21:49.000000Z"
        }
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
            "user": [
                "The user field is required."
            ],
            "username": [
                "The username field is required."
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