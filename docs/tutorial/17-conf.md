# Configuration Tutorial (VIEWFLOW settings)

This step introduces `viewflow.conf` and the `VIEWFLOW` settings namespace.

## Example: Disable auto-registration

```python
VIEWFLOW = {
    "AUTOREGISTER": False
}
```

Why this parameter:
- It prevents automatic middleware registration if you want explicit control.

## Example: Renderer overrides (used earlier)

```python
VIEWFLOW = {
    "WIDGET_RENDERERS": {
        "django.forms.TextInput": "myapp.renderers.PurchaseOrderTextRenderer"
    }
}
```

## Value Added

You can configure Viewflow behavior without changing code.

## What You Can Do Now (Standalone)

- Centralize Viewflow settings in a single namespace.
