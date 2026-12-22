# Route a checkout with a feature flag

Keep the existing checkout for customers who have no remote configuration. When a rollout reaches them, switch the route and read the accompanying cart limit as an `Int`.

## Declare the group

After [adding the plugin and core](https://github.com/androidbroadcast/Featured/wiki/V2-Setup), paste the block into the owning module’s `build.gradle.kts`. The other guides use this same group.

```kotlin
featured {
    packageName = "example.checkout"
    flags("CheckoutFlags") {
        "newCheckout"(key = "checkout.enabled", default = false) {
            remoteKey("checkout_enabled")
        }
        "maxItems"(key = "checkout.limit", default = 20) {
            remoteKey("size")
        }
    }
}
```

If you started with the README, add only the `maxItems` entry to the existing group. Build the module once so the generated files appear in the IDE.

| Name | Who uses it |
| --- | --- |
| `example.checkout` | Kotlin imports. You choose the package. |
| `CheckoutFlags` | A group of related parameters you can [capture together](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions) |
| `newCheckout` | The generated property and the basis of `isNewCheckoutEnabled()` |
| `checkout.enabled` | The unique application key. It also identifies a persisted QA override. |
| `checkout_enabled` | The provider’s key. It can keep its existing spelling. |

## Read the flag

Put this code in `src/main/kotlin` or `src/commonMain/kotlin` in the same module. The extensions are top-level Kotlin functions, so import them along with the group.

```kotlin
import dev.androidbroadcast.featured.ConfigReader
import dev.androidbroadcast.featured.Featured
import example.checkout.CheckoutFlags
import example.checkout.getMaxItems
import example.checkout.isNewCheckoutEnabled

internal fun checkoutRoute(flags: ConfigReader): String =
    if (flags.isNewCheckoutEnabled()) "checkout/v2" else "checkout"

suspend fun tryCheckout() {
    Featured.create().use { session ->
        val flags = session.configValues
        check(checkoutRoute(flags) == "checkout")
        check(flags.getMaxItems() == 20)
        check(flags[CheckoutFlags.maxItems] == 20)
    }
}
```

Call `tryCheckout()` from a coroutine. No backend is needed. The generated getter and the indexed read have the same type. The indexed form is useful when you already hold a parameter, for example in a settings screen.

For a real account, [open the session once](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions) and pass a reader into the code choosing the route. An injected reader makes it easy to [test the new checkout](https://github.com/androidbroadcast/Featured/wiki/V2-Testing) without a server.

## Add more types

A declaration takes its type from `default`. Add these entries inside the group if you need additional settings.

```kotlin
"timeoutMs"(key = "checkout.timeout_ms", default = 5_000L)
"taxRate"(key = "checkout.tax_rate", default = 0.2)
"buttonText"(key = "checkout.button", default = "Pay") {
    getter = "readPaymentLabel"
}
```

This generates `getTimeoutMs(): Long`, `getTaxRate(): Double` and `readPaymentLabel(): String`. Use the `L` suffix for a `Long`. A key with no `remoteKey` needs no remote lookup.

By default, the generated API is internal to the module. For an app that consumes a library’s group, [export the group from its owner](https://github.com/androidbroadcast/Featured/wiki/V2-Modules). To try a different value in debug builds, [choose a variant default](https://github.com/androidbroadcast/Featured/wiki/V2-Builds).

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Find out why a flag is on](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution)
