# Middleware

The `viewflow.middleware` module integrates Viewflow context into Django request handling and provides Turbo-specific behavior.

## Key Concepts

- `SiteMiddleware`: Adds site/app context to `request.resolver_match` and checks permissions.
- `HotwireTurboMiddleware`: Adjusts response status codes for Turbo form submissions.

## Use Cases

- Automatic permission checks for `Site` and `Application` viewsets.
- Correct Turbo error handling when form validation fails.

## Design Decisions

- Middleware populates resolver metadata so templates and views can access site/app context.
- Turbo handling is opt-in and scoped to POST requests with Turbo headers.
