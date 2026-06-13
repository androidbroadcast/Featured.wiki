# Known Limitations

This page tracks behavior gaps and deferred work in `featured-gradle-plugin` and related modules. Each entry notes the tracking issue and the milestone in which resolution is expected.

## Configuration Cache — AGP 9.x `proguardFiles` provider propagation

`featured-gradle-plugin` is CC-safe, but AGP 9.x has a gap where `variant.proguardFiles` as a `ListProperty<RegularFile>` does not propagate provider dependencies to the underlying R8 / minification tasks. The plugin works around this with a `tasks.configureEach { … }` fallback in `AndroidProguardWiring.kt`.

The fallback is CC-safe and transparent to consumers. It will be removed once the upstream AGP gap is fixed. See [Configuration Cache](Configuration-Cache) for the full explanation and audit links.

## Isolated projects — resolved in v1.2.0

`featured-gradle-plugin` is now both **Configuration Cache safe** and **Project-Isolation-safe**.

Previously `FeaturedPlugin.kt` called `target.rootProject` inside `wireToRootAggregator()` to register a `scanAllLocalFlags` aggregator task on the root project — a cross-project mutation that violated the isolated-projects contract. In **v1.2.0** that wiring and the `scanAllLocalFlags` task were removed: the task duplicated Gradle's built-in name-matched invocation `./gradlew resolveFeatureFlags`, which runs the per-module `resolveFeatureFlags` task across every module that applies the plugin. The real cross-module registry aggregation (`generateFeaturedRegistry` → `GeneratedFeaturedRegistry.all`) already went through the declarative `featuredAggregation` configuration and was isolation-safe. `featured-gradle-plugin/src/main` now contains zero `rootProject` access.

Resolved by [androidbroadcast/Featured#186](https://github.com/androidbroadcast/Featured/issues/186) (PR #286).

## ~~NSUserDefaults — no enum support~~ Resolved in 1.2.0

`NSUserDefaultsConfigValueProvider` now supports enums via `registerConverter`. Register a `TypeConverter` before the first read or write of an enum flag:

```kotlin
provider.registerConverter(enumConverter<CheckoutVariant>())
```

See [Providers](Providers#nsuserdefaultsconfigvalueprovider) for details. Other local providers (`DataStoreConfigValueProvider`, `JavaPreferencesConfigValueProvider`, `SharedPreferencesProviderConfig`) use the same `registerConverter(enumConverter<E>())` API — see [Declaring Flags](Declaring-Flags#enum-flags--runtime-requirement).

## Third-party plugin CC gaps

Third-party Gradle plugins applied alongside `featured-gradle-plugin` may introduce CC violations through transitive plugin application. None of these violations are caused by `featured-gradle-plugin` itself. Known upstream gaps observed during verification are listed in the sample audit report under "Per-violation table": [`docs/cc-verification/sample-report-2026-05-17.md`](https://github.com/AndroidBroadcast/Featured/blob/main/docs/cc-verification/sample-report-2026-05-17.md).
