
# Update Tenant Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateTenantRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `business_legal_name` | `str` | Optional | Updated legal business name.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `business_dba` | `str` | Optional | Updated DBA name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_address_country` | `str` | Optional | Updated business country code.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `webhook_url` | `str` | Optional | Updated webhook URL. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.update_tenant_request import UpdateTenantRequest

update_tenant_request = UpdateTenantRequest(
    business_legal_name='business_legal_name6',
    business_dba='business_dba6',
    business_address_country='business_address_country2',
    webhook_url='webhook_url2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

