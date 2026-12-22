# Pin a value on a QA device

A tester needs a six-item cart limit for both Alex and Sam, even after restarting the app. A remote update should still arrive in the background. Resetting the test value should reveal each account’s latest limit.

Follow the [checkout group](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group). The example uses an Android application with a `qa` flavor and a `debug` build type.

## Limit the dependency to the test variant

Add this inside the application module’s existing `featured` block.

```kotlin
overrides {
    enableFor("qaDebug")
}
```

Use `enableFor("debug")` in an app without flavors. Match the exact application variant name. The plugin adds `featured-overrides` to the chosen variant. Keep all imports and calls to that artifact in `src/qaDebug/kotlin`, or `src/debug/kotlin` for the unflavored example.

Keep shared code independent of this dependency. One option is to let the QA entry point pass actions into the shared UI while the production entry point omits the controls. Compare [debug](https://github.com/androidbroadcast/Featured/blob/2.0/sample/android-app/src/debug/kotlin/dev/androidbroadcast/featured/sample/Debug.kt) and [release](https://github.com/androidbroadcast/Featured/blob/2.0/sample/android-app/src/release/kotlin/dev/androidbroadcast/featured/sample/Release.kt).

## Share one coordinator across accounts

```kotlin
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.RemoteConfig
import dev.androidbroadcast.featured.overrides.FeaturedOverrides
import dev.androidbroadcast.featured.overrides.FileOverrideStorage
import dev.androidbroadcast.featured.overrides.overrides

class QaSessions(privateDirectory: String) {
    private val shared = FeaturedOverrides(
        FileOverrideStorage("$privateDirectory/checkout.flags")
    )

    suspend fun open(remote: RemoteConfig): Featured = Featured.create {
        provider(remote)
        overrides(shared)
    }
}
```

Create `QaSessions(context.filesDir.absolutePath)` once in the application graph. For different account rollouts, call `open` with each user’s own provider. Everyone who receives `shared` sees the same overrides. Close each session on sign-out.

## Give the tester two actions

```kotlin
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.overrides.override
import dev.androidbroadcast.featured.overrides.resetOverride
import example.checkout.CheckoutFlags

suspend fun useSmallCart(flags: ConfigValues) {
    flags.override(CheckoutFlags.maxItems, 6)
}

suspend fun followRollout(flags: ConfigValues) {
    flags.resetOverride(CheckoutFlags.maxItems)
}
```

| Action | Alex | Sam |
| --- | --- | --- |
| Active limits on first open | 20 | 70 |
| Alex selects the small cart | 6 | 6 |
| Sam refreshes and receives 71 | 6 | 6 |
| Sam resets the override | 20 | 71 |

Setting a value equal to the current limit still pins it. A [forced parameter](https://github.com/androidbroadcast/Featured/wiki/V2-Builds) rejects both set and reset. `inspect` reports `OVERRIDE` until the override is removed.

## Verify persistence and isolation

1. Set the limit, stop the process, reopen the same installation and read the first value. It should still be 6. Activity recreation alone does not check persistence.
2. Reset it and restart again. The owner’s active value or build default should return.
3. Inspect the classpath of a production variant with `./gradlew :app:dependencies --configuration prodReleaseRuntimeClasspath`. Expect no `featured-overrides` or `featured-testing`. Replace `prodRelease` with your own variant name.

## Storage boundaries

The file store expects an absolute private path and a single writer process. Use one coordinator per file. It loads the store on first session creation. Failed loads abort creation. A failed write leaves the previous published values intact. Direct file edits are not observed.

For a KMP test application, select `dev.androidbroadcast.featured:featured-overrides:2.0.0-alpha01` explicitly in its test-only module and provide a platform-specific path. For custom storage implement `OverrideStorage.load`, `set`, `remove` and `clear` with atomic persistence. Keep keys type-stable across updates. The file format offers no confidentiality.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Test an override without disk access](https://github.com/androidbroadcast/Featured/wiki/V2-Testing)
