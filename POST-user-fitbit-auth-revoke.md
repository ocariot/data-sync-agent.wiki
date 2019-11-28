### Description

Revokes the user-associated Fitbit access token.

### Parameters

```
user_id: string (A 24-byte hex ID)
```

### URL

> POST https://localhost:5001/v1/users/{user_id}/fitbit/auth/revoke

### Curl example

> curl -X POST "https://localhost:5001/v1/users/5c86d00c2239a48ea20a0134/fitbit/auth/revoke" -H "accept: */*"

### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid user id](https://github.com/ocariot/data-sync-agent/wiki/Validation-errors#invalid-id)
    
    - Access token expired
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Access token expired.",
              "description": "The access token ${accessToken} has been expired and needs to be refreshed."
            }
            ```
            
    - Access token invalid
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Access token invalid.",
              "description": "The access token ${accessToken} is invalid. Please make a new Fitbit Auth Data request and try again."
            }
            ```
            
    - Refresh token invalid
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Refresh token invalid.",
              "description": "The refresh token ${refreshToken} is invalid. Please make a new Fitbit Auth Data request and try again."
            }
            ```
            
    - Data request limit for access token expired
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Data request limit for access token ${accessToken} has expired.",
              "description": "Please wait a minimum of one hour and try make the operation again."
            }
            ```
            
    - Invalid Fitbit Client data
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Invalid Fitbit Client data.",
              "description": "The Fitbit Client credentials are invalid. The operation cannot be performed."
            }
            ```
            
    - Internal error
        - Pattern
            ```json
            {
              "code": 400,
              "message": "A internal error occurs. Please, try again later."
            }
            ```
            
    - Internal error (unmapped)
        - Pattern
            ```json
            {
              "code": 400,
              "message": "{ERROR_MESSAGE}"
            }
            ```
    
- `500` [Internal Server Error](https://github.com/ocariot/data-sync-agent/wiki/Internal-Server-Error)

- `503` Fitbit service unavailable
    - Pattern
    ```json
    {
      "code": 503,
      "message": "Could not connect with the Fitbit Server",
      "description": "Please try again later."
    }
    ```
    
    - Pattern 2
    ```json
    {
      "code": 503,
      "message": "{ERROR_MESSAGE}"
    }
    ```
