
# Currency

*This model accepts additional fields of type Any.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Display name for the currency (e.g., 'Circle USD') |
| `key` | `str` | Required | Currency code/key (e.g., 'USDC', 'USD') |
| `decimals` | `float` | Required | Number of decimal places for the currency |
| `network` | `str` | Required | Blockchain network (e.g., 'POLYGON') or null for fiat currencies. See GET /networks for supported values. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.currency import Currency

currency = Currency(
    name='name0',
    key='key0',
    decimals=155.54,
    network='network4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

