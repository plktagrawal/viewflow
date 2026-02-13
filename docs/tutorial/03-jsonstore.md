# JSON Store Tutorial (Process Data)

This step adds `viewflow.jsonstore` to store PurchaseOrder data directly in the workflow process record. It builds on the flow from the previous step and removes the need for extra tables for small payloads.

## Step 1: Add JSON-backed fields

```python
from viewflow import jsonstore
from viewflow.workflow.models import Process

class PurchaseOrderProcess(Process):
    number = jsonstore.CharField(max_length=64)
    vendor = jsonstore.CharField(max_length=255)
    amount = jsonstore.DecimalField(max_digits=12, decimal_places=2)
    approved = jsonstore.BooleanField(default=False)

    class Meta:
        proxy = True
```

Why JSON fields:
- Process data often changes during a workflow and does not need joins.
- JSON-backed fields avoid migration churn for small, evolving data.

## Step 2: Update the flow to use typed fields

```python
class PurchaseOrderFlow(flow.Flow):
    process_class = PurchaseOrderProcess

    def initialize(self, activation, order_number, vendor, amount):
        activation.process.number = order_number
        activation.process.vendor = vendor
        activation.process.amount = amount
        return activation.process

    def review_decision(self, activation, approved, reviewer):
        activation.process.approved = bool(approved)
        activation.process.data["reviewer"] = reviewer
        return activation.process
```

Why keep `reviewer` in `data`:
- It is optional metadata that does not need a dedicated typed field.

## Value Added

You now get typed access to JSON data while keeping the workflow persistence model unchanged.

## What You Can Do Now (Standalone)

- Use `jsonstore` on any model to keep small structured data inside one column.
- Combine typed JSON fields with workflows or use them independently.
