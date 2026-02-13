# Utils Tutorial (Reusable Helpers)

This step introduces `viewflow.utils` for small, reusable building blocks used across the library.

## Example: `viewprop` for cached properties

```python
from viewflow.utils import viewprop

class PurchaseOrderSummary:
    def __init__(self, order):
        self.order = order

    @viewprop
    def total_cents(self):
        return int(self.order.amount * 100)
```

Why `viewprop`:
- It computes once per instance and allows overriding the computed value.
- It keeps expensive or repeated calculations centralized.

## Example: `DEFAULT` sentinel

```python
from viewflow.utils import DEFAULT

class PurchaseOrderService:
    def update_vendor(self, order, vendor=DEFAULT):
        if vendor is DEFAULT:
            return order  # no change requested
        order.vendor = vendor
        order.save()
        return order
```

Why `DEFAULT` is used:
- It distinguishes "not provided" from `None`, which can be a real value.

## Value Added

You gain a few patterns that keep configuration and computed attributes predictable.

## What You Can Do Now (Standalone)

- Use `viewprop` and `DEFAULT` in any Python code, without workflows or UI.
