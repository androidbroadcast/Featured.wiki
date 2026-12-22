# Featured API at a glance

For the declarations used here, see [CheckoutFlags](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group). The runtime package is `dev.androidbroadcast.featured`. The [module list](https://github.com/androidbroadcast/Featured/wiki/V2-Setup#add-only-the-modules-you-use) covers optional dependencies.

## Gradle Kotlin DSL

| Expression | Scope and effect |
| --- | --- |
| `featured { … }` | Configures one Gradle module |
| `packageName = "example.checkout"` | Kotlin package for generated declarations. Can be set on the module or group. |
| `visibility = FeaturedVisibility.PUBLIC` | Exposes a module or group. The default is `INTERNAL`. |
| `flags("CheckoutFlags") { … }` | Declares one group and its snapshot type |
| `"maxItems"(key = "checkout.limit", default = 20)` | Declares an `Int` parameter and its generated `getMaxItems()` reader |
| `getter = "readLimit"` | Sets a custom extension function name |
| `remoteKey("size")` | Looks up the active provider value by this server key |
| `resolver(Resolver.Standard)` | Chooses [how the parameter is resolved](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution) |
| `defaultFor("debug", 40)` | Changes the fallback in an exact Android variant |
| `resolverFor("debug", Resolver.DefaultOnly)` | Changes the policy for that variant |
| `forceFor("release", 10)` | Fixes the final value for that variant |
| `defaultFor(target("jvm"), 40)` | Selects a Kotlin Multiplatform target. `resolverFor` and `forceFor` also accept targets. |
| `overrides { enableFor("qaDebug") }` | Adds the override artifact to a selected Android app variant |
| `compilerPlugin { enabled = false }` | Disables optional Kotlin compiler substitution |

Import `FeaturedVisibility` and `Resolver` from `dev.androidbroadcast.featured.gradle` in the Gradle script when needed. The generated default package is `dev.androidbroadcast.featured.generated` unless you set `packageName`.

## Readers

Use `val values = session.configValues` and `val p = CheckoutFlags.maxItems`. Both `ConfigValues` and the full `ConfigSnapshot` implement `ConfigReader`.

| Expression | Type | Meaning |
| --- | --- | --- |
| `p.key` | `String` | Unique application key |
| `p.defaultValue` | `Int` | Base declaration |
| `values.defaultValue(p)` | `Int` | Effective build default |
| `values[p]` or `values.getMaxItems()` | `Int` | Synchronous result |
| `values.inspect(p)` | `ConfigValue<Int>` | Value, source and candidate status in one read |
| `values.observe(p)` | `Flow<Int>` | Current and subsequently distinct values |
| `values.snapshot()` | `ConfigSnapshot` | Suspends to capture one version across groups |
| `values.snapshot(CheckoutFlags)` | `CheckoutFlagsSnapshot` | Suspends to capture a typed group |
| `values.snapshots(CheckoutFlags)` | `Flow<CheckoutFlagsSnapshot>` | Coherent group changes |

A group snapshot offers typed properties such as `order.maxItems` and `order.newCheckout`, plus `order.inspect(p)`. Generated reader extensions belong to the configured Kotlin package. Import those functions separately from the group.

## Sessions

| Call | Contract |
| --- | --- |
| `Featured.create()` | Suspends until local preparation finishes |
| `Featured.create { provider(remote) }` | Opens a session with one app-owned provider |
| `session.initializationError` | Provider error recorded at creation, if any |
| `session.fetch()` | Suspends to stage remote data when supported |
| `session.activate()` | Suspends to make staged data active |
| `session.refresh()` | Suspends for the full provider refresh |
| `session.updates` | `Flow<PendingUpdate>` when supported. `keys` contains raw server keys or `null`. |
| `session.close()` | Ends session observations. Captured snapshots remain usable. |

[Remote commands](https://github.com/androidbroadcast/Featured/wiki/V2-Updates) return `Success`, `NoChanges` or `Failure(cause)` under `UpdateResult`. Cancellation propagates. Unsupported operations throw `UnsupportedOperationException`.

## Optional imports

All packages below start with `dev.androidbroadcast.featured.`.

| Package suffix | Main entry points |
| --- | --- |
| `compose` | [`collectAsState`, `LocalConfigValues`](https://github.com/androidbroadcast/Featured/wiki/V2-Compose) |
| `firebase` | [`FirebaseConfigValueProvider`](https://github.com/androidbroadcast/Featured/wiki/V2-Firebase) |
| `overrides` | [`FeaturedOverrides`, `FileOverrideStorage`, `overrides`, `override`, `resetOverride`](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides) |
| `testing` | [`testConfigValues`, `TestRemoteConfig`, `TestSession`](https://github.com/androidbroadcast/Featured/wiki/V2-Testing) |
| `testing.junit4` | [`FeaturedRule`, `TestEnvironment`](https://github.com/androidbroadcast/Featured/wiki/V2-Testing#install-a-session-before-an-activity-starts) |

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Diagnose a problem](https://github.com/androidbroadcast/Featured/wiki/V2-Troubleshooting)
