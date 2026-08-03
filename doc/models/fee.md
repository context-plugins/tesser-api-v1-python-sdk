
# Fee

*This model accepts additional fields of type Any.*

## Structure

`Fee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fee_amount` | `str` | Required | Fee amount. |
| `fee_currency` | `str` | Required | Fee currency code. |
| `mtype` | `str` | Required | Fee type (e.g., 'gas', 'provider'). |
| `metadata` | `Any` | Optional | Additional metadata for the fee. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.fee import Fee

fee = Fee(
    fee_amount='fee_amount0',
    fee_currency='fee_currency0',
    mtype='type8',
    metadata=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

