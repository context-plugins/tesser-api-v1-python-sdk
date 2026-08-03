# Payments

```python
payments_api = client.payments
```

## Class Name

`PaymentsApi`

## Methods

* [Get Payments](../../doc/controllers/payments.md#get-payments)
* [Create Payment](../../doc/controllers/payments.md#create-payment)
* [Get Payment by Id](../../doc/controllers/payments.md#get-payment-by-id)
* [Update Payment](../../doc/controllers/payments.md#update-payment)
* [Review Payment](../../doc/controllers/payments.md#review-payment)


# Get Payments

Retrieve all payments for the authenticated user's organization.

```python
def get_payments(self,
                authorization,
                start_date=None,
                end_date=None,
                payment_type=None,
                page=None,
                limit=None)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `start_date` | `str` | Query, Optional | Filter payments created on or after this ISO 8601 date. |
| `end_date` | `str` | Query, Optional | Filter payments created before this ISO 8601 date. |
| `payment_type` | [`PaymentType31`](../../doc/models/payment-type-31.md) | Query, Optional | Filter payments by type ('withdrawal', 'deposit', 'onramp', 'offramp', 'payment', 'transfer'). |
| `page` | `float` | Query, Optional | Page number for pagination (1-based). |
| `limit` | `float` | Query, Optional | Number of items per page. |

## Response Type

**200**: Successfully retrieved team payments

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentListResponse`](../../doc/models/payment-list-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

result = payments_api.get_payments(authorization)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Payment

Create a payment. Returns the created payment details.

```python
def create_payment(self,
                  authorization,
                  body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Required | - |

## Response Type

**201**: Payment created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreatePaymentRequest(
    from_currency='USDC',
    to_currency='USDC',
    from_amount='0.01',
    to_amount='0.01',
    from_network='POLYGON',
    to_network='POLYGON',
    organization_reference_id='ref_123',
    originator_account_id='2113b166-5873-42fd-85fe-5b1a02940d43',
    source_account_id='6de8a7e9-be79-4885-9b65-b25b11d38078',
    beneficiary_account_id='53b7aabd-97bc-4a4f-9f9c-1c1c69474889'
)

result = payments_api.create_payment(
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


# Get Payment by Id

Retrieve a specific payment by ID.

```python
def get_payment_by_id(self,
                     payment_id,
                     authorization)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `str` | Template, Required | - |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |

## Response Type

**200**: Successfully retrieved payment

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
payment_id = 'paymentId2'

authorization = 'Bearer <token>'

result = payments_api.get_payment_by_id(
    payment_id,
    authorization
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


# Update Payment

Update a payment with accounts.

```python
def update_payment(self,
                  payment_id,
                  authorization,
                  body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `str` | Template, Required | - |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdatePaymentRequest`](../../doc/models/update-payment-request.md) | Body, Required | - |

## Response Type

**200**: Payment updated successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
payment_id = 'paymentId2'

authorization = 'Bearer <token>'

body = UpdatePaymentRequest(
    originator_account_id='2113b166-5873-42fd-85fe-5b1a02940d43',
    source_account_id='6de8a7e9-be79-4885-9b65-b25b11d38078',
    beneficiary_account_id='53b7aabd-97bc-4a4f-9f9c-1c1c69474889',
    organization_reference_id='ref_456'
)

result = payments_api.update_payment(
    payment_id,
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


# Review Payment

Manually review and approve or reject a payment requiring risk review.

```python
def review_payment(self,
                  payment_id,
                  authorization,
                  body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `uuid\|str` | Template, Required | Unique identifier of the payment to review |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`ReviewPaymentRequest`](../../doc/models/review-payment-request.md) | Body, Required | - |

## Response Type

**200**: Payment review completed successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`PaymentResponse`](../../doc/models/payment-response.md).

## Example Usage

```python
payment_id = '5a9c3e7f-2b1d-4f48-a6e0-8c4b2d1f9a3e'

authorization = 'Bearer <token>'

body = ReviewPaymentRequest(
    is_approved=True
)

result = payments_api.review_payment(
    payment_id,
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

