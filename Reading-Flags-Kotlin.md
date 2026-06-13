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

```kotlin
// Kill-switch AND: flag is on only when BOTH the local override and the remote value are true
val killSwitchAnd = object : ValueResolutionStrategy {
    override fun <T : Any> resolve(
        param: ConfigParam<T>,
        localValue: ConfigValue<T>?,
        remoteValue: ConfigValue<T>?,
        defaultValue: ConfigValue<T>,
    ): ConfigValue<T> {
        val local = (localValue ?: defaultValue).value
        val remote = remoteValue?.value
        if (local is Boolean && remote is Boolean) {
            @Suppress("UNCHECKED_CAST")
            return ConfigValue((local && remote) as T, ConfigValue.Source.UNKNOWN)
        }
        return localValue ?: remoteValue ?: defaultValue
    }
}

val configValues = ConfigValues(
    localProvider = DataStoreConfigValueProvider(dataStore),
    remoteProvider = FirebaseConfigValueProvider(),
    resolutionStrategy = killSwitchAnd,
)
```

The built-in `ValueResolutionStrategy.Default` preserves the classic chain and is the default when `resolutionStrategy` is not passed. Other common patterns:

- **Remote-only** — ignore local overrides entirely: `override fun resolve(…) = remoteValue ?: defaultValue`
- **Local-wins-always** — never let remote override: `override fun resolve(…) = localValue ?: defaultValue`

The strategy is a pure selection function — it receives already-resolved candidates and performs no I/O. Provider errors are caught and forwarded to `onProviderError` before the strategy is invoked; a `null` candidate means the provider was absent, had no value, or failed.
