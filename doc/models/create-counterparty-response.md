
# Create Counterparty Response

*This model accepts additional fields of type Any.*

## Structure

`CreateCounterpartyResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data`](../../doc/models/data.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_counterparty_response import CreateCounterpartyResponse
from tesserapiv1.models.data import Data

create_counterparty_response = CreateCounterpartyResponse(
    data=Data(
        id='id0',
        workspace_id='workspace_id2',
        classification=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        created_at='created_at8',
        updated_at='updated_at6',
        tenant_id='tenant_id0',
        individual_first_name='individual_first_name2',
        individual_last_name='individual_last_name6',
        individual_address_country='individual_address_country2',
        individual_date_of_birth='individual_date_of_birth6',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

