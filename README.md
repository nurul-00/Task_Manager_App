# Task Manager App — Flutter

<p align="center"><strong>A Flutter task-management project with separated app, data, UI, and utility areas.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Project Organization](#project-organization)
- [Technology Stack](#technology-stack)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)
- [Run the App](#run-the-app)
- [Local Data Considerations](#local-data-considerations)
- [Platform Notes](#platform-notes)
- [Quality Checks](#quality-checks)
- [Current Scope and Verification](#current-scope-and-verification)
- [Potential Improvements](#potential-improvements)
- [License](#license)

## Overview
**Task Manager App** is a Flutter project organized into application setup, data, UI, and utility areas. The package configuration declares dependencies for local key-value storage, image selection, email validation, date/number formatting, and SVG rendering.

The repository structure provides a starting point for a task-management interface. Check the source to confirm the exact task operations, profile behavior, and persistence rules before treating them as completed features.

## Project Organization
```text
Task_Manager_App/
├── lib/
│   ├── main.dart        # Application entry point
│   ├── app.dart         # Application setup
│   ├── data/            # Data-layer code
│   ├── ui/              # User-interface code
│   └── utils/           # Shared helpers
├── assets/
│   └── images/          # Image assets
├── pubspec.yaml         # Dependencies and configuration
└── README.md
```

## Technology Stack
- Flutter
- Dart
- Material UI
- SharedPreferences
- image_picker
- email_validator
- intl
- flutter_svg

## Dependencies
| Package | Typical purpose |
|---|---|
| SharedPreferences | Simple local key-value preferences |
| image_picker | Selecting images from supported device sources |
| email_validator | Checking email address syntax |
| intl | Date, number, and locale formatting |
| flutter_svg | Displaying SVG assets |

A declared dependency does not guarantee that every related workflow is fully implemented. Confirm its use in the application source.

## Getting Started
### Prerequisites
- Flutter SDK compatible with `pubspec.yaml`.
- Git.
- Android Studio or VS Code with Flutter and Dart extensions.
- A supported emulator or physical device.

Check your setup:
```bash
flutter doctor
```

Clone the repository:
```bash
git clone https://github.com/nurul-00/Task_Manager_App.git
cd Task_Manager_App
```

Install dependencies:
```bash
flutter pub get
```

## Run the App
```bash
flutter run
```

To choose a device:
```bash
flutter devices
flutter run -d <device-id>
```

## Local Data Considerations
The project declares SharedPreferences. This package is suitable for simple local key-value data, but it is not a full database or encrypted secure storage.

Inspect the data layer to determine:
- Which values are persisted.
- Whether task records survive application restarts.
- How records are updated or deleted.
- Whether image paths remain valid after app restarts.
- What happens when stored values are missing or malformed.

Do not store passwords, authentication tokens, or sensitive personal data in ordinary preferences.

## Platform Notes
If image selection is used, test the relevant platform permissions and picker behavior on the devices you intend to support. Handle cancelled selection and missing file cases without crashing.

## Quality Checks
```bash
flutter analyze
flutter test
```

## Current Scope and Verification
The repository contains task-manager-oriented application directories and the dependencies listed above. Confirm the exact create, read, update, delete, reminder, and profile workflows from the source before advertising them as implemented.

## Potential Improvements
1. Document the task model and task lifecycle.
2. Add validation for task titles and dates.
3. Add unit tests for task state and persistence.
4. Add widget tests for create/edit/delete flows.
5. Add sorting, filtering, and search if required.
6. Add backup/export only with clear user control.
7. Add CI for formatting, analysis, and tests.
8. Document platform-specific image-picker behavior.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
