# URLs

The `viewflow.urls` module provides class-based routing (viewsets) and a navigation shell (Site and Application). It is the backbone for building structured, nested URL hierarchies and menu-driven UIs.

## Key Concepts

- `Viewset`: Declarative URL container that collects `_path` definitions and nested routes.
- `Application` and `Site`: Menu-aware viewsets used to build app shells and navigation.
- `route`: Helper to declare nested viewsets.
- `current_viewset_reverse`: Template-friendly URL reversing within a viewset hierarchy.

## Use Cases

- Building modular CRUD applications with predictable URL structures.
- Creating navigation shells that expose multiple apps and flows.
- Embedding workflow viewsets alongside standard Django views.

## Design Decisions

- Declarative URL collection via naming conventions keeps routing readable and explicit.
- Namespace chaining supports nested viewsets without manual URL wiring.
- `Site` and `Application` provide UI context (menu data, permissions) alongside routing.

## Typical Entry Points

- `Viewset`, `Application`, `Site`, and `route` from `viewflow.urls`.
