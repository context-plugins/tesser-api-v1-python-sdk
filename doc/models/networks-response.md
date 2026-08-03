
# Networks Response

*This model accepts additional fields of type Any.*

## Structure

`NetworksResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[Network]`](../../doc/models/network.md) | Required | List of all supported networks |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.network import Network
from tesserapiv1.models.networks_response import NetworksResponse

networks_response = NetworksResponse(
    data=[
        Network(
            key='key0',
            name='name0',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

