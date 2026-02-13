# Apps Tutorial (AppConfig)

This step introduces `viewflow.apps`. It does not change the PurchaseOrder flow but explains how the app is registered.

## What it does

`ViewflowConfig` sets the base app label to `viewflow_base`, which avoids conflicts with `viewflow.workflow` labels.

Why this matters:
- Django uses app labels for permissions and migrations.
- Keeping base and workflow apps distinct avoids collisions.

## Value Added

You can install the base package and workflow package side by side without naming conflicts.

## What You Can Do Now (Standalone)

- Reference Viewflow apps in `INSTALLED_APPS` with predictable labels.
