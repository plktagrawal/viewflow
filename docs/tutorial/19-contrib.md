# Contrib Tutorial (Optional Integrations)

This step introduces `viewflow.contrib` for optional features that sit on top of the UI stack.

## Example: Add authentication UI

```python
from django.urls import path
from viewflow.contrib.auth import AuthViewset

urlpatterns = [
    path("accounts/", AuthViewset().urls),
]
```

Why this viewset:
- It provides login, logout, password management, and profile views.

## Example: Include Django admin

```python
from viewflow.contrib.admin import Admin

site.viewsets.append(Admin())
```

Why this adapter:
- It keeps Django admin accessible inside the Viewflow site shell.

## Value Added

You can assemble a full app shell with auth and admin without custom wiring.

## What You Can Do Now (Standalone)

- Add or remove integrations without touching core workflow logic.
