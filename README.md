# Kabad Online – Scrap Pickup Application

A Flutter application for a scrap-collection service. The current source includes service information screens, scrap-rate browsing and a pickup-request flow.

## Features visible in the current source

- Home page with service information, carousel and customer-facing content.
- “How it works”, FAQ and rate-card screens.
- Scrap-rate list loaded through an API provider, with category filtering.
- Pickup-request form with contact details, address, preferred date/time, weight and notes.
- Launch phone and WhatsApp actions from the app.

## Tech stack

- Flutter and Dart
- Provider for app state
- REST API integration through the app's API provider
- Image Picker
- URL Launcher
- Intl date formatting
- Carousel Slider

## Project structure

```text
lib/
  app_utils/  Shared app utilities
  core/       App constants and configuration
  models/     API request/response models
  provider/   API and application data providers
  view/       Home, pickup, rate card, FAQ and service screens
  widget/     Reusable UI components
```

## Local development

1. Install a Flutter/Dart SDK compatible with the constraint in `pubspec.yaml` (currently `>=2.16.2 <3.0.0`).
2. Clone the repository and run `flutter pub get`.
3. The token-generation flow reads `KABAD_API_SECRET` from a Dart compile-time environment declaration. For a temporary local test only, supply it with:

```bash
flutter run --dart-define=KABAD_API_SECRET=YOUR_TEST_SECRET
```

Do not put a real value in source files, commit messages, screenshots or this README.

## Important security warning

The original repository contained a hard-coded API secret in its Flutter source. That value has been removed from the current source tree and should be treated as compromised. **Ask the Kabad Online service owner to revoke/rotate it.**

Using `--dart-define` prevents the value from being committed as source text, but it does **not** make it secure: values compiled into a Flutter client can be extracted from the application package. Do not ship a production build with a privileged API secret embedded in it. The correct production design is to move token generation and authenticated service calls to a trusted backend, which keeps the secret server-side, and let the Flutter app call that backend.

The token request now fails clearly when no local development secret is configured. Production API functionality requires the backend-proxy change; that backend is not part of this repository.

## Notes

- The repository's SDK constraint is legacy and currently excludes Dart 3; upgrading Flutter/Dart and validating older package compatibility should be a separate migration.
- Do not commit backend credentials, personal customer data or production API secrets.
- This README documents the checked-in source structure; a new build and live-backend integration test have not been performed in this update.
