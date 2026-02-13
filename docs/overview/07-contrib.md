# Contrib

The `viewflow.contrib` module provides optional integrations that can be added to a Viewflow site when needed.

## Key Concepts

- `AuthViewset`: Drop-in authentication UI and profile views.
- `Admin`: Adapter to include Django admin inside a Viewflow site.
- `plotly`: Dashboard placeholders and viewsets for analytics.

## Use Cases

- Add an auth section without custom wiring.
- Expose Django admin through the same UI shell.
- Embed dashboards for reporting in a Viewflow site.

## Design Decisions

- Keep optional features separate from core to avoid hard dependencies.
- Use the same viewset patterns as the rest of the UI for consistency.
