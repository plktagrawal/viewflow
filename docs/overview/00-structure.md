# Library Structure

Viewflow is a Django-first library that layers a workflow engine and reusable UI over standard Django models, views, and URLs. The project is organized so the workflow engine (processes, tasks, nodes) and the UI tooling (viewsets, views, forms, templates, components) can be used independently or together.

## Core Concepts

- Workflows are defined as class-based graphs (`workflow`) and can be attached to Django models (`Process`, `Task`).
- Finite state machines (`fsm`) provide state transitions with permissions and conditions.
- Viewsets and views (`urls`, `views`) supply reusable CRUD building blocks and navigation.
- Form rendering (`forms`) maps Django widgets into Viewflow UI components.
- Frontend assets (`components`, `static`, `templates`) provide the UI layer.

## Submodule Map

- `fsm`: Finite state machine helpers for model lifecycle transitions.
- `workflow`: Workflow engine, nodes, activations, and persistence models.
- `urls`: Class-based routing and viewsets, plus `Site`/`Application` shells.
- `views`: CRUD views, list/detail, bulk actions, filtering, and search.
- `forms`: Form layout and widget renderers for Viewflow UI.
- `components`: Frontend components (TS/SCSS) used by Viewflow templates.
- `jsonstore`: Typed JSON-backed fields for process data storage.
- `fields`: Specialized model fields like composite keys.
- `utils`: Shared helpers like `viewprop`, `Icon`, and permission helpers.
- `this_object`: Forward reference helper (`this`) used in flow definitions.
- `middleware`: Request integration and Turbo-specific behavior.
- `conf`: Settings wrapper (`VIEWFLOW` namespace) and defaults.
- `apps`: AppConfig that sets the base label for the package.
- `contrib`: Optional integrations (auth UI, admin adapter, dashboards).
- `templatetags`: Template tags for viewset URLs and workflow data.
- `management`: Django management commands (e.g., flow export).
- `templates`: HTML templates for views and workflow UI.
- `static`: Static files (JS/CSS/images) for the UI.
- `locale`: Translations for UI strings.

## Design Decisions

- Django-native integration: models, views, URLs, and permissions follow Django conventions.
- Declarative configuration: workflows, viewsets, and renderers are declared as classes.
- Extensible UI: form rendering and frontend components are replaceable or overridable.
- Optional modules: `contrib` integrations are kept separate to avoid coupling.
