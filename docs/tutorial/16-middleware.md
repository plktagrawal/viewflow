# Middleware Tutorial (Request Integration)

This step introduces `viewflow.middleware` to connect Viewflow UI with the request lifecycle.

## Add the middleware

```python
MIDDLEWARE = [
    "viewflow.middleware.SiteMiddleware",
    "viewflow.middleware.HotwireTurboMiddleware",
    # ... other middleware
]
```

Why these entries:
- `SiteMiddleware` attaches `site` and `app` to `request.resolver_match` and checks permissions.
- `HotwireTurboMiddleware` adjusts status codes for Turbo form submissions.

## Value Added

Permissions and menu context become automatic once middleware is enabled.

## What You Can Do Now (Standalone)

- Add or remove middleware depending on how much Viewflow UI you use.
