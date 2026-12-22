# Keep the UI in sync with the current account

Choose a checkout screen from a live flag, or show a cart limit that updates when the app activates new values. Both examples use the [checkout group](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group).

In a Compose-enabled Android module add `implementation("dev.androidbroadcast.featured:featured-compose:2.0.0-alpha01")`. For shared UI use the same coordinate in `commonMain.dependencies`. The adapter uses Compose Runtime and works with your own UI components.

## Switch checkout screens

This example only needs `newCheckout` from the [README](https://github.com/androidbroadcast/Featured/blob/2.0/README.md). Put the function in the same module as `CheckoutFlags`. Replace `NewCheckoutScreen()` and `ClassicCheckoutScreen()` with your own composables.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.compose.collectAsState
import example.checkout.CheckoutFlags

@Composable
fun CheckoutScreen(values: ConfigValues) {
    val useNewCheckout by values.collectAsState(CheckoutFlags.newCheckout)
    if (useNewCheckout) NewCheckoutScreen() else ClassicCheckoutScreen()
}
```

Call `CheckoutScreen(session.configValues)` with the [current account’s session](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions#own-the-session-at-the-account-boundary). Compose reads the current flag on the first frame. With the README default and no remote value, you see the classic screen.

Fetching `checkout_enabled=true` leaves that screen in place. When the app [activates the value](https://github.com/androidbroadcast/Featured/wiki/V2-Updates), Compose switches to the new screen. It switches back if the flag becomes false.

Use this live flag to choose which checkout to open. To keep a customer on the same screen while they pay, [take a snapshot when the order begins](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions#take-one-snapshot-per-order) and use `order.newCheckout` for the rest of that order.

## Observe a single value

Add [`maxItems`](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group) to the same group to show a live cart limit.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.compose.collectAsState
import example.checkout.CheckoutFlags

@Composable
fun CartLimit(values: ConfigValues, label: @Composable (String) -> Unit) {
    val limit by values.collectAsState(CheckoutFlags.maxItems)
    label("Up to $limit items")
}
```

A Material screen can call `CartLimit(values) { Text(it) }`. The first frame reads the current value synchronously. A new `ConfigValues` instance or parameter creates fresh state. The collector does not start a fetch.

## Keep related fields together

A screen displaying both the route and the limit should observe a group so both fields come from the same version.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.compose.collectAsState
import example.checkout.CheckoutFlags

@Composable
fun CheckoutSummary(values: ConfigValues, label: @Composable (String) -> Unit) {
    val checkout by values.collectAsState(CheckoutFlags)
    val current = checkout
    if (current == null) {
        label("Loading checkout…")
        return
    }
    val screen = if (current.newCheckout) "New" else "Classic"
    label("$screen checkout · ${current.maxItems} items")
}
```

The first group state is `null` while the first snapshot is prepared. If the account owner already has a group snapshot for this account, pass it to `values.collectAsState(CheckoutFlags, initial)`. Avoid carrying an initial snapshot across accounts.

## Provide values to a subtree

If several child screens need the same session, provide `LocalConfigValues` once. Keep session creation and cleanup in its [owner](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions).

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.CompositionLocalProvider
import dev.androidbroadcast.featured.ConfigValues
import dev.androidbroadcast.featured.compose.LocalConfigValues

@Composable
fun AccountContent(values: ConfigValues, content: @Composable () -> Unit) {
    CompositionLocalProvider(LocalConfigValues provides values, content = content)
}
```

Descendants can then use `LocalConfigValues.current`. Reading it outside a provider is an error.

## Use Flow without Compose

```kotlin
import dev.androidbroadcast.featured.ConfigValues
import example.checkout.CheckoutFlags
import kotlinx.coroutines.flow.Flow

fun cartLimits(values: ConfigValues): Flow<Int> =
    values.observe(CheckoutFlags.maxItems)
```

Use `values.snapshots(CheckoutFlags)` for a flow of group snapshots. Collectors see the current value first. Equal values are suppressed, including changes in source alone. If the UI needs to explain a result, [inspect it](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution). A slow collector can skip intermediate states.

See the [shared screen](https://github.com/androidbroadcast/Featured/blob/2.0/sample/shared/src/commonMain/kotlin/dev/androidbroadcast/featured/SampleApp.kt) and [first-frame tests](https://github.com/androidbroadcast/Featured/blob/2.0/featured-compose/src/commonTest/kotlin/dev/androidbroadcast/featured/compose/CollectAsStateTest.kt).

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Try the two-account demo](https://github.com/androidbroadcast/Featured/wiki/V2-Sample)
