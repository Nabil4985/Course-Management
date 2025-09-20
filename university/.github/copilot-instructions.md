# Copilot Instructions for AI Coding Agents

## Project Overview
This is a Django-based university management system. The main app is `core`, and the project configuration is under the `university` directory. The entry point is `manage.py`.

## Architecture
- **Apps**: All business logic and models are in the `core` app (`core/`).
- **Project Settings**: Django settings, URLs, and WSGI/ASGI config are in `university/`.
- **Migrations**: Database migrations are in `core/migrations/`.

## Key Workflows
- **Run the development server**: `python manage.py runserver`
- **Run tests**: `python manage.py test core`
- **Make migrations**: `python manage.py makemigrations core`
- **Apply migrations**: `python manage.py migrate`

## Patterns & Conventions
- All models, views, and admin customizations are in `core/`.
- Use Django's ORM for all database access; avoid raw SQL unless necessary.
- Place reusable logic in `core/models.py` or as utility functions in `core/`.
- Tests are in `core/tests.py`.
- No custom management commands or middleware are present by default.

## Integration Points
- No external APIs or third-party integrations are present by default.
- Add new Django apps under the project root and register them in `settings.py`.

## Examples
- To add a new model: Edit `core/models.py`, then run `makemigrations` and `migrate`.
- To add a view: Edit `core/views.py` and register the route in `university/urls.py`.

## Additional Notes
- Follow Django's standard project structure and best practices unless otherwise specified.
- If adding dependencies, update `requirements.txt` (if present).

---
For more details, see the Django documentation: https://docs.djangoproject.com/
