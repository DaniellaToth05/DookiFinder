# DookiFinder 🚻
### "Connecting students to urgent sanitary relief."

A mobile application that helps University of Guelph students quickly 
locate washrooms across campus based on their needs.

## Demo!
<div align="center">
   
https://github.com/user-attachments/assets/d3a32e25-1ca2-4673-996e-a1cc5e9e9d57

</div>

---

## Features
- Interactive GPS-based campus map with washroom markers
- Accessibility and gender-neutral filters
- Cleanliness ratings and student reviews
- Emergency button that instantly routes to the nearest washroom
- Firebase Authentication for user accounts

---

## Tech Stack
- **Mobile Framework:** Flutter
- **Database:** Firebase Cloud Firestore
- **Authentication:** Firebase Authentication
- **Maps:** Google Maps API
- **Location:** Geolocator
- **Language:** Dart

---

## How to Run

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (SDK ^3.10.7)
- [Android Studio](https://developer.android.com/studio) — used to run an Android Virtual Device (AVD) to emulate and test the app
- A Firebase project with Firestore and Authentication enabled
- A Google Maps API key

> **Note:** The app was built and tested on Android. You can also run it on a physical Android device. iOS support may require additional configuration.

### Setup
1. Clone the repository
```bash
git clone https://github.com/DaniellaToth05/DookiFinder.git
cd DookiFinder
```

2. Install dependencies
```bash
flutter pub get
```

3. Configure Firebase
   - Create a Firebase project at [firebase.google.com](https://firebase.google.com)
   - Enable Cloud Firestore and Firebase Authentication
   - Download and add your `google-services.json` (Android) or `GoogleService-Info.plist` (iOS)

4. Add your Google Maps API key
   - Get a key from [Google Cloud Console](https://console.cloud.google.com)
   - Add it to `android/app/src/main/AndroidManifest.xml`

5. Open Android Studio, launch an Android Virtual Device (AVD), then run the app
```bash
flutter run
```

---

## Team
Built by a team of 5 for CIS*4030 at the University of Guelph. \
| Daniella Toth | Kristina Armamento | Rabia Ahmad | Masha Berzoi | Simon Tenedero 
