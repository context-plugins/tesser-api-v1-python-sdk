
# Transfer Step

*This model accepts additional fields of type Any.*

## Structure

`TransferStep`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the step. |
| `transfer_id` | `str` | Required | ID of the parent payment/transfer. |
| `step_sequence` | `int` | Required | Step sequence number (0-based or 1-based).<br><br>**Constraints**: `>= -9007199254740991`, `<= 9007199254740991` |
| `step_type` | [`StepType`](../../doc/models/step-type.md) | Required | - |
| `from_account_asset_id` | `str` | Optional | Source account asset ID for this step. |
| `from_amount` | `str` | Required | Amount sent in this step. |
| `from_currency` | `str` | Required | Currency code sent in this step. |
| `to_account_asset_id` | `str` | Optional | Destination account asset ID for this step. |
| `to_amount` | `str` | Required | Amount received in this step. |
| `to_currency` | `str` | Required | Currency code received in this step. |
| `transaction_hash` | `str` | Optional | Blockchain transaction hash (for crypto steps). |
| `fees` | [`List[Fee1]`](../../doc/models/fee-1.md) | Optional | List of fees associated with this step. |
| `provider_key` | [`ProviderKey`](../../doc/models/provider-key.md) | Optional | Provider key used for this step (if applicable). |
| `status` | [`Status`](../../doc/models/status.md) | Required | - |
| `status_reasons` | `List[str]` | Optional | Array of reasons explaining the current status (if any). |
| `submitted_at` | `datetime` | Optional | Submitted timestamp. |
| `confirmed_at` | `datetime` | Optional | Confirmed timestamp. |
| `finalized_at` | `datetime` | Optional | Finalized timestamp. |
| `completed_at` | `datetime` | Optional | Completed timestamp. |
| `failed_at` | `datetime` | Optional | Failed timestamp. |
| `created_at` | `datetime` | Required | ISO 8601 timestamp of creation. |
| `updated_at` | `datetime` | Required | ISO 8601 timestamp of last update. |
| `from_account_id` | `str` | Optional | Source account ID for this step. |
| `to_account_id` | `str` | Optional | Destination account ID for this step. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from tesserapiv1.models.fee_1 import Fee1
from tesserapiv1.models.provider_key import ProviderKey
from tesserapiv1.models.status import Status
from tesserapiv1.models.step_type import StepType
from tesserapiv1.models.transfer_step import TransferStep

transfer_step = TransferStep(
    id='id8',
    transfer_id='transfer_id4',
    step_sequence=186,
    step_type=StepType.ONRAMP,
    from_amount='from_amount4',
    from_currency='from_currency0',
    to_amount='to_amount0',
    to_currency='to_currency2',
    status=Status.CREATED,
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    from_account_asset_id='from_account_asset_id8',
    to_account_asset_id='to_account_asset_id2',
    transaction_hash='transaction_hash6',
    fees=[
        Fee1(
            fee_amount='fee_amount2',
            fee_currency='fee_currency8',
            mtype='type0',
            metadata=jsonpickle.decode('{"key1":"val1","key2":"val2"}'),
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    provider_key=ProviderKey.ALFRED,
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

