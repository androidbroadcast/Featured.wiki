# Reading Flags (Kotlin)

All flag reads go through a `ConfigValues` instance. The generated extension functions provide the most ergonomic API; the underlying `ConfigParam`-based API is available when you need the `ConfigValue` wrapper (source, metadata).

## One-shot read

```kotlin
// Returns the raw value synchronously (uses the cached/default value)
val isEnabled: Boolean = configValues.isNewCheckoutEnabled()

// Returns ConfigValue<T> — includes the value and its source
val configValue: ConfigValue<Boolean> = configValues.getValue(GeneratedLocalFlags.newCheckout)
println("value=${configValue.value}, source=${configValue.source}")
// source is one of: ConfigValue.Source.DEFAULT, LOCAL, REMOTE
```

Use one-shot reads when you need the value once at a call site and don't need to react to changes.

## Reactive observation (Flow)

```kotlin
// Emits immediately with the current value, then on every change
configValues.observe(GeneratedLocalFlags.newCheckout)
    .collect { configValue ->
        println("new_checkout = ${configValue.value} (source: ${configValue.source})")
    }
```

Expose as `StateFlow` in a ViewModel:

```kotlin
class CheckoutViewModel(private val configValues: ConfigValues) : ViewModel() {

    val isNewCheckoutEnabled: StateFlow<Boolean> =
        configValues.observe(GeneratedLocalFlags.newCheckout)
            .map { it.value }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),
                initialValue = GeneratedLocalFlags.newCheckout.defaultValue,
            )
}
```

Or use the built-in `asStateFlow` extension:

```kotlin
val isNewCheckoutEnabled: StateFlow<Boolean> = configValues.asStateFlow(
    param = GeneratedLocalFlags.newCheckout,
    scope = viewModelScope,
)
```

## Compose extensions

Collect flag state directly in a Composable:

```kotlin
import dev.androidbroadcast.featured.compose.collectAsState

@Composable
fun CheckoutScreen(configValues: ConfigValues) {
    val isNewCheckoutEnabled by configValues.collectAsState(GeneratedLocalFlags.newCheckout)

    if (isNewCheckoutEnabled) {
        NewCheckoutFlow()
    } else {
        LegacyCheckoutFlow()
    }
}
```

Provide `ConfigValues` through a composition local so you don't have to thread it through every composable:

```kotlin
import dev.androidbroadcast.featured.compose.LocalConfigValues

// At the root of your composition (e.g. in MainActivity or NavHost)
CompositionLocalProvider(LocalConfigValues provides configValues) {
    AppContent()
}

// In any descendant composable
@Composable
fun SomeScreen() {
    val configValues = LocalConfigValues.current
    val isEnabled by configValues.collectAsState(GeneratedLocalFlags.newCheckout)
    // …
}
```

## Override and reset at runtime

Overrides write a local value that takes precedence over the provider's stored value and the default. This is useful for the debug UI or admin tooling.

```kotlin
// Apply a local override
configValues.override(GeneratedLocalFlags.newCheckout, true)

// Revert to the stored or default value
configValues.resetOverride(GeneratedLocalFlags.newCheckout)

// Clear all local overrides
configValues.clearOverrides()
```

Overrides survive remote fetches — `remoteProvider.fetch()` does not clear overrides set via `override()`. Call `resetOverride` or `clearOverrides` explicitly when you want to remove them.

## Startup warm-up

`getValueCached` (and the generated `isFooEnabled()` / `getFoo()` helpers) returns the declared `defaultValue` until a provider has resolved the flag. Call `warmUp` once at startup to pre-populate the sync snapshot for an entire set of params in parallel, so the first synchronous read after app init returns provider-resolved values rather than defaults.

```kotlin
// App initialization — call before serving any screen
configValues.warmUp(GeneratedFeaturedRegistry.all)

// Now safe: returns the provider value, not the declared default
val isEnabled: Boolean = configValues.isNewCheckoutEnabled()
```

`warmUp` is a `suspend` function. It resolves all supplied params through the full local → remote → default priority chain and batch-writes the snapshot atomically. Subsequent calls to `fetch()` and `initialize()` automatically refresh every param registered via `warmUp`, so the snapshot stays current without re-registering them.

```kotlin
// Signature
suspend fun ConfigValues.warmUp(params: Collection<ConfigParam<*>>)
```

Passing `GeneratedFeaturedRegistry.all` is the typical pattern. You can pass a subset if only some modules need eager resolution at startup.

## Value resolution strategy

By default `ConfigValues` uses the classic priority chain: local override → remote value → declared default. Pass a custom `ValueResolutionStrategy` to replace this logic without subclassing `ConfigValues`.

A feature is enabled only when both the local side and the remote side are explicitly true by passing a strategy to `resolutionStrategy`. Featured does not AND flags itself. `getValue` already reads the local provider and the remote provider for that same `ConfigParam`, then calls `resolve`. One generated flag is enough. Declare that flag once. The local side is the value that local provider already stores for the parameter, or a value written with `ConfigValues.override`. The remote side is the remote provider's value for the same key.

Two generated flags with the same name are not the AND mechanism. Same-name isolation is a separate task (GitHub #294). Do not declare the key in both `localFlags` and `remoteFlags`: the build rejects that duplicate. Do not AND two accessors. If the guarded client code must remain in release binaries, do not declare the flag as a `localFlags` boolean with `default = false`: those flags are release-stripped.

Both providers must be configured for a flag that uses this recipe. A missing provider is a null candidate, and the recipe then stays false. `ConfigValues` already requires at least one provider; this AND needs both.

Apply the recipe only to selected boolean keys. Detect a boolean parameter with `defaultValue.value is Boolean`. Do not treat `defaultValue` as the client gate, and do not AND it with the remote value. A flag whose `default` is `false` can still become `true` when both provider values are `true`. A missing, failed, false, or otherwise non-true side is not true. Do not fall back to `local ?: remote ?: default` for a selected key.

The combined boolean, true or false, is `ConfigValue(enabled, ConfigValue.Source.UNKNOWN)`. The strategy chooses `ConfigValue.Source.UNKNOWN`. The library does not stamp a combined source. `getValue` writes every non-`DEFAULT` source into the snapshot, so `getValueCached` sees `UNKNOWN` and the combined value. `observe` re-resolves through the same strategy, so a combined emission is also `UNKNOWN`. A remote-only true must not be reported as `REMOTE`. A combined false is not `DEFAULT` and is not the surviving side's source.

Any other key, and any non-boolean parameter, delegates to `ValueResolutionStrategy.Default` and returns that candidate unchanged, keeping its source (`LOCAL`, `REMOTE`, `REMOTE_DEFAULT`, or `DEFAULT`). A `DEFAULT` result is not written to the snapshot.

`resolve` receives `param`, so the strategy does not have to be global. Prefer this per-parameter form when one `ConfigValues` holds mixed flags. The other existing option is a separate `ConfigValues` constructed with this strategy, while other instances keep `Default`.

```kotlin
val andGatedKeys = setOf("new_checkout")

val requireBothExplicitlyTrue = object : ValueResolutionStrategy {
    override fun <T : Any> resolve(
        param: ConfigParam<T>,
        localValue: ConfigValue<T>?,
        remoteValue: ConfigValue<T>?,
        defaultValue: ConfigValue<T>,
    ): ConfigValue<T> {
        if (defaultValue.value is Boolean && param.key in andGatedKeys) {
            val enabled = localValue?.value == true && remoteValue?.value == true
            @Suppress("UNCHECKED_CAST")
            return ConfigValue(enabled as T, ConfigValue.Source.UNKNOWN)
        }
        return ValueResolutionStrategy.Default.resolve(
            param,
            localValue,
            remoteValue,
            defaultValue,
        )
    }
}

val localProvider = DataStoreConfigValueProvider(dataStore)
val remoteProvider = FirebaseConfigValueProvider()

// Recommended when one ConfigValues holds mixed flags.
val configValues = ConfigValues(
    localProvider = localProvider,
    remoteProvider = remoteProvider,
    resolutionStrategy = requireBothExplicitlyTrue,
)

// Other instances over the same providers can keep Default.
val classic = ConfigValues(
    localProvider = localProvider,
    remoteProvider = remoteProvider,
)
```

The built-in `ValueResolutionStrategy.Default` preserves the classic chain and is the default when `resolutionStrategy` is not passed. Other common patterns:

- **Remote-only** — ignore local overrides entirely: `override fun resolve(…) = remoteValue ?: defaultValue`
- **Local-wins-always** — never let remote override: `override fun resolve(…) = localValue ?: defaultValue`

The strategy is a pure selection function — it receives already-resolved candidates and performs no I/O. Provider errors are caught and forwarded to `onProviderError` before the strategy is invoked; a `null` candidate means the provider was absent, had no value, or failed. A delegated flag returns the winning candidate and keeps that candidate's source.
