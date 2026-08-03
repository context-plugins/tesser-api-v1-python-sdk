
# Data 7

*This model accepts additional fields of type Any.*

## Structure

`Data7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the payment |
| `workspace_id` | `str` | Required | Workspace ID the payment belongs to |
| `organization_reference_id` | `str` | Optional | Optional external reference ID. |
| `direction` | [`Direction1`](../../doc/models/direction-1.md) | Required | - |
| `payment_type` | [`PaymentType`](../../doc/models/payment-type.md) | Required | - |
| `source_account_id` | `str` | Optional | ID of the source account (paying wallet). |
| `originator_account_id` | `str` | Optional | ID of the originator account. |
| `beneficiary_account_id` | `str` | Optional | ID of the beneficiary account. |
| `from_amount` | `str` | Required | Amount to send. |
| `from_currency` | `str` | Required | Source currency code. |
| `from_network` | `str` | Optional | Source blockchain network. |
| `to_amount` | `str` | Required | Amount to receive. |
| `to_currency` | `str` | Required | Destination currency code. |
| `to_network` | `str` | Optional | Destination blockchain network. |
| `risk_status` | [`RiskStatus`](../../doc/models/risk-status.md) | Required | - |
| `risk_status_reasons` | `List[str]` | Optional | List of reasons for risk status. |
| `risk_reviewed_by` | `str` | Optional | ID of the user who performed the risk review. |
| `risk_reviewed_at` | `datetime` | Optional | Timestamp of risk review. |
| `balance_status` | [`BalanceStatus`](../../doc/models/balance-status.md) | Optional | Balance reservation status. |
| `balance_reserved_at` | `datetime` | Optional | Timestamp when balance was reserved. |
| `steps` | [`List[Step]`](../../doc/models/step.md) | Optional | Optional list of system-generated steps that make up this payment/transfer route. |
| `created_at` | `datetime` | Required | ISO 8601 timestamp of creation. |
| `updated_at` | `datetime` | Required | ISO 8601 timestamp of last update. |
| `expires_at` | `datetime` | Required | ISO 8601 timestamp when the quote expires. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from tesserapiv1.models.data_7 import Data7
from tesserapiv1.models.direction_1 import Direction1
from tesserapiv1.models.payment_type import PaymentType
from tesserapiv1.models.risk_status import RiskStatus

data_7 = Data7(
    id='id4',
    workspace_id='workspace_id6',
    direction=Direction1.INBOUND,
    payment_type=PaymentType.ONRAMP,
    from_amount='from_amount0',
    from_currency='from_currency6',
    to_amount='to_amount6',
    to_currency='to_currency8',
    risk_status=RiskStatus.UNCHECKED,
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    expires_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    organization_reference_id='organization_reference_id2',
    source_account_id='source_account_id8',
    originator_account_id='originator_account_id6',
    beneficiary_account_id='beneficiary_account_id0',
    from_network='from_network2',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

