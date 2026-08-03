
# Update Payment Request

*This model accepts additional fields of type Any.*

## Structure

`UpdatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `originator_account_id` | `str` | Required | ID of the account originating the payment. |
| `source_account_id` | `str` | Required | ID of the source account (e.g., wallet). |
| `beneficiary_account_id` | `str` | Required | ID of the beneficiary account. |
| `organization_reference_id` | `str` | Optional | Optional external reference ID to update. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.update_payment_request import UpdatePaymentRequest

update_payment_request = UpdatePaymentRequest(
    originator_account_id='originator_account_id6',
    source_account_id='source_account_id8',
    beneficiary_account_id='beneficiary_account_id0',
    organization_reference_id='organization_reference_id2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

