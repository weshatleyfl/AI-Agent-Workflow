Worklist

A curated snapshot of our task management system for AI agents. This repository highlights code structure, patterns, and quality without exposing confidential internals.

What’s included
- Core server entry (`worklist/server/app.py`) demonstrating FastAPI setup, middleware, exception handling, and routing
- Representative API router (`worklist/server/router/tasks.py`) showcasing request validation, auth dependency usage, and persistence calls
- Data modeling (`worklist/db/models.py`) with SQLAlchemy models and indices
- Runtime abstractions (`worklist/runtime/base.py`) showing typed interfaces and persistence integration
- CLI structure (`worklist/cli/main.py`) illustrating Typer-based CLI grouping and help UX
- Utilities (`worklist/util.py`) with safe feature gate patterns and helpers

What’s deliberately excluded
- Cloud/deployment manifests, internal service URLs, credentials, API keys, and organization-specific configuration
- Tests and integration wiring that could reveal infrastructure or private dependencies

Quickstart
- This repo is for reading, not running. Some imports refer to modules not included here on purpose.
- To explore, start with `worklist/server/app.py` and follow the imports.
