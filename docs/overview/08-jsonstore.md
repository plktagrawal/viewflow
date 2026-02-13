# JSON Store

The `viewflow.jsonstore` module provides typed JSON-backed fields that store data inside a JSON column on the model while exposing attribute-style access.

## Key Concepts

- `JSONFieldMixin`: Binds a logical field to a JSON column.
- Typed fields like `CharField`, `DateTimeField`, `DecimalField`, etc.
- Conversion hooks (`to_json`, `from_json`) for reliable serialization.

## Use Cases

- Process data stored in a single JSON column to avoid extra joins.
- Rapid prototyping where schema changes are frequent.
- Storing small, structured data alongside workflows.

## Design Decisions

- Descriptor-based access keeps the API similar to standard Django fields.
- JSON transforms allow key-based lookups without custom SQL.
- Typed fields ensure data is stored in a consistent JSON format.
