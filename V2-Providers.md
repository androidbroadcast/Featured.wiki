# Connect an existing configuration service

Use this approach when your app already downloads a configuration map from an API. The service owns authentication, caching and transport. Featured maps the active strings to [typed checkout values](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group).

## A provider with one refresh operation

Only `featured-core` is required. Pass a suspending function that returns the complete response, keyed by server names.

```kotlin
import dev.androidbroadcast.featured.RemoteConfig
import dev.androidbroadcast.featured.RemoteValues
import dev.androidbroadcast.featured.UpdateResult
import dev.androidbroadcast.featured.activeValues
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow

class CheckoutRemote(
    private val load: suspend () -> Map<String, String>,
) : RemoteConfig {
    private val current = MutableStateFlow<RemoteValues>(activeValues(emptyMap()))
    override val active: StateFlow<RemoteValues> get() = current

    override suspend fun refresh(): UpdateResult {
        val response = load()
        current.value = activeValues(response)
        return UpdateResult.Success
    }
}
```

This provider starts empty. If `load()` throws, the assignment never happens. The session reports ordinary request failures through `UpdateResult.Failure`. When multiple loads overlap, this example accepts whichever completes last. Add request ordering in your provider if stale responses must be discarded.

## Connect the provider

This second file simulates a successful API response. Replace the lambda with the app’s actual request when ready.

```kotlin
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.UpdateResult
import example.checkout.getMaxItems
import example.checkout.isNewCheckoutEnabled

suspend fun tryRemote() {
    val remote = CheckoutRemote {
        mapOf("checkout_enabled" to "true", "size" to "42")
    }
    Featured.create { provider(remote) }.use { session ->
        val values = session.configValues
        check(!values.isNewCheckoutEnabled())
        check(values.getMaxItems() == 20)

        check(session.refresh() == UpdateResult.Success)
        check(values.isNewCheckoutEnabled())
        check(values.getMaxItems() == 42)
    }
}
```

## Keep reads predictable

- Use the **remote** keys `checkout_enabled` and `size`. Missing entries return `null`. Preserve legitimate `"false"`, `"0"` and empty strings.
- Every lookup in `RemoteValues.get` must stay in memory. Load any initial cache in `initialize()`, which the session calls during creation.
- Publish a complete new version for each activation. `activeValues(map)` copies the map and returns `StableValues`, so old snapshots keep working. Mutable data behind an existing version would break that guarantee.
- If the provider cannot supply a stable version, single reads remain available. Snapshot operations throw `UnsupportedOperationException`.
- Use one provider per independently targeted account. If several sessions share a provider, its active data is shared too.

## Add staging only when needed

To support deferred changes, implement `fetch()` to retain a pending response and `activate()` to publish that stored response. Synchronize changes to the pending and active versions. Implement `refresh()` for the full operation. A provider with push support may also expose `updates: Flow<PendingUpdate>` containing server keys, or `null` when keys are unknown.

The minimal provider above implements only refresh. For a working staged implementation, see the [sample provider](https://github.com/androidbroadcast/Featured/blob/2.0/sample/shared/src/commonMain/kotlin/dev/androidbroadcast/featured/SampleApp.kt) and the [deterministic test provider](https://github.com/androidbroadcast/Featured/blob/2.0/featured-testing/src/commonMain/kotlin/dev/androidbroadcast/featured/testing/TestRemoteConfig.kt).

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Choose when changes take effect](https://github.com/androidbroadcast/Featured/wiki/V2-Updates)
