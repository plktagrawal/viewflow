# URLs Tutorial (Introducing the UI Shell)

This step introduces `viewflow.urls` and starts the UI stack. We will register the PurchaseOrder flow so it has routes, but we will still keep view code minimal.

## Step 1: Define a Site and Application

```python
from django.urls import path
from viewflow.urls import Site
from viewflow.workflow.flow import FlowAppViewset
from .flows import PurchaseOrderFlow

site = Site(title="Purchasing")

site.viewsets = [
    FlowAppViewset(PurchaseOrderFlow, icon="receipt"),
]

urlpatterns = [
    path("", site.urls),
]
```

Why these parameters:
- `FlowAppViewset(PurchaseOrderFlow, icon=...)` attaches the flow to a navigable viewset.
- `Site` provides a menu shell and permission checks.
- `path("", site.urls)` is the entry point for the UI routing tree.

## Value Added

Your workflow now has a URL structure and can be attached to an application shell.

## What You Can Do Now (Standalone)

- Use `Site` and `FlowAppViewset` to expose workflows without building custom URL patterns.
