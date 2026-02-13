# Views Tutorial (CRUD for PurchaseOrder)

This step introduces `viewflow.views` and shows how to build CRUD screens for a PurchaseOrder model. It builds on the `Site` and viewset from the previous step.

## Step 1: Create a viewset

```python
from viewflow.urls import ModelViewset
from .models import PurchaseOrder

class PurchaseOrderViewset(ModelViewset):
    model = PurchaseOrder
    list_columns = ["number", "vendor", "amount", "status"]
```

Why these parameters:
- `model` tells the viewset which model to operate on.
- `list_columns` keeps the list page readable and avoids heavy columns.

## Step 2: Attach to the site

```python
from viewflow.urls import Site
from .viewsets import PurchaseOrderViewset

site.viewsets.append(PurchaseOrderViewset())
```

## Value Added

You now get list, detail, create, update, and delete screens without custom view code.

## What You Can Do Now (Standalone)

- Use `ModelViewset` for any Django model to get CRUD UI quickly.
