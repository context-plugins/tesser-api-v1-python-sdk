
# Turnkey Stamp

Optional Turnkey stamp data for server-side signing

*This model accepts additional fields of type Any.*

## Structure

`TurnkeyStamp`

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

from tesserapiv1.models.turnkey_stamp import TurnkeyStamp

turnkey_stamp = TurnkeyStamp(
    stamp_header_name='stampHeaderName0',
    stamp_header_value='stampHeaderValue4',
    turnkey_body='turnkeyBody2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

