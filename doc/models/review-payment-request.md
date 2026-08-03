
# Review Payment Request

*This model accepts additional fields of type Any.*

## Structure

`ReviewPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `is_approved` | `bool` | Required | Whether to approve (true) or reject (false) the payment. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.review_payment_request import ReviewPaymentRequest

review_payment_request = ReviewPaymentRequest(
    is_approved=False,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

