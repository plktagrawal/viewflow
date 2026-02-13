# Fields

The `viewflow.fields` module provides specialized model fields that extend Django's behavior.

## Key Concepts

- `CompositeKey`: A virtual primary key that combines multiple columns into a JSON-serializable key.

## Use Cases

- Representing composite identifiers for legacy schemas.
- Building natural keys for models without adding synthetic IDs.

## Design Decisions

- Implemented as a virtual field that participates in lookups.
- Custom delete handling ensures consistent behavior across the composite key.
