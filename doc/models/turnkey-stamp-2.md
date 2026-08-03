
# Turnkey Stamp 2

*This model accepts additional fields of type Any.*

## Structure

`TurnkeyStamp2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `stamp_header_name` | `str` | Required | - |
| `stamp_header_value` | `str` | Required | - |
| `turnkey_body` | `str` | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.turnkey_stamp_2 import TurnkeyStamp2

turnkey_stamp_2 = TurnkeyStamp2(
    stamp_header_name='stampHeaderName4',
    stamp_header_value='stampHeaderValue0',
    turnkey_body='turnkeyBody6',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

