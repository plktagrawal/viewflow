# Fields Tutorial (Composite Keys)

This step introduces `viewflow.fields` for advanced model fields. It does not change the workflow; it shows how to handle composite identifiers when you need them.

## Example: Composite key for line items

```python
from django.db import models
from viewflow.fields import CompositeKey

class PurchaseOrderLine(models.Model):
    order_number = models.CharField(max_length=64)
    line_number = models.PositiveIntegerField()
    sku = models.CharField(max_length=64)
    quantity = models.PositiveIntegerField()

    id = CompositeKey(["order_number", "line_number"])
```

Why `CompositeKey`:
- Some integrations use natural keys instead of synthetic IDs.
- This field provides a JSON-serializable key and supports lookups across columns.

## Value Added

You can model legacy or external identifiers without rewriting your schema, and the field still supports Django lookups.

## What You Can Do Now (Standalone)

- Use `CompositeKey` for any model that needs multi-column identity.
