# Treasury

```python
treasury_api = client.treasury
```

## Class Name

`TreasuryApi`

## Methods

* [Create Deposit](../../doc/controllers/treasury.md#create-deposit)
* [Create Withdrawal](../../doc/controllers/treasury.md#create-withdrawal)


# Create Deposit

Create a deposit payment.

```python
def create_deposit(self,
                  authorization,
                  body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateDepositRequest`](../../doc/models/create-deposit-request.md) | Body, Required | - |

## Response Type

**201**: Deposit created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreateDepositRequest(
    from_currency='USD',
    to_currency='USDC',
    to_account_id='44031e7e-d416-45f0-a46b-ded12b9751ca',
    to_network='ETHEREUM',
    from_amount='1000'
)

result = treasury_api.create_deposit(
    authorization,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Withdrawal

Create a withdrawal payment.

```python
def create_withdrawal(self,
                     authorization,
                     body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWithdrawalRequest`](../../doc/models/create-withdrawal-request.md) | Body, Required | - |

## Response Type

**201**: Withdrawal created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreateWithdrawalRequest(
    to_account_id='44031e7e-d416-45f0-a46b-ded12b9751ca',
    from_currency='USDC',
    to_currency='USD',
    from_account_id='55042f8f-e527-56f1-b57c-eef23ca862db',
    from_network='ETHEREUM',
    from_amount='1000'
)

result = treasury_api.create_withdrawal(
    authorization,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |

