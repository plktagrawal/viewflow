# FSM

The `viewflow.fsm` module provides a finite state machine (FSM) layer for Django models. It lets you define state fields and transitions with conditions and permissions, then enforce those transitions at runtime.

## Key Concepts

- `State`: A descriptor that stores and exposes the current state of an object.
- `Transition`: Represents a move from a source state to a target state, with optional conditions and permissions.
- `TransitionNotAllowed`: Raised when a transition is not permitted or conditions are not met.

## Use Cases

- Model lifecycle management (draft -> review -> published).
- Approval chains and gated transitions.
- Restricting state changes based on user permissions or object data.

## Design Decisions

- Transitions are declared on methods, enabling clean domain logic and readable code.
- Permissions default to deny unless explicitly allowed, making transitions safe by default.
- Conditions can be callables or forward references, allowing transitions to be defined before helper methods exist.

## Typical Entry Points

- `State`, `Transition`, and `TransitionNotAllowed` from the `viewflow.fsm` package.
- Optional view/admin mixins in `viewflow.fsm.viewset` and `viewflow.fsm.admin` for UI integration.
