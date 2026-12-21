# app/lib/ui/di

- `TelemetryConsentNotifier` reads settings, so it cannot be `keepAlive`: `riverpod_lint` lets a `keepAlive` provider
  read only other `keepAlive` ones. It stays alive because `ContribKitApp` in `main.dart` watches it, the way it
  watches the theme, so that watch is load-bearing.
- `clockProvider` is the app's one clock: read `today` from it, never from `DateTime.now`, so a test that overrides
  it says what day it is everywhere at once. The background isolate has no providers, so there each repository and
  `HomeScreenWidgetRefresh` take a `now` that defaults to `DateTime.now`.
- Every `ContributionRepository` method has a use case, so no widget or notifier reads
  `contributionRepositoryProvider`; the settings, Palette, Usage Event, diagnostics and export-delivery repositories
  are read directly, with no use case in front.
- `AppThemeMode.system` does not mean "follow the system": `ThemeModeNotifier` maps it to `ThemeMode.dark`, and
  `cycle()` only alternates light and dark. The case exists in the domain enum and the settings box without ever
  selecting system behaviour, so do not read the enum as evidence that it works.
