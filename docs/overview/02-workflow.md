# Workflow

The `viewflow.workflow` module is a workflow engine for Django. It provides a graph of nodes (tasks), activations that manage task state, and persistence models for process/task history.

## Key Concepts

- `Flow`: Class-based graph definition composed of nodes.
- `Node`: Base class for tasks and routing nodes (start, view, function, gateway, end).
- `Activation`: Runtime object that manages task execution and state transitions.
- `Process` and `Task`: Persistent models that store workflow state and history.
- Tokens and status enums: Track execution paths and state.

## Use Cases

- Business processes like approvals, onboarding, and service requests.
- Complex, multi-step user journeys with branching and joins.
- Long-running processes that need persistence and audit trails.

## Design Decisions

- Declarative class-based DSL: nodes are declared in the class body and collected at class creation time.
- Forward references via `this`: flows can reference nodes before they are defined.
- Persistent state: process and task models keep runtime state in the database.
- Activation-driven execution: each task runs through an activation object with FSM-backed status changes.
- Pluggable locking: flow-level locks can be customized per deployment.

## Typical Entry Points

- `Flow`, `Node`, `Activation`, and status enums from `viewflow.workflow`.
- Workflow nodes and viewsets in `viewflow.workflow.flow`.
- Process and task models in `viewflow.workflow.models`.
