# This Object

The `viewflow.this_object` module provides the `this` helper for forward references in class bodies.

## Key Concepts

- `this`: A proxy that defers attribute and method resolution until runtime.
- `ThisObject` and `ThisMethod`: Internal reference objects used by `this`.

## Use Cases

- Defining workflow graphs where nodes reference other nodes declared later.
- FSM conditions and permissions that are methods defined below the transition.

## Design Decisions

- Forward references are resolved against class instances, avoiding string-based lookups.
- The API mirrors `self` usage patterns to keep flow definitions readable.
