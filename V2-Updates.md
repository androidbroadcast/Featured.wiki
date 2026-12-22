# Fetch in the background and activate between orders

A downloaded rollout should not change the payment screen halfway through an order. With a provider that supports staging, ask for new data early and activate it when the next order starts.

## Pick an operation

| Operation | Effect on current readers | Example moment |
| --- | --- | --- |
| `session.fetch()` | Prepares a response. Keeps the active values. | The customer opens the cart. |
| `session.activate()` | Makes the staged response active. | The customer finishes the order. |
| `session.refresh()` | Asks the provider to load and activate in one operation. | The user requests a refresh on the home screen. |
| `session.updates` | Reports pending updates from providers that support notifications. | Show an update indicator. |

Featured performs no periodic refresh. Reading a getter, observing a value and opening a snapshot do not fetch remote data. A provider can have its own initialization and listener behavior.

## See the transition without a backend

Use the [checkout group](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group) and [test dependency](https://github.com/androidbroadcast/Featured/wiki/V2-Testing). Run this function in a test coroutine. The fake server changes its answer twice before the first activation.

```kotlin
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.UpdateResult
import dev.androidbroadcast.featured.testing.TestRemoteConfig
import example.checkout.CheckoutFlags
import example.checkout.getMaxItems

suspend fun checkActivation() {
    val remote = TestRemoteConfig(active = mapOf("size" to "20"))
    Featured.create { provider(remote) }.use { session ->
        val live = session.configValues
        val order = live.snapshot(CheckoutFlags)

        remote.respondWith(mapOf("size" to "42"))
        check(session.fetch() == UpdateResult.Success)
        check(live.getMaxItems() == 20)

        remote.respondWith(mapOf("size" to "70"))
        check(session.activate() == UpdateResult.Success)
        check(live.getMaxItems() == 42)
        check(order.maxItems == 20)

        check(session.refresh() == UpdateResult.Success)
        check(live.getMaxItems() == 70)
        check(session.activate() == UpdateResult.NoChanges)
    }
}
```

The fetched response was 42. A later server change to 70 did not rewrite the staged response. The frozen order kept 20 throughout. Each test response replaces the complete map. Omitting `size` from a new response restores the applicable default once activated.

## Handle the outcome

- `UpdateResult.Success` means the operation succeeded. A successful fetch alone leaves readers unchanged.
- `UpdateResult.NoChanges` means the provider explicitly reported no change.
- `UpdateResult.Failure(cause)` lets the app show a warning or offer retry. A failed request alone does not invalidate previously active data.

A missing provider or unsupported operation throws `UnsupportedOperationException`. For a provider that only implements `refresh()`, use that operation and protect in-progress orders with a [snapshot](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions). Coroutine cancellation propagates.

Concurrent commands reach the provider independently. If multiple screens can refresh, decide in the app which requests can overlap and who owns retry and cancellation. Only the provider knows how to order its responses.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Connect Firebase on Android](https://github.com/androidbroadcast/Featured/wiki/V2-Firebase)
