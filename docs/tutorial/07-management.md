# Management Tutorial (Flow Export)

This step adds `viewflow.management` for operational tooling. It does not change your flow logic but gives you documentation and debugging outputs.

## Export a flow diagram

```bash
python manage.py flowexport yourapp/flows.PurchaseOrderFlow --format svg --output po-flow.svg
```

Why these parameters:
- `yourapp/flows.PurchaseOrderFlow` identifies the flow class by app label and module path.
- `--format` chooses between `svg` and `bpmn` for different audiences.
- `--output` writes the diagram to a file for documentation.

## Value Added

You can visualize and share your workflow without a UI layer.

## What You Can Do Now (Standalone)

- Export any flow for reviews, audits, or team documentation.
