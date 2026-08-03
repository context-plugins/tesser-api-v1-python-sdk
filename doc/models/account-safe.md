
# Account Safe

*This model accepts additional fields of type Any.*

## Structure

`AccountSafe`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier for the account. |
| `workspace_id` | `str` | Optional | ID of the workspace. |
| `tenant_id` | `str` | Optional | Tenant ID (optional - if provided, this account is associated with a tenant). At most one of tenant_id or counterparty_id may be set. |
| `counterparty_id` | `str` | Optional | Counterparty ID (optional - if provided, this account is associated with a counterparty). At most one of tenant_id or counterparty_id may be set. |
| `mtype` | [`Type`](../../doc/models/type.md) | Required | - |
| `name` | `str` | Required | Account name. |
| `bank_name` | `str` | Optional | Bank name (for fiat accounts). |
| `bank_code_type` | `str` | Optional | Bank code type (e.g., SWIFT, BIC). |
| `bank_identifier_code` | `str` | Optional | Bank identifier code value. |
| `crypto_wallet_address` | `str` | Optional | Crypto wallet address (for wallet accounts). |
| `created_at` | `str` | Required | Creation timestamp. |
| `updated_at` | `str` | Required | Last update timestamp. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.account_safe import AccountSafe
from tesserapiv1.models.mtype import Type

account_safe = AccountSafe(
    id='id2',
    mtype=Type.STABLECOIN_SOLANA,
    name='name2',
    created_at='created_at0',
    updated_at='updated_at8',
    workspace_id='b53f6690-3242-4942-9907-885779632832',
    tenant_id='tenant_id2',
    counterparty_id='counterparty_id8',
    bank_name='bank_name8',
    bank_code_type='bank_code_type8',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

