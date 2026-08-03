
# Tenant List Response

*This model accepts additional fields of type Any.*

## Structure

`TenantListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[Tenant]`](../../doc/models/tenant.md) | Required | List of tenants |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.tenant import Tenant
from tesserapiv1.models.tenant_list_response import TenantListResponse

tenant_list_response = TenantListResponse(
    data=[
        Tenant(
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
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

