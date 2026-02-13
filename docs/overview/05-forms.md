# Forms

The `viewflow.forms` module provides form layout helpers and widget renderers that translate Django form widgets into Viewflow UI components.

## Key Concepts

- `WidgetRenderer` classes map widgets to custom tags (e.g., `vf-field-input`).
- Layout elements can infer form fields and structure automatically.
- Renderer registry is configurable via `VIEWFLOW["WIDGET_RENDERERS"]`.

## Use Cases

- Rendering Django forms with a consistent UI.
- Customizing how specific widgets are rendered without rewriting views.
- Building structured form layouts that drive both UI and view configuration.

## Design Decisions

- Renderer lookup is type-based and walks widget MRO for flexibility.
- Rendering builds XML elements directly, keeping templates thin.
- Settings-based overrides make per-project customization straightforward.

## Typical Entry Points

- `viewflow.forms.renderers.WidgetRenderer` and the renderer registry.
- Layout helpers like `FormLayout` and `Span` in `viewflow.forms`.
