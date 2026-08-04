# FixMate 🛠️

FixMate is a comprehensive Flutter application designed to provide seamless solutions and assistance, integrating cutting-edge AI features, real-time location tracking, and a robust backend. 

## ✨ Features

- **🤖 AI Assistant Chat:** Powered by Google Generative AI for intelligent and interactive conversations.
- **🗺️ Location Services:** Integrated Google Maps and Geolocator for precise location tracking.
- **🔔 Push Notifications:** Real-time alerts and notifications using Firebase Cloud Messaging.
- **🔐 Secure Authentication:** Seamless sign-in experience including Google Sign-In.
- **⚡ Reactive UI:** Built using `flutter_bloc` for robust state management and smooth performance.
- **🌍 Localization:** Multi-language support using `easy_localization`.

## 🛠️ Tech Stack & Libraries

- **Framework:** [Flutter](https://flutter.dev/)
- **State Management:** [BLoC](https://bloclibrary.dev/) (`flutter_bloc`)
- **Backend & Database:** [Supabase](https://supabase.com/) (`supabase_flutter`)
- **Cloud Services:** Firebase (Core & Messaging)
- **AI Integration:** `google_generative_ai`
- **Mapping & Location:** `google_maps_flutter`, `geolocator`
- **Networking:** `dio`
- **UI Components:** `chat_bubbles`, `curved_navigation_bar`, `custom_quick_alert`, `flutter_animate`, `lottie`, and more.

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (version ^3.6.0)
- Dart SDK
- IDE (VS Code, Android Studio, etc.)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mahmoud7assan35/fixmate.git
   ```
2. Navigate to the project directory:
   ```bash
   cd fixmate
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run the application:
   ```bash
   flutter run
   ```

## 📂 Project Structure

- `lib/`: Contains the core source code, including UI, BLoC logic, and models.
- `assets/`: Contains images, lotties, and localization JSON files.
- `android/` & `ios/`: Platform-specific configurations.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/mahmoud7assan35/fixmate/issues).

## 📄 License

This project is licensed under the MIT License.
