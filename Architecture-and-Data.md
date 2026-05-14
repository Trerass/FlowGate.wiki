# Architecture and Data

This page describes the current architecture of FlowGate after the latest project refactor.
 
---
 
## Application Architecture
 
FlowGate is organized as a Django project with two main modules:
 
- `flowgate/`: global project configuration such as settings and root URL routing.
- `parqueadero/`: domain application containing models, views, routes, templates, static files, services, and tests.
---
 
## Current Layer Separation
 
The project was reorganized to improve maintainability and delivery quality. The current structure separates responsibilities into:
 
### `parqueadero/views/`
Handles request/response logic, split by feature:
 
| File | Responsibility |
|---|---|
| `home.py` | Dashboard — traffic indicators, occupancy, and smart recommendations |
| `auth.py` | Login and logout |
| `heading.py` | "On my way" declaration flow and real-time status polling |
| `profile.py` | User profile and vehicle registration |
| `history.py` | Parking entry/exit history |
| `payments.py` | Wallet balance, recharge, Wompi checkout, and demo payment flow |
| `admin_panel.py` | Custom admin control panel |
 
### `parqueadero/services/`
Contains reusable business and integration logic:
 
| File | Responsibility |
|---|---|
| `parking_service.py` | Occupancy, queue processing, and capacity enforcement |
| `weather_service.py` | Open-Meteo API integration with cache and fallback |
| `payments.py` | Shared helpers: status transitions and wallet crediting |
| `demo_payments.py` | Academic demo payment resolution (approve / decline / void) |
| `wompi.py` | Wompi Colombia API client and webhook checksum validation |
| `localization.py` | UI string translations (es / en) |
 
### `parqueadero/templates/parqueadero/`
Contains the HTML templates for all application pages (`base.html`, `home.html`, `heading.html`, `profile.html`, `history.html`, `payments.html`, `admin_panel.html`, `login.html`).
 
### `parqueadero/static/parqueadero/css/`
Centralizes page styling in per-page CSS files instead of inline styles.
 
### `parqueadero/templatetags/`
Contains custom Django template tags (`query_params.py`) used for preserving query parameters in paginated views.
 
### `parqueadero/tests/`
Includes automated tests organized by module:
 
- `test_models.py` — model unit tests
- `test_views.py` — view integration tests
- `test_weather_service.py` — weather service tests
- `test_wompi_service.py` — Wompi client tests
---
 
## Routing
 
The root project routes are defined in `flowgate/urls.py`, which delegates all application routes to `parqueadero/urls.py`.
 
The current URL patterns are:
 
| Method | Path | Name | Description |
|---|---|---|---|
| GET | `/` | `home` | Main dashboard |
| GET/POST | `/login/` | `login_view` | Authentication |
| GET | `/logout/` | `logout_view` | Session logout |
| GET/POST | `/heading/` | `heading` | Declare trip in progress |
| GET | `/heading/status/` | `heading_status` | Poll live heading count |
| GET/POST | `/profile/` | `profile` | User profile and vehicle |
| GET | `/history/` | `history` | Parking history |
| GET | `/payments/` | `payments` | Wallet and payment tabs |
| POST | `/payments/recharge/` | `create_recharge` | Create pending recharge |
| POST | `/payments/demo/` | `demo_payment` | Resolve academic demo payment |
| GET | `/payments/wompi/return/` | `wompi_return` | Wompi post-checkout redirect |
| POST | `/payments/wompi/webhook/` | `wompi_webhook` | Wompi event receiver |
| GET | `/panel-admin/` | `admin_panel` | Custom admin panel |
 
---
 
## Persistence Layer
 
The project uses SQLite for local development and academic delivery purposes. It can be swapped for PostgreSQL or MySQL in production by updating the `DATABASES` setting.
 
The current data model includes:
 
| Model | Description |
|---|---|
| `Parqueadero` | Parking area with capacity, occupancy, and access type (general / professors only) |
| `Entrada` | Entrance point linked to a parking area, with a vehicle queue counter |
| `PerfilUsuario` | Extended user profile with phone, student code, and user type |
| `Vehiculo` | Vehicle registered to a user (car or motorcycle, electric flag, daily rate) |
| `MetodoPago` | Saved payment method reference (masked card, expiry — no raw card data stored) |
| `Wallet` | COP balance associated with each user |
| `RechargeTransaction` | Full recharge lifecycle record: provider, reference, status, and credit flag |
| `Historial` | Parking session record: entrance, date, check-in/out times, and cost |
| `AvisoEnCamino` | Active "on my way" notice: user, target entrance, ETA, and queue status |
 
---
 
## Architectural Improvement Summary
 
Compared with the previous repository organization, the current version:
 
- removes duplicated and obsolete view files,
- separates logic by responsibility (views → services → models),
- centralizes reusable logic into a dedicated `services/` layer,
- extends the services layer to cover weather, payments, Wompi, and localization,
- organizes templates under a proper namespace (`templates/parqueadero/`),
- moves styles into per-page static CSS files,
- adds custom template tags under `templatetags/`,
- adds a dedicated admin panel view and route,
- adds automated regression coverage across models, views, and external services.