# FSM Tutorial (PurchaseOrder)

This tutorial starts with the `viewflow.fsm` module only. The goal is to add safe, explicit state transitions to a PurchaseOrder without introducing any workflow or UI concepts yet.

## Step 1: Define the Django model

```python
from django.db import models

class PurchaseOrder(models.Model):
    number = models.CharField(max_length=64, unique=True)
    vendor = models.CharField(max_length=255)
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    status = models.CharField(max_length=32, default="DRAFT")
```

Why these fields:
- `status` is the only field the FSM needs. It stores the durable state in the database.
- `number`, `vendor`, and `amount` give the order enough context to make approval decisions.

## Step 2: Wrap the model with an FSM

```python
from viewflow import fsm

class PurchaseOrderState:
    DRAFT = "DRAFT"
    SUBMITTED = "SUBMITTED"
    APPROVED = "APPROVED"
    REJECTED = "REJECTED"

class PurchaseOrderFSM:
    state = fsm.State(PurchaseOrderState, default=PurchaseOrderState.DRAFT)

    def __init__(self, order: PurchaseOrder):
        self.order = order

    @state.getter()
    def _get_state(self):
        return self.order.status

    @state.setter()
    def _set_state(self, value):
        self.order.status = value

    @state.on_success()
    def _persist(self, descriptor, source, target, **kwargs):
        # Persist the new state after a successful transition.
        self.order.save()
```

Why these methods exist:
- The `getter`/`setter` bridge the FSM state to the real database field.
- `on_success` is where you persist changes, so the transition and save stay coupled.

## Step 3: Add transitions

```python
    @state.transition(
        source=PurchaseOrderState.DRAFT,
        target=PurchaseOrderState.SUBMITTED,
        label="Submit",
    )
    def submit(self):
        pass

    @state.transition(
        source=PurchaseOrderState.SUBMITTED,
        target=PurchaseOrderState.APPROVED,
        label="Approve",
        conditions=[lambda self: self.order.amount <= 5000],
        permission=lambda self, user: user.has_perm("orders.approve_po"),
    )
    def approve(self, user):
        pass

    @state.transition(
        source=PurchaseOrderState.SUBMITTED,
        target=PurchaseOrderState.REJECTED,
        label="Reject",
        permission=lambda self, user: user.has_perm("orders.reject_po"),
    )
    def reject(self, user, reason: str):
        self.order.rejection_reason = reason
```

Why these parameters matter:
- `source` and `target` define the only legal path the method can take.
- `label` provides a human-readable name (useful in admin or logs).
- `conditions` is a list so you can layer checks. Here, we cap auto-approval by amount.
- `permission` is a callable so you can apply per-user policy. It is denied by default.
- `user` and `reason` are explicit because this transition depends on external input.

## Step 4: Use the FSM

```python
order = PurchaseOrder(number="PO-1001", vendor="Acme", amount=1200)
order.save()

fsm_order = PurchaseOrderFSM(order)

fsm_order.submit()
# fsm_order.approve(request.user)
```

## Value Added

You now have explicit, testable state transitions with a built-in guardrail against invalid moves. The model itself stays simple, and the FSM wrapper keeps state logic centralized.

## What You Can Do Now (Standalone)

- Use `PurchaseOrderFSM` in services, management commands, or APIs.
- Enforce approval rules without any workflow or UI modules.
