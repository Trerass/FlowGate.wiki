# Implemented Features

This page summarizes the features currently implemented in the repository.

## Current Functional Features

- **Home dashboard**
  Displays parking status, occupancy percentage, queue size by entrance, waiting time estimation, weather label, and congestion level.

- **Authentication flow**
  Supports user login, logout, and sign up from the same access page.

- **User profile**
  Displays personal information and registered vehicle information.

- **Parking history**
  Displays stored parking records associated with the authenticated user profile.

- **Payment simulation**
  Allows entering an amount and viewing a basic payment confirmation state.

- **Language support**
  Supports Spanish and English through the current localization layer.

## Current Technical Improvements

- Views are split by feature instead of being concentrated in a single file.
- Business/support logic is moved to a dedicated services layer.
- Templates are namespaced under `templates/parqueadero/`.
- Styling is centralized in `static/parqueadero/css/`.
- Automated tests validate key model and route behavior.

## Current Automated Coverage

The repository currently includes tests for:

- vehicle pricing logic,
- electric vehicle free-pricing behavior,
- home view response,
- payments view response,
- protected profile access,
- authenticated profile rendering.
