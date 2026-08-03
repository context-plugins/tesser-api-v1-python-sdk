
# Create Counterparty Request

*This model accepts additional fields of type Any.*

## Structure

`CreateCounterpartyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `classification` | [`Classification`](../../doc/models/classification.md) | Required | - |
| `tenant_id` | `uuid\|str` | Optional | ID of the tenant entity (optional). |
| `individual_first_name` | `str` | Optional | First name (required if classification is 'individual'). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_last_name` | `str` | Optional | Last name (required if classification is 'individual'). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_address_country` | `str` | Optional | ISO 3166-1 alpha-2 or alpha-3 country code.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `individual_date_of_birth` | `str` | Optional | Date of birth (for individuals).<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_national_identification_number` | `str` | Optional | National identification number (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_street_address_1` | `str` | Optional | Street address line 1 (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_street_address_2` | `str` | Optional | Street address line 2 (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_city` | `str` | Optional | City (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_state` | `str` | Optional | State/region (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `individual_postal_code` | `str` | Optional | Postal code (for individuals). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_legal_name` | `str` | Optional | Legal business name (required if classification is 'business').<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_dba` | `str` | Optional | Doing Business As name (optional).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_address_country` | `str` | Optional | ISO 3166-1 alpha-2 or alpha-3 country code.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `3`, *Pattern*: `^[A-Za-z]{2,3}$` |
| `business_street_address_1` | `str` | Optional | Street address line 1 (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_street_address_2` | `str` | Optional | Street address line 2 (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_city` | `str` | Optional | City (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_state` | `str` | Optional | State/region (for businesses).<br><br>**Constraints**: *Maximum Length*: `255` |
| `business_legal_entity_identifier` | `str` | Optional | Legal Entity Identifier (for businesses). Secure field, returned based on include_secure.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.classification import Classification
from tesserapiv1.models.create_counterparty_request import CreateCounterpartyRequest

create_counterparty_request = CreateCounterpartyRequest(
    classification=Classification.INDIVIDUAL,
    tenant_id='00001b5e-0000-0000-0000-000000000000',
    individual_first_name='individual_first_name8',
    individual_last_name='individual_last_name2',
    individual_address_country='individual_address_country8',
    individual_date_of_birth='individual_date_of_birth2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

