
# Payment Type

Type of payment operation: 'payment' (wallet-to-wallet), 'offramp' (crypto-to-fiat), 'onramp' (fiat-to-crypto), 'withdrawal', 'deposit', or 'transfer'.

## Enumeration

`PaymentType`

## Fields

| Name |
|  --- |
| `WITHDRAWAL` |
| `DEPOSIT` |
| `ONRAMP` |
| `OFFRAMP` |
| `PAYMENT` |
| `TRANSFER` |

## Example

```python
from tesserapiv1.models.payment_type import PaymentType

payment_type = PaymentType.PAYMENT
```

