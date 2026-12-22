# Try a feature in debug and lock it in release

A team wants the new checkout enabled by default for developers. The server may turn it off during testing. The release build must always use the classic checkout until the payment integration ships.

## Set a default or force a value

Here is a complete `featured` block for an unflavored Android module. It replaces the group in [the first flag example](https://github.com/androidbroadcast/Featured/wiki/V2-Flags).

```kotlin
featured {
    packageName = "example.checkout"
    flags("CheckoutFlags") {
        "newCheckout"(key = "checkout.enabled", default = false) {
            remoteKey("checkout_enabled")
            defaultFor("debug", true)
            forceFor("release", false)
        }
        "maxItems"(key = "checkout.limit", default = 20) {
            remoteKey("size")
            defaultFor("debug", 40)
        }
    }
}
```

| Condition | Debug | Release |
| --- | --- | --- |
| No remote response | New checkout, 40 items | Classic checkout, 20 items |
| Remote `checkout_enabled=false` and `size=42` | Classic checkout, 42 items | Classic checkout, 42 items |
| Remote `checkout_enabled=true` and `size=42` | New checkout, 42 items | Classic checkout, 42 items |

The debug value is a fallback. The release flag is fixed. Reading that flag returns `false` and `inspect` reports `FORCED`. The fixed flag ignores remote data and rejects manual overrides. The limit stays dynamic in both variants.

## Match the owning module

- For a flavored Android app, specify `qaDebug` or `prodRelease` exactly. `debug` does not match every debug flavor.
- For a Kotlin Multiplatform module, use the actual Kotlin target, for example `defaultFor(target("jvm"), 40)`. See the [complete shared module](https://github.com/androidbroadcast/Featured/wiki/V2-Multiplatform).
- For a plain Kotlin/JVM module, use base declarations.
- Each library uses the rules with which its selected variant was built. A `qaStaging` app that selects the library’s `release` variant via `matchingFallbacks` gets the library’s release policy.

## Choose a resolver per variant

To ignore the remote limit in debug, add `import dev.androidbroadcast.featured.gradle.Resolver` to the build script. Replace the `maxItems` entry with this one.

```kotlin
"maxItems"(key = "checkout.limit", default = 20) {
    remoteKey("size")
    defaultFor("debug", 40)
    resolverFor("debug", Resolver.DefaultOnly)
}
```

Now debug keeps 40 even when the server sends 42. A [QA override](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides) still takes priority over `DefaultOnly`. You can combine `defaultFor` and `resolverFor` for one variant. `forceFor` must be the only variant-specific rule for that parameter in the same context.

## What the Kotlin compiler can optimize

A normal `default = false` can still become true. Only a fixed value from `forceFor` is eligible for compile-time substitution. The optional Featured compiler plugin recognizes a direct generated call such as `flags.isNewCheckoutEnabled()`, evaluates the receiver once and can replace the result with a constant. An indexed read or an arbitrary wrapper has no such guarantee.

The plugin is enabled for Kotlin 2.4.21. Other tested versions keep the generated getter and log `Featured IR disabled`. Both paths enforce the same fixed value. Removing unreachable branches from a final binary depends on downstream optimizers.

To disable compiler substitution explicitly, put `compilerPlugin { enabled = false }` inside `featured`. For bytecode checks, see [the compiler verification guide](https://github.com/androidbroadcast/Featured/blob/2.0/docs/flag-stripping-runbook.md).

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Understand which module owns a key](https://github.com/androidbroadcast/Featured/wiki/V2-Modules)
