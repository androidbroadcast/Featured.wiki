# Featured

Featured is a Kotlin Multiplatform configuration management library for Android, iOS (via SKIE), and JVM. It provides a type-safe, reactive feature flag system with swappable local and remote providers, declared through a Gradle DSL that generates all boilerplate at build time.

## Why Featured

- **Type-safe flags.** Every flag has a declared type (`Boolean`, `Int`, …) and a default value. The Gradle plugin generates typed accessor extensions on `ConfigValues` — no string keys, no unchecked casts.
- **Dead-code elimination in release builds.** A flag declared with `default = false` makes every code path behind its generated accessor unreachable at release time. The Gradle plugin emits R8 `-assumevalues` rules (Android/JVM) and an xcconfig file with `DISABLE_<FLAG>` Swift compilation conditions (iOS) so the respective compilers physically strip the disabled branches from the binary.
- **Reactive by default.** Every flag value is observable via `Flow`. Compose and SwiftUI integrations are included.
- **Multiple providers.** Swap between DataStore, SharedPreferences, Firebase Remote Config, or a custom provider without changing flag-reading code.
- **Debug UI included.** A ready-made Compose screen lets QA and developers override flags at runtime in debug builds.

## Documentation

### Getting started
- [Getting Started](Getting-Started) — install, declare one flag, read it
- [Installation](Installation) — full artifact list for Android, iOS, and JVM

### Core concepts
- [Declaring Flags](Declaring-Flags) — the `featured { localFlags { } }` DSL and generated code
- [Reading Flags (Kotlin)](Reading-Flags-Kotlin) — one-shot, reactive, Compose, override/reset
- [iOS Usage](iOS-Usage) — Swift API via SKIE
- [Providers](Providers) — all built-in providers plus custom provider interface

### Release builds (dead-code elimination)
- [Release Optimization](Release-Optimization) — overview and links to platform details
- [Android — R8 DCE](Android-DCE-R8) — `-assumevalues` generation and verification
- [iOS — xcconfig DCE](iOS-DCE-xcconfig) — xcconfig generation, Xcode setup, `#if !DISABLE_…`

### Advanced
- [Multi-Module Setup](Multi-Module-Setup) — plugin per module, `scanAllLocalFlags`, shared `ConfigValues`
- [Configuration Cache](Configuration-Cache) — CC support status and known gaps
- [Best Practices](Best-Practices) — flag lifecycle, naming, testing, anti-patterns
- [Known Limitations](Known-Limitations) — current gaps and workarounds
- [Debug UI](Debug-UI) — `featured-registry` and `featured-debug-ui`
- [Sample App](Sample-App) — running the sample with DataStore, SharedPreferences, or Firebase
