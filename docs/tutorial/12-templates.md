# Templates Tutorial (View Overrides)

This step introduces `viewflow.templates` and shows how to override templates for PurchaseOrder screens.

## Step 1: Add a template override

Create a template at:

```
templates/orders/purchaseorder_detail.html
```

```django
{% extends "viewflow/views/detail.html" %}

{% block title %}Purchase Order {{ object.number }}{% endblock %}
```

Why this path:
- Viewflow looks for app/model-specific templates first, then falls back to defaults.

## Value Added

You can customize the UI per model or per app without changing any view code.

## What You Can Do Now (Standalone)

- Override detail, list, and form templates using standard Django patterns.
