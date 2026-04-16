# Architecture and Data

This page describes the current architecture of FlowGate after the latest project refactor.

## Application Architecture

FlowGate is organized as a Django project with two main modules:

- `flowgate/`: global project configuration such as settings and root URL routing.
- `parqueadero/`: domain application containing models, views, routes, templates, static files, services, and tests.

## Current Layer Separation

The project was reorganized to improve maintainability and delivery quality. The current structure separates responsibilities into:

- `parqueadero/views/`
  Handles request/response logic by feature:
  - `home.py`
  - `auth.py`
  - `profile.py`
  - `history.py`
  - `payments.py`

- `parqueadero/services/`
  Contains reusable business/support logic:
  - `parking_service.py` for parking data preparation
  - `localization.py` for language and translation handling

- `parqueadero/templates/parqueadero/`
  Contains the HTML templates for the app pages.

- `parqueadero/static/parqueadero/css/`
  Centralizes page styling in CSS files instead of inline styles.

- `parqueadero/tests/`
  Includes automated tests for models and views.

## Routing

The root project routes are defined in `flowgate/urls.py`, which delegates the application routes to `parqueadero/urls.py`.

The current visible routes are:

- `/`
- `/login/`
- `/logout/`
- `/profile/`
- `/history/`
- `/payments/`

## Persistence Layer

The project uses SQLite for local development and academic delivery purposes.

The current data model includes:

- `Parqueadero`
- `Entrada`
- `PerfilUsuario`
- `Vehiculo`
- `Historial`

These models allow the project to represent parking areas, entry queues, user profiles, vehicle information, and parking records.

## Architectural Improvement Summary

Compared with the previous repository organization, the current version:

- removes duplicated and obsolete view files,
- separates logic by responsibility,
- centralizes reusable logic into services,
- organizes templates under a proper namespace,
- moves styles into static CSS files,
- adds automated regression coverage.
