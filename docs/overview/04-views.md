# Views

The `viewflow.views` module contains reusable Django class-based views for CRUD, listing, and bulk actions. These views are designed to plug into `viewflow.urls` viewsets.

## Key Concepts

- List, detail, create, update, and delete views for models.
- Bulk action support (delete and custom actions).
- Filtering and searching mixins for list views.

## Use Cases

- Quickly building CRUD screens for Django models.
- Providing list pages with sorting, filtering, and search.
- Bulk delete or custom actions from list pages.

## Design Decisions

- Views delegate permissions to viewsets when provided, keeping policy centralized.
- Column abstractions support both model fields and computed properties.
- The view API mirrors Django CBVs to reduce learning curve.

## Typical Entry Points

- `ListModelView`, `DetailModelView`, `CreateModelView`, `UpdateModelView`, `DeleteModelView`.
- Bulk actions in `viewflow.views.actions`.
