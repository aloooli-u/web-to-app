# Flutter
- Full UI rebuild in Dart; map design tokens to `ThemeData`; keep API contracts identical to the web.
- Packages: `firebase_messaging` (push), `flutter_launcher_icons`, `flutter_native_splash`, `hive`/`drift` (offline), `connectivity_plus`, `go_router` (deep links).
- Code isn't shared with web, so share via the backend/OpenAPI contract (generate clients from the spec).
- Builds: `flutter build appbundle`, `flutter build ipa` (macOS required).
