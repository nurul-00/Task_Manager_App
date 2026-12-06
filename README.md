# Task Manager App — Flutter

A Flutter task-management project with a feature-oriented source layout and local persistence support.

## Technology
- Flutter and Dart
- SharedPreferences for local key-value storage
- image_picker for image selection
- email_validator for email validation
- intl for date and number formatting
- flutter_svg for SVG assets

## Project Structure
- `lib/main.dart` — application entry point
- `lib/app.dart` — application setup
- `lib/data/` — data-layer code
- `lib/ui/` — user-interface code
- `lib/utils/` — shared helpers
- `assets/images/` — image assets

## Getting Started
```bash
git clone https://github.com/nurul-00/Task_Manager_App.git
cd Task_Manager_App
flutter pub get
flutter run
```

## Quality Checks
```bash
flutter analyze
flutter test
```

## Data Storage
The dependency list includes SharedPreferences. Review the implementation to confirm which task and profile data are persisted and how they are cleared. No license is currently specified.
