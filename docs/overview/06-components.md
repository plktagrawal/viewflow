# Components

The `viewflow.components` module contains frontend components (TypeScript and SCSS) that back the Viewflow UI. These components are referenced by templates and form renderers.

## Key Concepts

- Web-component style UI primitives (fields, cards, lists, pages).
- Shared styles and behavior across the application shell.

## Use Cases

- Consistent UI for forms, lists, modals, and workflow pages.
- Reusable building blocks for custom pages.

## Design Decisions

- Components are modular and composable, reducing template complexity.
- Frontend logic lives beside styles for easier maintenance.
- Components are framework-agnostic, avoiding tight coupling to a specific frontend framework.
