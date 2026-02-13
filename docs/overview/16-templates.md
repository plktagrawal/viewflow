# Templates

The `viewflow.templates` module provides the HTML templates for Viewflow views and pages.

## Key Concepts

- Base layout templates for the application shell.
- Templates for CRUD views and workflow task pages.
- Shared includes for menus and UI elements.

## Use Cases

- Rendering default UI for viewsets and workflow pages.
- Overriding templates in project apps for custom branding.

## Design Decisions

- Template paths are namespaced under `viewflow` to avoid collisions.
- Includes are kept small to encourage overrides without rewriting full pages.
