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
