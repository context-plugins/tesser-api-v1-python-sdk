
# Execute Payment Request Dto

*This model accepts additional fields of type Any.*

## Structure

`ExecutePaymentRequestDto`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `signature` | `str` | Required | Signature for the specified payment step. |
| `turnkey_stamp` | [`TurnkeyStamp2`](../../doc/models/turnkey-stamp-2.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.execute_payment_request_dto import ExecutePaymentRequestDto
from tesserapiv1.models.turnkey_stamp_2 import TurnkeyStamp2

execute_payment_request_dto = ExecutePaymentRequestDto(
    signature='signature6',
    turnkey_stamp=TurnkeyStamp2(
        stamp_header_name='stampHeaderName0',
        stamp_header_value='stampHeaderValue4',
        turnkey_body='turnkeyBody2',
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

