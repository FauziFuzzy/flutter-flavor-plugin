# Flutter Flavor Plugin

Claude Code plugin that scaffolds Flutter projects with built-in flavor support (dev, staging, prod).

## What It Does

Running `/create-flutter myapp com.mycompany` will:

1. Run `flutter create --org com.mycompany myapp`
2. Configure `flutter_flavorizr` with dev, staging, prod flavors
3. Auto-generate Android Gradle product flavors and iOS build schemes
4. Create per-flavor entry points (`main_dev.dart`, `main_staging.dart`, `main_prod.dart`)
5. Set up `AppConfig` singleton for environment switching

## Installation

```bash
/plugin install /path/to/flutter-flavor-plugin
```

## Usage

```
/create-flutter <project_name> [org]
```

- `project_name` — required
- `org` — optional, defaults to `com.example`

### Examples

```
/create-flutter myapp
/create-flutter myapp com.mycompany
```

## After Setup

```bash
# Run
flutter run --flavor dev -t lib/main_dev.dart
flutter run --flavor staging -t lib/main_staging.dart
flutter run --flavor prod -t lib/main_prod.dart

# Build
flutter build apk --flavor dev -t lib/main_dev.dart
flutter build apk --flavor prod -t lib/main_prod.dart
```

## Project Structure (Generated)

```
lib/
├── app.dart                    # MyApp widget
├── config/
│   └── app_config.dart         # Environment enum + AppConfig singleton
├── main.dart                   # Default entry point (prod)
├── main_dev.dart               # Dev entry point
├── main_staging.dart           # Staging entry point
└── main_prod.dart              # Prod entry point
```

Update `baseUrl` values in each entry point to match your actual API endpoints.
