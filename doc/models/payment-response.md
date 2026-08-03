
# Payment Response

*This model accepts additional fields of type Any.*

## Structure

`PaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data6`](../../doc/models/data-6.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from tesserapiv1.models.data_6 import Data6
from tesserapiv1.models.payment_response import PaymentResponse

payment_response = PaymentResponse(
    data=Data6(
        id='id0',
        workspace_id='workspace_id2',
        direction=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        payment_type=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        from_amount='from_amount6',
        from_currency='from_currency2',
        to_amount='to_amount2',
        to_currency='to_currency4',
        risk_status=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
        created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        expires_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        organization_reference_id='organization_reference_id8',
        source_account_id='source_account_id8',
        originator_account_id='originator_account_id0',
        beneficiary_account_id='beneficiary_account_id6',
        from_network='from_network8',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

