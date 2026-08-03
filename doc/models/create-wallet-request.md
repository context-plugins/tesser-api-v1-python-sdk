
# Create Wallet Request

*This model accepts additional fields of type Any.*

## Structure

`CreateWalletRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspace_id` | `str` | Required | ID of the workspace. |
| `tenant_id` | `str` | Optional | ID of the tenant that owns this wallet (optional). At most one of tenant_id or counterparty_id may be provided. |
| `counterparty_id` | `str` | Optional | ID of the counterparty that owns this wallet (optional). At most one of tenant_id or counterparty_id may be provided. |
| `name` | `str` | Required | Name of the wallet account.<br><br>**Constraints**: *Minimum Length*: `1` |
| `mtype` | [`Type3`](../../doc/models/type-3.md) | Required | - |
| `signature` | `str` | Required | A cryptographic stamp used to verify the integrity and authenticity of the request. This ensures the request was signed by an authorized key. See Documentation > Signing for more details. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.create_wallet_request import CreateWalletRequest
from tesserapiv1.models.type_3 import Type3

create_wallet_request = CreateWalletRequest(
    workspace_id='b53f6690-3242-4942-9907-885779632832',
    name='Treasury Wallet EU',
    mtype=Type3.STABLECOIN_STELLAR,
    signature='eyJwdWJsaWNLZXkiOiJwdWJfZXhhbXBsZSIsInNpZ25hdHVyZSI6InNpZ19leGFtcGxlIiwic2NoZW1lIjoiRUQyNTUxOSJ9',
    tenant_id='44031e7e-d416-45f0-a46b-ded12b9751ca',
    counterparty_id='96339002-c92e-4422-995f-39599528659b',
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

