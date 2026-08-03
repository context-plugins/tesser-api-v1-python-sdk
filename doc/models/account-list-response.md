
# Account List Response

*This model accepts additional fields of type Any.*

## Structure

`AccountListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[AccountListItem]`](../../doc/models/account-list-item.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import jsonpickle

from tesserapiv1.models.account_list_item import AccountListItem
from tesserapiv1.models.account_list_response import AccountListResponse
from tesserapiv1.models.mtype import Type

account_list_response = AccountListResponse(
    data=[
        AccountListItem(
            id='id0',
            mtype=Type.FIAT_BANK,
            name='name0',
            created_at='created_at8',
            updated_at='updated_at6',
            workspace_id='b53f6690-3242-4942-9907-885779632832',
            tenant_id='tenant_id0',
            counterparty_id='counterparty_id6',
            bank_name='bank_name6',
            bank_code_type='bank_code_type6',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

