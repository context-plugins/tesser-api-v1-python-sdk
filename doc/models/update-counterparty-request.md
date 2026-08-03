
# Update Counterparty Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateCounterpartyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classification` | [`Classification`](../../doc/models/classification.md) | Optional | - |
| `tenant_id` | `uuid\|str` | Optional | Updated tenant ID. |
| `individual_first_name` | `str` | Optional | Updated first name. Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_last_name` | `str` | Optional | Updated last name. Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_address_country` | `str` | Optional | Updated individual country code.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `business_legal_name` | `str` | Optional | Updated business legal name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_dba` | `str` | Optional | Updated business DBA.<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_address_country` | `str` | Optional | Updated business country code.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.classification import Classification
from tesserapiv1.models.update_counterparty_request import UpdateCounterpartyRequest

update_counterparty_request = UpdateCounterpartyRequest(
    classification=Classification.INDIVIDUAL,
    tenant_id='00001cfc-0000-0000-0000-000000000000',
    individual_first_name='individual_first_name8',
    individual_last_name='individual_last_name4',
    individual_address_country='individual_address_country8',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

