
# Create Deposit Request

*This model accepts additional fields of type Any.*

## Structure

`CreateDepositRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `from_currency` | `str` | Required | Source currency code. |
| `to_currency` | `str` | Required | Destination currency code. |
| `from_amount` | `str` | Optional | Amount to send. Required if to_amount is missing. |
| `to_amount` | `str` | Optional | Amount to receive. Required if from_amount is missing. |
| `tenant_id` | `str` | Optional | Optional tenant ID. |
| `to_account_id` | `str` | Required | Destination account ID. |
| `to_network` | `str` | Required | Network for the deposit. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_deposit_request import CreateDepositRequest

create_deposit_request = CreateDepositRequest(
    from_currency='from_currency6',
    to_currency='to_currency8',
    to_account_id='to_account_id2',
    to_network='to_network6',
    from_amount='from_amount0',
    to_amount='to_amount6',
    tenant_id='tenant_id4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

