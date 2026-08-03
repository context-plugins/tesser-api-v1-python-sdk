
# Fee 1

*This model accepts additional fields of type Any.*

## Structure

`Fee1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fee_amount` | `str` | Required | Fee amount. |
| `fee_currency` | `str` | Required | Fee currency code. |
| `mtype` | `str` | Required | Fee type (e.g., 'gas', 'provider'). |
| `metadata` | `Any` | Optional | Additional metadata for the fee (JSON). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.fee_1 import Fee1

fee_1 = Fee1(
    fee_amount='fee_amount8',
    fee_currency='fee_currency8',
    mtype='type0',
    metadata=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

