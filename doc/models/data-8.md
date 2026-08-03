
# Data 8

*This model accepts additional fields of type Any.*

## Structure

`Data8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the tenant |
| `workspace_id` | `str` | Required | Workspace ID the tenant belongs to |
| `business_legal_name` | `str` | Required | Legal business name |
| `business_dba` | `str` | Required | DBA - Doing Business As |
| `business_address_country` | `str` | Required | Country code in ISO 3166-1 format |
| `business_street_address_1` | `str` | Required | Street address line 1 (for businesses). |
| `business_street_address_2` | `str` | Required | Street address line 2 (for businesses). |
| `business_city` | `str` | Required | City (for businesses). |
| `business_state` | `str` | Required | State/region (for businesses). |
| `business_legal_entity_identifier` | `str` | Required | Legal Entity Identifier (for businesses). |
| `country` | `str` | Required | Country code derived from business address |
| `webhook_url` | `str` | Required | Webhook URL for payment creation notifications |
| `created_at` | `str` | Required | Creation timestamp in ISO 8601 format |
| `updated_at` | `str` | Required | Last update timestamp in ISO 8601 format |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.data_8 import Data8

data_8 = Data8(
    id='id8',
    workspace_id='workspace_id0',
    business_legal_name='business_legal_name8',
    business_dba='business_dba8',
    business_address_country='business_address_country4',
    business_street_address_1='business_street_address18',
    business_street_address_2='business_street_address20',
    business_city='business_city4',
    business_state='business_state4',
    business_legal_entity_identifier='business_legal_entity_identifier0',
    country='country2',
    webhook_url='webhook_url4',
    created_at='created_at6',
    updated_at='updated_at4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

