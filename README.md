# AnkiToMp3 (Android)

Kompletny projekt aplikacji na Androida (Kotlin + Jetpack Compose) do importowania talii Anki (.apkg) oraz eksportowania ich do pliku audio do słuchania na spacerze.

## Jak uzyskać gotowy plik .apk?

### Opcja A: Automatycznie w chmurze przez GitHub Actions (bez instalowania Android Studio)
1. Utwórz nowe repozytorium na GitHubie i wyślij do niego zawartość tej paczki (z zachowaniem folderu `.github/workflows/build.yml`).
2. Wejdź w zakładkę **Actions** w repozytorium — workflow **Build Android APK** uruchomi się automatycznie.
3. Po zakończeniu budowy wejdź w wynik uruchomienia i pobierz artefakt **`app-debug-apk`** (w środku będzie `app-debug.apk` do zainstalowania na telefonie).

### Opcja B: Lokalnie w Android Studio
1. Otwórz folder projektu w **Android Studio** i poczekaj na synchronizację Gradle.
2. Wybierz w menu: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Gotowy plik APK znajdziesz w `app/build/outputs/apk/debug/app-debug.apk`.
