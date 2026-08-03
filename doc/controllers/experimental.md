# Experimental

```python
experimental_api = client.experimental
```

## Class Name

`ExperimentalApi`


# Execute Payment

Accepts a signature for a payment step. Currently echoes the request, structured for future execution logic.

```python
def execute_payment(self,
                   payment_id,
                   step_id,
                   authorization,
                   body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `str` | Template, Required | Payment ID to execute. |
| `step_id` | `str` | Template, Required | Transfer step ID to execute. |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ExecutePaymentRequestDto`](../../doc/models/execute-payment-request-dto.md) | Body, Required | - |

## Response Type

**200**: Payment execution accepted

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
payment_id = 'payment_id0'

step_id = 'step_id4'

authorization = 'Bearer <token>'

body = ExecutePaymentRequestDto(
    signature='0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890',
    turnkey_stamp=TurnkeyStamp2(
        stamp_header_name='X-Stamp',
        stamp_header_value='...',
        turnkey_body='...'
    )
)

result = experimental_api.execute_payment(
    payment_id,
    step_id,
    authorization,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

