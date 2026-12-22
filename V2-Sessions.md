# Keep checkout consistent across screens

A customer enters checkout with a cart limit of 20. A remote update raises the limit to 42 while the customer is paying. The next order can use 42. The current order should keep its original terms.

These examples use the [checkout group](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group). Choose how long a decision should last.

| Need | Use |
| --- | --- |
| Show the latest cart limit | `session.configValues.getMaxItems()` |
| Keep the route and limit for one order | `session.configValues.snapshot(CheckoutFlags)` |
| Read several groups at one instant | `session.configValues.snapshot()` |
| Update a screen when its values change | [Flow or Compose](https://github.com/androidbroadcast/Featured/wiki/V2-Compose) |

## Own the session at the account boundary

In a coroutine, open a session when the user signs in. Your dependency injection graph or account owner can hold it until sign-out. Here the suspending block represents the entire signed-in lifetime.

```kotlin
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.RemoteConfig

suspend fun <T> withAccount(
    remote: RemoteConfig,
    signedIn: suspend (Featured) -> T,
): T = Featured.create { provider(remote) }.use { session ->
    signedIn(session)
}
```

Pass `session.configValues` to screens. Pass a `ConfigReader` to decision functions that can accept either live values or a snapshot. Keep the session itself where you handle [updates](https://github.com/androidbroadcast/Featured/wiki/V2-Updates).

- `Featured.create()` also works without a provider. The default example needs no network.
- Creation prepares configured overrides and calls the provider’s `initialize()`. Inspect `session.initializationError` if the provider failed to initialize. A later successful activation or refresh can restore normal reads.
- `use` closes the session on return, failure or cancellation. With a long-lived owner, call `session.close()` explicitly. It ends session observations. The app still owns its provider and any running update coroutines.

## Take one snapshot per order

Capture the group before navigating to the first checkout screen. Keep the resulting order details in your order owner. Subsequent screens can reuse them.

```kotlin
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.Source
import example.checkout.CheckoutFlags

data class CheckoutTerms(
    val route: String,
    val limit: Int,
    val limitSource: Source,
)

suspend fun beginOrder(values: ConfigValues): CheckoutTerms {
    val order = values.snapshot(CheckoutFlags)
    return CheckoutTerms(
        route = if (order.newCheckout) "checkout/v2" else "checkout",
        limit = order.maxItems,
        limitSource = order.inspect(CheckoutFlags.maxItems).source,
    )
}
```

The typed group snapshot exposes fields directly. A full `ConfigSnapshot` implements `ConfigReader`, so you can also use `checkoutRoute(values.snapshot())` with the function from [the first guide](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#read-the-flag).

A snapshot retains values and their origins even after the session closes. A custom provider must publish immutable [stable values](https://github.com/androidbroadcast/Featured/wiki/V2-Providers) for this to work. A live read of one parameter followed by another can span an activation.

## Switch users

Give Alex and Sam separate provider state if their rollouts differ. Opening two sessions around the same provider makes them see the same active data. A [shared QA override store](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides) can deliberately affect both accounts.

Cancel account-owned work on sign-out, close the session and release resources owned by that account. Recreate screen state with the new session. Keep an order snapshot scoped to its original account.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Fetch now and activate later](https://github.com/androidbroadcast/Featured/wiki/V2-Updates)
