
# Create Bank Request

*This model accepts additional fields of type Any.*

## Structure

`CreateBankRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspace_id` | `str` | Optional | ID of the workspace. |
| `name` | `str` | Required | Name of the bank account.<br><br>**Constraints**: *Minimum Length*: `1` |
| `bank_name` | `str` | Required | Name of the bank.<br><br>**Constraints**: *Minimum Length*: `1` |
| `bank_code_type` | `str` | Required | Type of bank code (e.g., 'SWIFT').<br><br>**Constraints**: *Minimum Length*: `1` |
| `bank_identifier_code` | `str` | Required | Bank identifier code value.<br><br>**Constraints**: *Minimum Length*: `1` |
| `bank_account_number` | `str` | Required | Bank account number (IBAN, etc).<br><br>**Constraints**: *Minimum Length*: `1` |
| `counterparty_id` | `str` | Optional | ID of the counterparty owner. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_bank_request import CreateBankRequest

create_bank_request = CreateBankRequest(
    name='Operating Account - EU',
    bank_name='Chase Bank',
    bank_code_type='SWIFT',
    bank_identifier_code='CHASUS33',
    bank_account_number='123456789',
    workspace_id='b53f6690-3242-4942-9907-885779632832',
    counterparty_id='counterparty_id4',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

