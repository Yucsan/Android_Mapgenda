# 🗺️ Mapgenda

[Versión en español](README.md)

Personalised tourism app that helps users find nearby places of interest according to their preferences, save favourites and access them offline. It integrates Google Maps and other geolocation services.

---

<img src="assets/HEADER.jpg" alt="Mapgenda" width="100%"/>

---

<img src="assets/mapgenda_demo2.gif" alt="Mapgenda demo"/>

---

## ✨ Main features

- Discovery of nearby places
- Integration with Google Maps, Places and Directions API
- Walking and cycling routes
- Saved places with offline access
- Authentication with Google Sign-In
- Cloud image management with Cloudinary
- Connection to the [Mapgenda_Backend](https://github.com/Yucsan/Mapgenda_Backend) REST API

---

## 📚 Technologies and tools

### 🧩 Project base

- **Kotlin**: main language
- **Jetpack Compose**: declarative UI framework
- **Material 3 + Material Icons**: interface design
- **Navigation Compose**: navigation between screens
- **Room**: persistent local database
- **StateFlow + ViewModel**: MVVM architecture

### 🔌 Communication and backend

- **Retrofit**: HTTP client for APIs
- **Gson**: JSON serialisation and deserialisation
- **Kotlin Coroutines**: asynchronous flow without blocking the UI

### 📍 Google services

- **Places API**: points of interest
- **Geocoding API**: coordinates ↔ addresses
- **Location Services**: device location
- **Firebase Auth + Google Sign-In**: sign-in

### 🎥 Media and visuals

- **Media3 (ExoPlayer)**: video playback
- **Cloudinary**: image and video management (with CDN)
- **Coil**: image loading in Compose

---

## 🖼️ Tech stack

<img src="assets/tecno_front.jpg" alt="Tech stack" width="700"/>

---

## 🧭 Navigation flow

<img src="assets/navegacionMapgenda.jpg" alt="Navigation flow" width="700"/>

---

## 📄 Technical documentation

👉 [PDF: Technical documentation 2025 (in Spanish)](docs/MapGenda_Documentacion_2025.pdf)

---

## 🛠️ Installation

> **Requirements**:
> - Android Studio Meerkat | _2024.3.1 or later_
> - Physical Android device or emulator with Google Play services

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Yucsan/Android_Mapgenda.git
   cd Android_Mapgenda
   ```

2. Open the project in Android Studio and wait for Gradle to sync.
3. Provide your own Google API key in `Secrets.kt` and your own service configuration. Do not commit real keys.
4. Run it on a device or emulator.
