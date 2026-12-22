# Find out why a flag is on

A tester sees the new checkout even though the server says `false`. Start with one inspection of the [checkout flag](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group). It captures the result, its source and what happened to the remote input in the same read.

```kotlin
import dev.androidbroadcast.featured.ConfigReader
import example.checkout.CheckoutFlags

fun explainCheckout(flags: ConfigReader): String {
    val result = flags.inspect(CheckoutFlags.newCheckout)
    return "checkout=${result.value}, source=${result.source}, candidate=${result.candidate}"
}
```

With the example defaults and no provider, this returns `checkout=false, source=DEFAULT, candidate=DISCONNECTED`. A tester who pinned the flag to true sees `checkout=true, source=OVERRIDE, candidate=UNUSED`. [Reset that override](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides) to see the current rollout.

## Which value wins?

1. A matching `forceFor` fixes the value for this build. Source is `FORCED`.
2. A valid override for the **application key** wins over a remote response. Source is `OVERRIDE`.
3. Otherwise the resolver uses the effective build default and, where applicable, the active remote value. The source can be `DEFAULT`, `REMOTE` or `COMBINED`.

`CheckoutFlags.maxItems.defaultValue` gives the declared default. `flags.defaultValue(CheckoutFlags.maxItems)` includes a matching `defaultFor`. Use the generated getter or `inspect` to see the actual decision.

## Choose a resolver

| Policy | Choose it when… | Without a usable remote value |
| --- | --- | --- |
| `Standard` | The server may change a cart limit or flag. This is the default policy. | Build default |
| `DefaultOnly` | A build should ignore the server for this setting. | Build default |
| `RemoteRequired` | Checkout needs an explicit remote `true`. | `false` |
| `AllOf` | Both the build and the server must enable the feature. | `false` |
| `AnyOf` | Either the build or the server may enable the feature. | Build default |

The last three policies require a Boolean and a `remoteKey`. For example, to keep a rollout off until the server explicitly enables it, import `dev.androidbroadcast.featured.gradle.Resolver` at the top of `build.gradle.kts`. Replace the existing `newCheckout` entry with this one.

```kotlin
"newCheckout"(key = "checkout.enabled", default = true) {
    remoteKey("checkout_enabled")
    resolver(Resolver.RemoteRequired)
}
```

The build default above is deliberately `true`. With no valid server value, `RemoteRequired` still returns `false`. The fixed-value and override steps still take priority.

| Build default | Remote | Standard | DefaultOnly | RemoteRequired | AllOf | AnyOf |
| --- | --- | --- | --- | --- | --- | --- |
| false | unavailable | false | false | false | false | false |
| false | false | false | false | false | false | false |
| false | true | true | false | true | false | true |
| true | unavailable | true | true | false | false | true |
| true | false | false | true | false | false | true |
| true | true | true | true | true | true | true |

## Read the candidate status

| `candidate` | What to check |
| --- | --- |
| `UNUSED` | A fixed value, override, `DefaultOnly` or absent `remoteKey` bypassed remote resolution. |
| `DISCONNECTED` | The session has no provider. |
| `MISSING` | The active data has no entry for the remote key. Check spelling and activation. |
| `INVALID` | The entry could not be decoded as the declared type. |
| `ERROR` | Reading failed, or initialization failed and no candidate was available. Check `session.initializationError`. |
| `PRESENT` | A valid candidate was available. A combined policy can still choose a different result. |

Boolean strings are exactly `true` or `false`. Integer overflow, `NaN` and infinity are invalid. Zero, false and an empty string for a `String` parameter are real values. A failed refresh can leave a valid cached candidate active.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Keep one order consistent](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions)
