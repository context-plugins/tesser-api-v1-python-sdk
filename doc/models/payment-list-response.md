
# Payment List Response

*This model accepts additional fields of type Any.*

## Structure

`PaymentListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[Data7]`](../../doc/models/data-7.md) | Required | - |
| `pagination` | [`Pagination2`](../../doc/models/pagination-2.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example

```python
import dateutil.parser
import jsonpickle

from tesserapiv1.models.data_7 import Data7
from tesserapiv1.models.direction_1 import Direction1
from tesserapiv1.models.pagination_2 import Pagination2
from tesserapiv1.models.payment_list_response import PaymentListResponse
from tesserapiv1.models.payment_type import PaymentType
from tesserapiv1.models.risk_status import RiskStatus

payment_list_response = PaymentListResponse(
    data=[
        Data7(
            id='id0',
            workspace_id='workspace_id2',
            direction=Direction1.INTERNAL,
            payment_type=PaymentType.WITHDRAWAL,
            from_amount='from_amount6',
            from_currency='from_currency2',
            to_amount='to_amount2',
            to_currency='to_currency4',
            risk_status=RiskStatus.APPROVED,
            created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            expires_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            organization_reference_id='organization_reference_id8',
            source_account_id='source_account_id8',
            originator_account_id='originator_account_id0',
            beneficiary_account_id='beneficiary_account_id6',
            from_network='from_network8',
            additional_properties={
                'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
            }
        )
    ],
    pagination=Pagination2(
        page=17.58,
        limit=146.72,
        total=255.86,
        total_pages=208.24,
        has_next=False,
        has_prev=False,
        additional_properties={
            'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
        }
    ),
    additional_properties={
        'exampleAdditionalProperty': jsonpickle.decode('{"key1":"val1","key2":"val2"}')
    }
)
```

