# Utils

The `viewflow.utils` module contains shared helpers used throughout the library.

## Key Concepts

- `viewprop`: A property descriptor that supports per-instance overrides.
- `DEFAULT`: A sentinel used to distinguish explicit values from defaults.
- `Icon`: Helper for rendering icon HTML safely.
- Permission helpers and string utilities.

## Use Cases

- Caching derived attributes on viewsets and views.
- Building UI elements with icon metadata.
- Centralizing small utilities used by multiple modules.

## Design Decisions

- Lightweight helpers avoid pulling heavy dependencies into core modules.
- `DEFAULT` and `viewprop` enable consistent patterns across the codebase.
