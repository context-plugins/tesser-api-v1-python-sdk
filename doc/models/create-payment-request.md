
# Create Payment Request

*This model accepts additional fields of type Any.*

## Structure

`CreatePaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `from_currency` | `str` | Required | Source currency code (e.g., 'USDC'). See GET /currencies for supported values.<br><br>**Constraints**: *Minimum Length*: `1` |
| `to_currency` | `str` | Required | Destination currency code (e.g., 'USD'). See GET /currencies for supported values.<br><br>**Constraints**: *Minimum Length*: `1` |
| `from_amount` | `str` | Optional | Amount to send in source currency units. Required if to_amount is not provided. |
| `to_amount` | `str` | Optional | Amount to receive in destination currency units. Required if from_amount is not provided. |
| `from_network` | `str` | Optional | Blockchain network for source currency (e.g., 'POLYGON'). See GET /networks for supported values.<br><br>**Constraints**: *Minimum Length*: `1` |
| `to_network` | `str` | Optional | Blockchain network for destination currency (if applicable). See GET /networks for supported values.<br><br>**Constraints**: *Minimum Length*: `1` |
| `organization_reference_id` | `str` | Optional | Optional external reference ID for the organization. |
| `originator_account_id` | `str` | Optional | ID of the account originating the payment. |
| `source_account_id` | `str` | Optional | ID of the source account (e.g., wallet). |
| `beneficiary_account_id` | `str` | Optional | ID of the beneficiary account. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_payment_request import CreatePaymentRequest

create_payment_request = CreatePaymentRequest(
    from_currency='from_currency6',
    to_currency='to_currency4',
    from_amount='from_amount8',
    to_amount='to_amount4',
    from_network='from_network0',
    to_network='to_network4',
    organization_reference_id='organization_reference_id0',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

