# Apps

The `viewflow.apps` module defines the base `AppConfig` for Viewflow.

## Key Concepts

- `ViewflowConfig` sets the package name and label.

## Use Cases

- Install `viewflow` as a Django app without clashing with `viewflow.workflow`.

## Design Decisions

- A dedicated label (`viewflow_base`) keeps the base package separate from workflow app labels.
