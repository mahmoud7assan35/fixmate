# FixMate 🛠️

FixMate is an AI-assisted, on-demand home-maintenance platform built with Flutter. It was developed as a Computer Science and Artificial Intelligence graduation project at Beni Suef National University (2025/2026).

## Features

- AI assistant chat powered by Google Generative AI
- Location services with Google Maps and Geolocator
- Push notifications with Firebase Cloud Messaging
- Authentication, including Google Sign-In
- Reactive state management with Flutter BLoC
- Multi-language support with Easy Localization
- Ratings, animations, and a modern mobile UI

## Tech Stack

- Flutter / Dart
- Flutter BLoC
- Supabase
- Firebase Core and Cloud Messaging
- Google Generative AI
- Google Maps and Geolocator
- Dio

## Getting Started

```bash
flutter pub get
flutter run
```

Backend and API configuration for Supabase, Firebase, Google Maps, and Google Generative AI is required before running the app with live services.

## Project Structure

- `lib/` — application source code, UI, BLoC logic, and models
- `assets/` — images, Lottie animations, and localization files
- `android/` and `ios/` — platform configuration
