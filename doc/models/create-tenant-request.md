
# Create Tenant Request

*This model accepts additional fields of type Any.*

## Structure

`CreateTenantRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `business_legal_name` | `str` | Required | Legal name of the business tenant.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `255` |
| `business_dba` | `str` | Optional | Doing Business As name (optional).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_address_country` | `str` | Optional | Country code for the business address.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `business_street_address_1` | `str` | Optional | Street address line 1 (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_street_address_2` | `str` | Optional | Street address line 2 (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_city` | `str` | Optional | City (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_state` | `str` | Optional | State/region (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_legal_entity_identifier` | `str` | Optional | Legal Entity Identifier (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `webhook_url` | `str` | Optional | Webhook URL that will receive events related to this tenant (optional). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_tenant_request import CreateTenantRequest

create_tenant_request = CreateTenantRequest(
    business_legal_name='business_legal_name6',
    business_dba='business_dba6',
    business_address_country='business_address_country8',
    business_street_address_1='business_street_address16',
    business_street_address_2='business_street_address22',
    business_city='business_city2',
    webhook_url='https://acme.com/webhooks/tesser',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

