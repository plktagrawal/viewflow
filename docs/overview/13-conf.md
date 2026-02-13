# Configuration

The `viewflow.conf` module defines Viewflow-specific settings stored under the `VIEWFLOW` namespace.

## Key Concepts

- `VIEWFLOW` settings are merged with defaults at runtime.
- `WIDGET_RENDERERS` config maps Django widgets to Viewflow renderers.
- `AUTOREGISTER` controls automatic middleware registration.

## Use Cases

- Override widget rendering globally without touching templates.
- Control automatic middleware behavior in different environments.

## Design Decisions

- Namespaced settings avoid collisions with other Django settings.
- Settings reload on `setting_changed` to support test isolation.
