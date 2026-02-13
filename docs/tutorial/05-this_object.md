# This Object Tutorial (Forward References)

This step introduces `viewflow.this_object` and the `this` helper. It makes class-level graphs and transitions readable by allowing forward references.

## Example: Flow forward references

```python
from viewflow import this
from viewflow.workflow import flow

class PurchaseOrderFlow(flow.Flow):
    start = flow.StartHandle(this.initialize).Next(this.review)
    review = flow.Handle(this.review_decision).Next(this.route)
    route = flow.If(this.is_approved).Then(this.approved).Else(this.rejected)
    approved = flow.Function(this.on_approved).Next(this.end)
    rejected = flow.Function(this.on_rejected).Next(this.end)
    end = flow.End()
```

Why `this` is used:
- Nodes are declared before all methods and nodes exist in the class body.
- `this` defers resolution until the flow class is constructed.

## Example: FSM condition forward reference

```python
class PurchaseOrderFSM:
    state = fsm.State(PurchaseOrderState, default=PurchaseOrderState.DRAFT)

    @state.transition(
        source=PurchaseOrderState.SUBMITTED,
        target=PurchaseOrderState.APPROVED,
        conditions=[this.can_auto_approve],
    )
    def approve(self):
        pass

    def can_auto_approve(self):
        return self.order.amount <= 5000
```

Why the condition is passed this way:
- It keeps the transition definition close to the transition itself.
- It avoids string-based lookups and keeps type checking simple.

## Value Added

You can keep flow and FSM definitions declarative without reordering methods or splitting classes.

## What You Can Do Now (Standalone)

- Use `this` anywhere you need forward references inside class bodies.
