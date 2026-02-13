# Workflow Tutorial (Approval Flow)

This step adds `viewflow.workflow` on top of the FSM model. We will build an approval flow that can run without any UI. The flow uses code-only nodes (`StartHandle`, `Handle`, `Function`, `If`, `End`).

## Step 1: Define a Process and Task model

```python
from viewflow.workflow.models import Process, Task

class PurchaseOrderProcess(Process):
    class Meta:
        proxy = True

class PurchaseOrderTask(Task):
    class Meta:
        proxy = True
```

Why proxy models:
- You keep the base workflow tables but can add behavior and defaults per flow.
- No migrations are required for the workflow models in this tutorial.

## Step 2: Define the flow

```python
from viewflow import this
from viewflow.workflow import flow
from .models import PurchaseOrderProcess, PurchaseOrderTask

class PurchaseOrderFlow(flow.Flow):
    process_class = PurchaseOrderProcess
    task_class = PurchaseOrderTask

    start = flow.StartHandle(this.initialize).Next(this.review)

    review = flow.Handle(this.review_decision).Next(this.route)

    route = flow.If(this.is_approved).Then(this.approved).Else(this.rejected)

    approved = flow.Function(this.on_approved).Next(this.end)
    rejected = flow.Function(this.on_rejected).Next(this.end)

    end = flow.End()

    def initialize(self, activation, order_number, vendor, amount):
        # `activation` gives access to the process and task at runtime.
        activation.process.data = {
            "number": order_number,
            "vendor": vendor,
            "amount": float(amount),
        }
        return activation.process

    def review_decision(self, activation, approved, reviewer):
        # This represents an external decision that comes back later.
        activation.process.data["approved"] = bool(approved)
        activation.process.data["reviewer"] = reviewer
        return activation.process

    def is_approved(self, activation):
        return bool(activation.process.data.get("approved"))

    def on_approved(self, activation):
        activation.process.data["decision"] = "APPROVED"
        activation.process.save()

    def on_rejected(self, activation):
        activation.process.data["decision"] = "REJECTED"
        activation.process.save()
```

Why these node types:
- `StartHandle` allows starting the process from code, which keeps this UI-free.
- `Handle` pauses the flow for an external decision and resumes later.
- `If` routes the process based on the decision.
- `Function` executes synchronous logic with an activation context.

Why parameters are passed:
- `activation` is required so you can read/write process/task data.
- `order_number`, `vendor`, `amount` are explicit to make the start input self-documenting.
- `approved` and `reviewer` capture the external decision, which is why `Handle` is used.

## Step 3: Run the flow without UI

```python
from .models import PurchaseOrderTask

# Starts the flow by executing the StartHandle node.
process = PurchaseOrderFlow.start.run(
    order_number="PO-2001",
    vendor="Globex",
    amount=7500,
)

# Database state after this call:
# - process table: 1 new row (status=NEW, data includes number/vendor/amount)
# - task table: 1 new row for the start task (status=DONE)
# - task table: 1 new row for the review task (status=NEW)

# Load the persisted Handle task created for the review step.
review_task = PurchaseOrderTask.objects.get(
    process=process,
    flow_task=PurchaseOrderFlow.review,
)

# Database state after this lookup:
# - no changes (this is a read of the persisted review task)

# Executes the Handle node with the external decision input.
PurchaseOrderFlow.review.run(
    review_task,
    approved=True,
    reviewer="alice",
)

# Database state after this call:
# - task table: review task moves NEW -> DONE
# - task table: route task created (status=NEW)
# - task table: either approved or rejected task created (status=NEW)
# - task table: function task completes and end task completes (status=DONE)
# - process table: data updated with approved/reviewer/decision
```

Why the `Task` lookup is needed:
- `Handle` nodes represent work that happens later, so you resume with the stored task.

## Where the data is stored

In this tutorial, the workflow stores the purchase order payload in `process.data`.
That is a JSON column on the `Process` model used to keep lightweight workflow data
without creating extra tables.

If you want the data in a dedicated `PurchaseOrder` model, you have two options:
- Create the `PurchaseOrder` record in `initialize()` and store its id in
    `process.data["purchase_order_id"]`.
- Or create a concrete `PurchaseOrderProcess` model (non-proxy) with a real
    foreign key to `PurchaseOrder`, which requires a migration.


## Second example: create a real `PurchaseOrder` record and store the id in the process data.


```python
from .models import PurchaseOrder

class PurchaseOrderFlow(flow.Flow):
    process_class = PurchaseOrderProcess
    task_class = PurchaseOrderTask

    start = flow.StartHandle(this.initialize).Next(this.review)

    review = flow.Handle(this.review_decision).Next(this.route)

    route = flow.If(this.is_approved).Then(this.approved).Else(this.rejected)

    approved = flow.Function(this.on_approved).Next(this.end)
    rejected = flow.Function(this.on_rejected).Next(this.end)

    end = flow.End()

    def initialize(self, activation, order_number, vendor, amount):
        order = PurchaseOrder.objects.create(
            number=order_number,
            vendor=vendor,
            amount=amount,
            status="SUBMITTED",
        )
        activation.process.data = {
            "purchase_order_id": order.pk,
        }
        return activation.process

    def review_decision(self, activation, approved, reviewer):
        activation.process.data["approved"] = bool(approved)
        activation.process.data["reviewer"] = reviewer
        return activation.process

    def is_approved(self, activation):
        return bool(activation.process.data.get("approved"))

    def on_approved(self, activation):
        order_id = activation.process.data.get("purchase_order_id")
        if order_id is not None:
            PurchaseOrder.objects.filter(pk=order_id).update(status="APPROVED")
        activation.process.data["decision"] = "APPROVED"
        activation.process.save()

    def on_rejected(self, activation):
        order_id = activation.process.data.get("purchase_order_id")
        if order_id is not None:
            PurchaseOrder.objects.filter(pk=order_id).update(status="REJECTED")
        activation.process.data["decision"] = "REJECTED"
        activation.process.save()
```

## Step 4: Run the second example

```python
from .models import PurchaseOrder, PurchaseOrderTask

# Starts the flow and creates a PurchaseOrder record.
process = PurchaseOrderFlow.start.run(
    order_number="PO-3001",
    vendor="Initech",
    amount=4200,
)

# Database state after this call:
# - purchaseorder table: 1 new row (status=SUBMITTED)
# - process table: 1 new row (data contains purchase_order_id)
# - task table: start task DONE, review task NEW

# Load the persisted Handle task created for the review step.
review_task = PurchaseOrderTask.objects.get(
    process=process,
    flow_task=PurchaseOrderFlow.review,
)

# Database state after this lookup:
# - no changes (this is a read of the persisted review task)

# Executes the Handle node with the external decision input.
PurchaseOrderFlow.review.run(
    review_task,
    approved=True,
    reviewer="alice",
)

# Database state after this call:
# - task table: review task DONE, route and function tasks processed, end task DONE
# - process table: data updated with approved/reviewer/decision
# - purchaseorder table: status updated to APPROVED (or REJECTED if approved=False)

# Optional: verify the PurchaseOrder status.
PurchaseOrder.objects.get(pk=process.data["purchase_order_id"]).status
```

Why this works:
- The workflow remains the source of truth for process state.
- The `PurchaseOrder` model holds business data and can be queried independently.
- Storing only the id keeps the process data minimal and avoids duplication.

## Value Added

You can now orchestrate a multi-step approval process with persistence and branching. This is more than a single FSM transition because it creates a task history and handles long-running steps.

## What You Can Do Now (Standalone)

- Drive approvals from background jobs, APIs, or CLI tools.
- Persist task history and process state without any UI components.
