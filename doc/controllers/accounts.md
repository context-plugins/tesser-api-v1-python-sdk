# Accounts

```python
accounts_api = client.accounts
```

## Class Name

`AccountsApi`

## Methods

* [Find All](../../doc/controllers/accounts.md#find-all)
* [Create Bank](../../doc/controllers/accounts.md#create-bank)
* [Create Wallet](../../doc/controllers/accounts.md#create-wallet)
* [Find One 2](../../doc/controllers/accounts.md#find-one-2)
* [Update](../../doc/controllers/accounts.md#update)


# Find All

Retrieve all accounts (both bank and wallet accounts) for your workspace.

```python
def find_all(self,
            authorization,
            mtype=None,
            tenant_id=None,
            counterparty_id=None,
            include_sensitive=None)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `mtype` | [`Type41`](../../doc/models/type-41.md) | Query, Optional | Filter by account type |
| `tenant_id` | `str` | Query, Optional | Filter by tenant ID. At most one of tenant_id or counterparty_id may be provided. |
| `counterparty_id` | `str` | Query, Optional | Filter by counterparty ID. At most one of tenant_id or counterparty_id may be provided. |
| `include_sensitive` | `bool` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

**200**: Accounts retrieved successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AccountListResponse`](../../doc/models/account-list-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

result = accounts_api.find_all(authorization)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Create Bank

Create a new fiat bank account.

```python
def create_bank(self,
               authorization,
               body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateBankRequest`](../../doc/models/create-bank-request.md) | Body, Required | Bank account details |

## Response Type

**201**: Bank account created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CreateBankResponse`](../../doc/models/create-bank-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreateBankRequest(
    name='Operating Account - EU',
    bank_name='Chase Bank',
    bank_code_type='SWIFT',
    bank_identifier_code='CHASUS33',
    bank_account_number='123456789',
    counterparty_id='2a7e1c9f-4b3d-4a82-b6e0-8f5c2d1a9b3e'
)

result = accounts_api.create_bank(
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


# Create Wallet

Create a new stablecoin wallet account.

```python
def create_wallet(self,
                 authorization,
                 body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateWalletRequest`](../../doc/models/create-wallet-request.md) | Body, Required | Wallet account details |

## Response Type

**201**: Wallet account created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CreateWalletResponse`](../../doc/models/create-wallet-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreateWalletRequest(
    workspace_id='b53f6690-3242-4942-9907-885779632832',
    name='Treasury Wallet (Omnibus)',
    mtype=Type3.STABLECOIN_ETHEREUM,
    signature='eyJwdWJsaWNLZXkiOiJwdWJfZXhhbXBsZSIsInNpZ25hdHVyZSI6InNpZ19leGFtcGxlIiwic2NoZW1lIjoiRUQyNTUxOSJ9'
)

result = accounts_api.create_wallet(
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


# Find One 2

Retrieve a specific account (wallet or bank) by its unique identifier

```python
def find_one_2(self,
              id,
              authorization,
              include_sensitive=None)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | Account ID (UUID) |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `include_sensitive` | `bool` | Query, Optional | If true, includes sensitive fields like bank_account_number. |

## Response Type

**200**: Account retrieved successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`AccountResponse`](../../doc/models/account-response.md).

## Example Usage

```python
id = '7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b'

authorization = 'Bearer <token>'

result = accounts_api.find_one_2(
    id,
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


# Update

Update an existing account's information.

```python
def update(self,
          id,
          authorization,
          body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | Account ID (UUID) |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateAccountRequest`](../../doc/models/update-account-request.md) | Body, Required | - |

## Response Type

**200**: Account updated successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`UpdateAccountResponse`](../../doc/models/update-account-response.md).

## Example Usage

```python
id = '7a3d8f2e-6b4c-4a91-b8e5-2f9c1d7e3a0b'

authorization = 'Bearer <token>'

body = UpdateAccountRequest(
    name='Updated Treasury Wallet'
)

result = accounts_api.update(
    id,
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

