
# Pagination

Pagination details

*This model accepts additional fields of type Any.*

## Structure

`Pagination`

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

from tesserapiv1.models.pagination import Pagination

pagination = Pagination(
    page=17.58,
    limit=146.72,
    total=255.86,
    total_pages=208.24,
    has_next=False,
    has_prev=False,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

