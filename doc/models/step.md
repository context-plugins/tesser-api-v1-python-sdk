
# Step

*This model accepts additional fields of type Any.*

## Structure

`Step`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the step. |
| `transfer_id` | `str` | Required | ID of the parent payment/transfer. |
| `step_sequence` | `int` | Required | Step sequence number (0-based or 1-based).<br><br>**Constraints**: `>= -9007199254740991`, `<= 9007199254740991` |
| `step_type` | [`StepType`](../../doc/models/step-type.md) | Required | - |
| `from_account_asset_id` | `str` | Optional | Source account asset ID for this step. |
| `from_account_id` | `str` | Optional | Source account ID for this step. |
| `from_amount` | `str` | Required | Amount sent in this step. |
| `from_currency` | `str` | Required | Currency code sent in this step. |
| `to_account_asset_id` | `str` | Optional | Destination account asset ID for this step. |
| `to_account_id` | `str` | Optional | Destination account ID for this step. |
| `to_amount` | `str` | Required | Amount received in this step. |
| `to_currency` | `str` | Required | Currency code received in this step. |
| `transaction_hash` | `str` | Optional | Blockchain transaction hash (for crypto steps). |
| `fees` | [`List[Fee1]`](../../doc/models/fee-1.md) | Optional | List of fees associated with this step. |
| `provider_key` | [`ProviderKey`](../../doc/models/provider-key.md) | Optional | Provider key used for this step (if applicable). |
| `status` | [`Status1`](../../doc/models/status-1.md) | Required | - |
| `status_reasons` | `List[str]` | Optional | Array of reasons explaining the current status (if any). |
| `submitted_at` | `datetime` | Optional | Submitted timestamp. |
| `confirmed_at` | `datetime` | Optional | Confirmed timestamp. |
| `finalized_at` | `datetime` | Optional | Finalized timestamp. |
| `completed_at` | `datetime` | Optional | Completed timestamp. |
| `failed_at` | `datetime` | Optional | Failed timestamp. |
| `created_at` | `datetime` | Required | ISO 8601 timestamp of creation. |
| `updated_at` | `datetime` | Required | ISO 8601 timestamp of last update. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from tesserapiv1.models.status_1 import Status1
from tesserapiv1.models.step import Step
from tesserapiv1.models.step_type import StepType

step = Step(
    id='id8',
    transfer_id='transfer_id4',
    step_sequence=168,
    step_type=StepType.STABLECOIN_TRANSFER,
    from_amount='from_amount4',
    from_currency='from_currency0',
    to_amount='to_amount0',
    to_currency='to_currency2',
    status=Status1.CREATED,
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    from_account_asset_id='from_account_asset_id8',
    from_account_id='from_account_id4',
    to_account_asset_id='to_account_asset_id8',
    to_account_id='to_account_id6',
    transaction_hash='transaction_hash6',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

