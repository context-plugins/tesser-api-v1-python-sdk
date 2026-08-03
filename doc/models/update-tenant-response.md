
# Update Tenant Response

*This model accepts additional fields of type Any.*

## Structure

`UpdateTenantResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data8`](../../doc/models/data-8.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.data_8 import Data8
from tesserapiv1.models.update_tenant_response import UpdateTenantResponse

update_tenant_response = UpdateTenantResponse(
    data=Data8(
        id='id0',
        workspace_id='workspace_id2',
        business_legal_name='business_legal_name4',
        business_dba='business_dba4',
        business_address_country='business_address_country8',
        business_street_address_1='business_street_address14',
        business_street_address_2='business_street_address22',
        business_city='business_city8',
        business_state='business_state6',
        business_legal_entity_identifier='business_legal_entity_identifier2',
        country='country4',
        webhook_url='webhook_url8',
        created_at='created_at8',
        updated_at='updated_at6',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

