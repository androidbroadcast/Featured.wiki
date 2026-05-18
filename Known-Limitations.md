# Known Limitations

This page tracks behavior gaps and deferred work in `featured-gradle-plugin` and related modules. Each entry notes the tracking issue and the milestone in which resolution is expected.

## Configuration Cache — AGP 9.x `proguardFiles` provider propagation

`featured-gradle-plugin` is CC-safe, but AGP 9.x has a gap where `variant.proguardFiles` as a `ListProperty<RegularFile>` does not propagate provider dependencies to the underlying R8 / minification tasks. The plugin works around this with a `tasks.configureEach { … }` fallback in `AndroidProguardWiring.kt`.

The fallback is CC-safe and transparent to consumers. It will be removed once the upstream AGP gap is fixed. See [Configuration Cache](Configuration-Cache) for the full explanation and audit links.

## Isolated projects — not supported

`featured-gradle-plugin` is **Configuration Cache safe** but **not isolated-projects safe**.

`FeaturedPlugin.kt` calls `target.rootProject` inside `wireToRootAggregator()` to register the `scanAllLocalFlags` aggregator on the root project. Cross-project mutation from a non-root project violates the isolated-projects contract.

This behavior is intentional for `1.0.0-Beta`: it lets consumers apply the plugin in any subproject without manual root wiring.

**Migration path (v1.1.0):** convert the aggregator wiring to a settings plugin, or change the contract so consumers register the aggregator once in the root `build.gradle.kts` and subproject plugins only `dependsOn` it.

Tracking issue: [androidbroadcast/Featured#186](https://github.com/androidbroadcast/Featured/issues/186) (milestone `v1.1.0`).

## NSUserDefaults — no enum support

`NSUserDefaultsConfigValueProvider` does not support enums at this time — it has no converter API. Use a `String` flag as a workaround on iOS and convert the raw value to your enum manually at the call site.

Tracking: surfaces when `enum(...)` flags are observed on iOS through `NSUserDefaultsConfigValueProvider`. Other local providers (`DataStoreConfigValueProvider`, `JavaPreferencesConfigValueProvider`, `SharedPreferencesProviderConfig`) support enums via `registerConverter(enumConverter<E>())` — see [Declaring Flags](Declaring-Flags#enum-flags--runtime-requirement).

## Third-party plugin CC gaps

Third-party Gradle plugins applied alongside `featured-gradle-plugin` may introduce CC violations through transitive plugin application. None of these violations are caused by `featured-gradle-plugin` itself. Known upstream gaps observed during verification are listed in the sample audit report under "Per-violation table": [`docs/cc-verification/sample-report-2026-05-17.md`](https://github.com/AndroidBroadcast/Featured/blob/main/docs/cc-verification/sample-report-2026-05-17.md).
