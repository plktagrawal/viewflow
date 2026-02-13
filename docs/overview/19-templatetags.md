# Template Tags

The `viewflow.templatetags` module provides template tags and filters for Viewflow templates.

## Key Concepts

- Viewset URL reversing tags (`reverse`, `current_viewset_reverse`).
- Workflow data tags (`include_process_data`, `include_task_data`).
- FSM admin tools (`change_form_fsm_tools`).
- Permission filters for workflow tasks (`can_view`, `can_assign`, `can_execute`).

## Use Cases

- Embed workflow process/task data blocks in templates.
- Resolve URLs inside viewset-aware templates.
- Add FSM actions to Django admin change forms.

## Design Decisions

- Tags encapsulate view logic so templates stay declarative.
- Data tags fall back to default templates when app-specific templates are missing.
