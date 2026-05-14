# Implemented Features

This page summarizes the features currently implemented in the repository.
 
---
 
## Current Functional Features
 
### Home dashboard
Displays parking status per area, occupancy percentage, queue size per entrance, estimated waiting time, weather label from the Open-Meteo API, and traffic congestion level. The dashboard also shows smart recommendations based on the combination of traffic, occupancy, and weather conditions. Access-restricted parking areas (professors only) are hidden from unauthenticated users and non-professor profiles.
 
### Authentication flow
Supports user login, logout, and sign-up from the same access page. Sign-up collects username, email, password, phone number, student/worker code, and user type (student, professor, or worker). The profile and `PerfilUsuario` record are created automatically on first login.
 
### "On my way" (Heading) flow
Authenticated users can declare a trip in progress by selecting a parking area, an entrance, and an estimated time of arrival (ETA, 1–60 minutes). The system creates an `AvisoEnCamino` record and tracks the live count of users heading to each entrance. When the ETA expires, the system automatically moves the notice to the entrance queue. Users can cancel an active trip at any time. A real-time status endpoint (`/heading/status/`) returns live queue and heading counts as JSON for front-end polling.
 
### User profile
Displays and allows editing of personal information (name, email, phone, user type, and student/worker code). Supports registering, updating, and deleting a registered vehicle (plate, brand, model, color, vehicle type, and electric flag). Also supports full account deletion. Admin (staff) profiles omit user-type and code fields.
 
### Parking history
Displays all stored parking session records associated with the authenticated user profile, including parking area, entrance, date, check-in/check-out times, and cost.
 
### Wallet and payment flow
Authenticated users have a COP wallet. The payments page has three tabs:
 
- **Rates**: displays current parking rates by vehicle type (student car, personal car, motorcycle, visitor, electric).
- **Recharge**: allows entering a COP amount and initiating a recharge transaction. Supports two providers:
  - `demo` mode: academic simulation with a card UI where the user can approve, decline, or void the transaction locally.
  - `wompi` mode: redirects to the Wompi Colombia checkout. After redirect, the backend verifies the transaction status before crediting the wallet. A webhook endpoint handles async Wompi events with checksum validation.
- **History**: displays the full recharge transaction history with status and amount.
The wallet balance only updates when a transaction is explicitly marked `APPROVED`. No card numbers, CVV, or credentials are stored.
 
### Language support
Supports Spanish and English through the localization layer. The language selector preserves existing query parameters (tab, amount, reference) across page changes.
 
### Admin panel
Staff users have access to a custom admin panel at `/panel-admin/`. From this panel, admins can update parking occupancy, total capacity, and entrance queue counts directly in the database. The panel also displays the latest active `AvisoEnCamino` notices with user, parking area, entrance, ETA, and status. Regular users are redirected away from this route.
 
---
 
## Current Technical Improvements
 
- Views are split by feature into individual files instead of being concentrated in a single module.
- Business and integration logic is moved to a dedicated `services/` layer, covering parking, weather, payments, Wompi, demo payments, and localization.
- Templates are namespaced under `templates/parqueadero/`.
- Styling is centralized in per-page CSS files under `static/parqueadero/css/`.
- Custom template tags (`templatetags/query_params.py`) preserve query parameters during language switching.
- Automated tests validate key model behavior, view responses, access control, payment flows, and external service integrations.
---
 
## Current Automated Coverage
 
The test suite is organized in three files with the following coverage:
 
### `test_models.py` — Model unit tests
- Daily rate calculation for a standard car (COP 8,700).
- Free pricing for electric vehicles.
### `test_views.py` — View and integration tests
 
**Public view tests:**
- Home dashboard response and template.
- Payments page response and rate display for unauthenticated users.
- Unauthenticated recharge attempt redirects to login without creating a transaction.
- Heading route requires authentication.
- Public menu hides authenticated-only navigation options.
- Home shows "Lleno" (full) status when occupancy equals capacity.
- Home reads queue count from the database.
- Professors-only parking area is hidden from public users.
**Authenticated view tests:**
- Profile requires authentication.
- Authenticated profile renders correctly.
- Profile displays the correct code label per user type (student, professor, worker).
- Admin profiles omit user-type fields.
- Heading renders correctly for authenticated users.
- Heading ETA slider renders with correct min/max/step attributes.
- Heading lists available parking areas and entrances.
- Heading creates an `AvisoEnCamino` record and shows the active trip panel.
- Heading creates a notice with a 1-minute ETA.
- Heading cancel action marks the active notice as cancelled.
- Cancelled notices are not added to the entrance queue.
- Expired notices are automatically added to the entrance queue.
- Heading shows live heading counts per entrance.
- `heading_status` endpoint returns real-time queue and heading counts as JSON.
- Payments recharge tab shows the recharge form for authenticated users.
- Payments modal is hidden until a recharge is created.
- Language selector preserves existing query parameters.
- Payments rates tab hides recharge form.
- Payments history tab shows empty state correctly.
- Creating a recharge with Wompi saves a pending transaction and redirects to checkout.
- Creating a recharge with an invalid amount is rejected.
- Creating a recharge with missing Wompi config does not create a transaction.
- Demo checkout flow: approved payment credits the wallet.
- Demo checkout flow: declined payment does not change wallet balance.
- Demo checkout flow: voided payment does not change wallet balance.
- Demo checkout is disabled when the provider is set to Wompi.
- Wompi return with `APPROVED` status credits the wallet.
- Wompi return with `DECLINED` status does not change wallet balance.
- Profile update persists name, email, phone, and user type.
- Profile update persists worker user type and code.
- Professor user sees professors-only parking area on home and heading.
- Student and worker users do not see professors-only parking area.
- Profile vehicle update persists plate and vehicle details.
- Profile account deletion removes the user and redirects.
**Admin panel tests:**
- Admin panel requires authentication.
- Regular users are redirected away from the admin panel.
- Staff users can access the admin panel.
- Admin can update parking occupancy and capacity in the database.
- Admin panel displays entrance queue input fields.
- Admin panel displays active `AvisoEnCamino` notices.
- Staff users see professors-only parking area on the home dashboard.
- Admin can update entrance queue counts in the database.
- Regular users cannot update availability through the admin panel.
- Superusers do not see an admin creation form.
- Admin creation action does not create new users.
### `test_weather_service.py` — Weather service tests
- `get_current_weather` correctly parses a real Open-Meteo API response and maps the weather code to label, icon, and description.
- On API timeout, the service returns a deterministic fallback response instead of raising an exception.
### `test_wompi_service.py` — Wompi service tests
- Integrity signature generation produces the correct SHA-256 hash.
- Amount input normalization handles formatted COP strings and raw integers.
- Amount normalization rejects zero and negative values.
- Approved transaction credits the wallet exactly once (idempotent).
- Declined transaction does not modify wallet balance.
- Approved transaction with mismatched amount is marked as `ERROR` and does not credit the wallet.
