# Counterparties

```python
counterparties_api = client.counterparties
```

## Class Name

`CounterpartiesApi`

## Methods

* [Create](../../doc/controllers/counterparties.md#create)
* [Find All 1](../../doc/controllers/counterparties.md#find-all-1)
* [Find One](../../doc/controllers/counterparties.md#find-one)
* [Update 1](../../doc/controllers/counterparties.md#update-1)


# Create

Create a new counterparty for your workspace.

A counterparty is any external party that your organization transacts with,
such as vendors, customers, or partners.

**Classifications:**

- **individual**: A natural person (requires first/last name)
- **business**: A legal entity (requires legal name)

```python
def create(self,
          authorization,
          body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`CreateCounterpartyRequest`](../../doc/models/create-counterparty-request.md) | Body, Required | - |

## Response Type

**201**: Counterparty created successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CreateCounterpartyResponse`](../../doc/models/create-counterparty-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

body = CreateCounterpartyRequest(
    classification=Classification.INDIVIDUAL,
    individual_first_name='John',
    individual_last_name='Doe',
    individual_address_country='US',
    individual_date_of_birth='1980-01-01',
    individual_national_identification_number='123456789',
    individual_street_address_1='123 Main St',
    individual_street_address_2='Apt 4B',
    individual_city='New York',
    individual_state='NY',
    individual_postal_code='10001'
)

result = counterparties_api.create(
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


# Find All 1

Retrieve all counterparties for your workspace with optional filtering.

Use query parameters to filter results:

- **classification**: Filter by 'individual' or 'business'

```python
def find_all_1(self,
              authorization,
              classification=None,
              include_secure=None)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`Classification71`](../../doc/models/classification-71.md) | Query, Optional | Filter by classification |
| `include_secure` | `bool` | Query, Optional | Include secure fields (PII) |

## Response Type

**200**: Counterparties retrieved successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CounterpartyListResponse`](../../doc/models/counterparty-list-response.md).

## Example Usage

```python
authorization = 'Bearer <token>'

result = counterparties_api.find_all_1(authorization)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Details coming soon | `ApiException` |


# Find One

Retrieve a specific counterparty by its unique identifier

```python
def find_one(self,
            id,
            authorization,
            classification=None,
            include_secure=None)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `classification` | [`Classification72`](../../doc/models/classification-72.md) | Query, Optional | Filter by classification ('individual' or 'business'). |
| `include_secure` | `bool` | Query, Optional | Include secure fields (PII) |

## Response Type

**200**: Counterparty retrieved successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CounterpartyResponse`](../../doc/models/counterparty-response.md).

## Example Usage

```python
id = '3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f'

authorization = 'Bearer <token>'

result = counterparties_api.find_one(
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


# Update 1

Update an existing counterparty's information.

Only provide the fields you want to update. At least one field must be provided.

**Note:** If changing classification from 'individual' to 'business' (or vice versa),
make sure to also provide the appropriate fields for the new classification.

```python
def update_1(self,
            id,
            authorization,
            body)
```

## Authentication

This endpoint requires [bearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Template, Required | Counterparty ID (UUID) |
| `authorization` | `str` | Header, Required | Bearer token for authentication.<br><br>To obtain a token, make a request to Auth0:<br><br>```bash<br>curl --request POST \<br>  --url https://dev-awqy75wdabpsnsvu.us.auth0.com/oauth/token \<br>  --header 'content-type: application/json' \<br>  --data '{<br>    "client_id":"YOUR_CLIENT_ID",<br>    "client_secret":"YOUR_CLIENT_SECRET",<br>    "audience":"https://sandbox.tesserx.co",<br>    "grant_type":"client_credentials"<br>  }'<br>```<br><br>The response will contain an `access_token` field which should be used as the Bearer token. |
| `body` | [`UpdateCounterpartyRequest`](../../doc/models/update-counterparty-request.md) | Body, Required | - |

## Response Type

**200**: Counterparty updated successfully

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`UpdateCounterpartyResponse`](../../doc/models/update-counterparty-response.md).

## Example Usage

```python
id = '3e9a7c2f-1b8d-4e56-a0f3-5c2d8b1e9a7f'

authorization = 'Bearer <token>'

body = UpdateCounterpartyRequest(
    additional_properties={
        'individual_street_address1': jsonpickle.decode('"789 New St"'),
        'individual_city': jsonpickle.decode('"Los Angeles"'),
        'individual_state': jsonpickle.decode('"CA"'),
        'individual_postal_code': jsonpickle.decode('"90001"')
    }
)

result = counterparties_api.update_1(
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

