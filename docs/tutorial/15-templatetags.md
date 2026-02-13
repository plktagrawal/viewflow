# Template Tags Tutorial (Workflow Data in Templates)

This step introduces `viewflow.templatetags` for template helpers.

## Example: Include process data

```django
{% load workflow %}

{% include_process_data process %}
```

Why this tag:
- It picks the most specific template available and falls back gracefully.

## Example: Resolve URLs inside viewsets

```django
{% load viewflow %}

{% reverse viewset "detail" pk=object.pk %}
```

Why `reverse` is used:
- It respects viewset namespaces and nested routing.

## Value Added

You can keep templates declarative while still accessing workflow data and routing.

## What You Can Do Now (Standalone)

- Use the tags in any Django template that renders Viewflow pages.
