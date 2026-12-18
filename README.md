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

## Run locally

1. Install a Flutter/Dart SDK compatible with the constraint in `pubspec.yaml` (currently `>=2.16.2 <3.0.0`).
2. Clone the repository and run `flutter pub get`.
3. Review the API configuration under `lib/core/` and the API provider before connecting to a live backend.
4. Run `flutter run` on a supported device or emulator.

The app depends on external API services for rate-card and pickup-related data. Their availability, credentials and backend configuration are environment-dependent.

## Notes

- The repository's SDK constraint is legacy and currently excludes Dart 3; upgrading Flutter/Dart and validating older package compatibility should be a separate migration.
- Do not commit backend credentials, personal customer data or production API secrets.
- This README documents the checked-in source structure; a new build and live-backend integration test have not been performed in this update.
