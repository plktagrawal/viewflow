# Forms Tutorial (Renderer Customization)

This step introduces `viewflow.forms`. It keeps the PurchaseOrder views but customizes form rendering.

## Step 1: Override widget renderers

```python
# settings.py
VIEWFLOW = {
    "WIDGET_RENDERERS": {
        "django.forms.TextInput": "myapp.renderers.PurchaseOrderTextRenderer"
    }
}
```

Why this setting:
- Viewflow looks up widget renderers by class name, so you can override globally.

## Step 2: Define a renderer

```python
from viewflow.forms.renderers import WidgetRenderer

class PurchaseOrderTextRenderer(WidgetRenderer):
    tag = "vf-field-input"
```

Why `tag` is set:
- The tag name controls which frontend component is used for the widget.

## Value Added

You can keep Django forms but align the UI with your design system.

## What You Can Do Now (Standalone)

- Customize rendering for specific widgets without rewriting forms or views.
