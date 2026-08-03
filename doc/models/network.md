
# Network

*This model accepts additional fields of type Any.*

## Structure

`Network`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Required | Network key/identifier (e.g., 'POLYGON', 'ETHEREUM') |
| `name` | `str` | Required | Display name for the network (e.g., 'Polygon') |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.network import Network

network = Network(
    key='key4',
    name='name4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

