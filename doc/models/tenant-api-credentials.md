
# Tenant Api Credentials

*This model accepts additional fields of type Any.*

## Structure

`TenantApiCredentials`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_id` | `str` | Required | Auth0 M2M Client ID |
| `client_secret` | `str` | Required | Auth0 M2M Client Secret (only shown once!) |
| `token_endpoint` | `str` | Required | Auth0 token endpoint URL |
| `audience` | `str` | Required | API audience for token requests |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.tenant_api_credentials import TenantApiCredentials

tenant_api_credentials = TenantApiCredentials(
    client_id='client_id8',
    client_secret='client_secret4',
    token_endpoint='token_endpoint8',
    audience='audience2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

