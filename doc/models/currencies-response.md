
# Currencies Response

*This model accepts additional fields of type Any.*

## Structure

`CurrenciesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[Currency]`](../../doc/models/currency.md) | Required | List of all supported currencies |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.currencies_response import CurrenciesResponse
from tesserapiv1.models.currency import Currency

currencies_response = CurrenciesResponse(
    data=[
        Currency(
            name='name0',
            key='key0',
            decimals=174.24,
            network='network6',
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

