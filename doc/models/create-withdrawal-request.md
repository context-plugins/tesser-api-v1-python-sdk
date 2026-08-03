
# Create Withdrawal Request

*This model accepts additional fields of type Any.*

## Structure

`CreateWithdrawalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `to_account_id` | `str` | Required | Destination account ID. |
| `from_currency` | `str` | Required | Source currency code. |
| `to_currency` | `str` | Required | Destination currency code. |
| `from_amount` | `str` | Optional | Amount to send. Required if to_amount is missing. |
| `to_amount` | `str` | Optional | Amount to receive. Required if from_amount is missing. |
| `tenant_id` | `str` | Optional | Optional tenant ID. |
| `from_account_id` | `str` | Required | Source account ID. |
| `from_network` | `str` | Required | Network for the withdrawal. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_withdrawal_request import CreateWithdrawalRequest

create_withdrawal_request = CreateWithdrawalRequest(
    to_account_id='to_account_id8',
    from_currency='from_currency2',
    to_currency='to_currency4',
    from_account_id='from_account_id6',
    from_network='from_network8',
    from_amount='from_amount6',
    to_amount='to_amount2',
    tenant_id='tenant_id0',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

