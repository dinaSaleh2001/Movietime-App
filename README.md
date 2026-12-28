# 🎬 MovieTime

> A Flutter app for browsing trending movies, TV shows and people, using the TMDB API.

## ✨ Features

* 🔥 **Trending:** movies and TV shows trending this week.
* 🔍 **Search:** find movies by name.
* 📄 **Details:** poster, overview, release date, rating and number of votes.
* ⭐ **Trending people:** famous people and the work they are known for.
* ❤️ **Favorites:** add and remove favorites while the app is open.
* 🌗 **Light and dark mode:** the chosen theme is saved on the device.

## 🛠️ Tech Stack

* Flutter and Dart
* Provider for state management
* `http` with the [TMDB API](https://developer.themoviedb.org/docs)
* `shared_preferences` for saving the theme

## 📁 Project Structure

```
lib/
├── model/       # person model
├── pages/       # app screens
├── services/    # TMDB API calls
└── main.dart    # app entry point and theme provider
```

## 🚀 Getting Started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3) and a free API key from [TMDB](https://www.themoviedb.org/settings/api).

1. Clone the project and install the packages:

```bash
git clone https://github.com/dinaSaleh2001/Movietime-App.git
cd Movietime-App
flutter pub get
```

2. Copy `env.example.json` to `env.json` and put your key in it. Git ignores `env.json`, so the key stays on your machine.

3. Run the app with the key:

```bash
flutter run --dart-define-from-file=env.json
```

Use the same option with `flutter build`.

## 🔭 Next Steps

* Save favorites on the device.

> This product uses the TMDB API but is not endorsed or certified by TMDB.

## 👩‍💻 Developer

**Dina Saleh**

* GitHub: [dinaSaleh2001](https://github.com/dinaSaleh2001)
* LinkedIn: [Dina Saleh](https://www.linkedin.com/in/dina-saleh-a815b8249/)
