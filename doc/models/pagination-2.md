
# Pagination 2

*This model accepts additional fields of type Any.*

## Structure

`Pagination2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `float` | Required | Current page number |
| `limit` | `float` | Required | Items per page |
| `total` | `float` | Required | Total number of items |
| `total_pages` | `float` | Required | Total number of pages |
| `has_next` | `bool` | Required | Has next page |
| `has_prev` | `bool` | Required | Has previous page |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.pagination_2 import Pagination2

pagination_2 = Pagination2(
    page=99.46,
    limit=226.32,
    total=117.18,
    total_pages=91.2,
    has_next=False,
    has_prev=False,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

