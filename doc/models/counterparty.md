
# Counterparty

*This model accepts additional fields of type Any.*

## Structure

`Counterparty`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the counterparty. |
| `workspace_id` | `str` | Required | Workspace this counterparty belongs to. |
| `classification` | [`Classification`](../../doc/models/classification.md) | Required | - |
| `tenant_id` | `str` | Optional | Optional reference to a tenant entity. |
| `individual_first_name` | `str` | Optional | First name (for individuals). Secure field, returned based on include_secure. |
| `individual_last_name` | `str` | Optional | Last name (for individuals). Secure field, returned based on include_secure. |
| `individual_address_country` | `str` | Optional | Country code (for individuals). |
| `individual_date_of_birth` | `str` | Optional | Date of birth (for individuals). Secure field, returned based on include_secure. |
| `individual_national_identification_number` | `str` | Optional | National identification number (for individuals). Secure field, returned based on include_secure. |
| `individual_street_address_1` | `str` | Optional | Street address line 1 (for individuals). Secure field, returned based on include_secure. |
| `individual_street_address_2` | `str` | Optional | Street address line 2 (for individuals). Secure field, returned based on include_secure. |
| `individual_city` | `str` | Optional | City (for individuals). Secure field, returned based on include_secure. |
| `individual_state` | `str` | Optional | State/region (for individuals). Secure field, returned based on include_secure. |
| `individual_postal_code` | `str` | Optional | Postal code (for individuals). Secure field, returned based on include_secure. |
| `business_legal_name` | `str` | Optional | Legal business name (for businesses). |
| `business_dba` | `str` | Optional | DBA - Doing Business As name (for businesses). |
| `business_address_country` | `str` | Optional | Country code (for businesses). |
| `business_street_address_1` | `str` | Optional | Street address line 1 (for businesses). Secure field, returned based on include_secure. |
| `business_street_address_2` | `str` | Optional | Street address line 2 (for businesses). Secure field, returned based on include_secure. |
| `business_city` | `str` | Optional | City (for businesses). Secure field, returned based on include_secure. |
| `business_state` | `str` | Optional | State/region (for businesses). Secure field, returned based on include_secure. |
| `business_legal_entity_identifier` | `str` | Optional | Legal Entity Identifier (for businesses). Secure field, returned based on include_secure. |
| `created_at` | `str` | Required | Creation timestamp in ISO 8601 format. |
| `updated_at` | `str` | Required | Last update timestamp in ISO 8601 format. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.classification import Classification
from tesserapiv1.models.counterparty import Counterparty

counterparty = Counterparty(
    id='id8',
    workspace_id='workspace_id0',
    classification=Classification.INDIVIDUAL,
    created_at='created_at6',
    updated_at='updated_at6',
    tenant_id='tenant_id8',
    individual_first_name='individual_first_name0',
    individual_last_name='individual_last_name6',
    individual_address_country='individual_address_country0',
    individual_date_of_birth='individual_date_of_birth4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

