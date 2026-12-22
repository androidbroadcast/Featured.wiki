# Roll out checkout with Firebase Remote Config

Use the Android adapter when Firebase already delivers configuration to your app. Keep the [checkout declaration](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group) and the existing call to `isNewCheckoutEnabled()`. Only the code that opens the session needs to know about Firebase.

## Connect a configured app

Add this dependency to the Android module that owns the provider. Keep your existing Firebase configuration and SDK initialization.

```kotlin
dependencies {
    implementation("dev.androidbroadcast.featured:featured-firebase-provider:2.0.0-alpha01")
}
```

Create one adapter per `FirebaseRemoteConfig` instance in your app graph. Pass that adapter to sessions that should share the same active configuration.

```kotlin
import com.google.firebase.remoteconfig.FirebaseRemoteConfig
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.firebase.FirebaseConfigValueProvider

class CheckoutConfig(sdk: FirebaseRemoteConfig) {
    private val adapter = FirebaseConfigValueProvider(sdk)

    suspend fun open(): Featured = Featured.create { provider(adapter) }

    suspend fun reloadAfterExternalActivation() {
        adapter.reloadActive()
    }
}
```

Construct `CheckoutConfig(FirebaseRemoteConfig.getInstance())` once after Firebase is initialized. Call `open()` from a coroutine. Check `session.initializationError` and close the session at sign-out. The app owns the SDK and adapter.

## Map the server keys

| Firebase parameter | Example remote string | Result with the guide’s defaults |
| --- | --- | --- |
| `checkout_enabled` | `"true"` | `isNewCheckoutEnabled()` returns `true` |
| `size` | `"42"` | `getMaxItems()` returns `42` |
| `size` | `"large"` | The limit is 20 and the candidate is `INVALID` |
| `size` | No remote entry | The limit is 20 and the candidate is `MISSING` after successful initialization |

The adapter imports only values whose Firebase source is `VALUE_SOURCE_REMOTE`. A Firebase SDK default does not count as a server rollout. The adapter retains the raw strings so [diagnostics](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution) can distinguish invalid input from an absent key.

## Choose a safe activation point

Opening initializes the SDK and copies its current active map. To get fresh data, use [fetch and activate](https://github.com/androidbroadcast/Featured/wiki/V2-Updates) separately or call `session.refresh()`. A fetch leaves the old map readable. The adapter copies the complete active map after activation, including when the SDK reports no changes.

If the app listens for real-time updates, collect pending keys in a lifecycle-owned coroutine. This function only asks the UI to show an update indicator.

```kotlin
import dev.androidbroadcast.featured.Featured

suspend fun watchCheckoutUpdates(session: Featured, showPending: () -> Unit) {
    session.updates.collect { update ->
        val keys = update.keys
        if (keys == null || "checkout_enabled" in keys || "size" in keys) {
            showPending()
        }
    }
}
```

When the order finishes, call `session.activate()` and handle the result. Collecting `updates` registers a Firebase listener. Cancelling the collection removes it. Handle listener failures in the owning scope. Firebase initialization, fetch and real-time listeners may use the SDK’s network connection.

If another part of the app already activated through Firebase, wait for that operation to finish, then call `reloadAfterExternalActivation()`. An external activation racing the adapter can leave readers on an earlier version. Routing activations through the same adapter avoids that race.

## Verify the integration

In a configured test app, inspect the flag before fetch, after fetch and after activation. Expect the active value to change only after activation. Also test a missing key and malformed number. Use `session.configValues.inspect(CheckoutFlags.maxItems)` to check both the value and the source.

The [SDK test](https://github.com/androidbroadcast/Featured/blob/2.0/providers/firebase/src/androidTest/kotlin/dev/androidbroadcast/featured/firebase/OfflineFirebaseSdkTest.kt) exercises cached values, activation and external reload offline. The [adapter tests](https://github.com/androidbroadcast/Featured/blob/2.0/providers/firebase/src/test/kotlin/dev/androidbroadcast/featured/firebase/FirebaseConfigValueProviderTest.kt) cover fetch and listener behavior with a test double. Live delivery depends on the Firebase project and its targeting rules.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Update the UI when a value changes](https://github.com/androidbroadcast/Featured/wiki/V2-Compose)
