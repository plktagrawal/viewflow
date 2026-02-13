# Management

The `viewflow.management` module contains Django management commands for workflow tooling.

## Key Concepts

- `flowexport`: Exports a flow graph to SVG or BPMN.

## Use Cases

- Generating workflow diagrams for documentation.
- Validating flow structure during development.

## Design Decisions

- Command uses the same chart generation logic as the runtime workflow visualization.
- Supports rendering either plain SVG or BPMN for external tooling.
