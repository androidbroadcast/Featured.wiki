# Sample App

The sample is a multi-module Kotlin Multiplatform app. Feature modules declare flags. `:sample:shared` aggregates those declarations and the application plugin wires `generateFeaturedRegistry` into `commonMain`. UI observes flags only through public bridges and per-feature ViewModels.

Plugin overview: [Multi-Module Setup](Multi-Module-Setup.md). Debug screen behavior: [Debug UI](Debug-UI.md). Provider switching: [Providers](Providers.md).

## Module map

| Module | Role | Flags |
|---|---|---|
| `:sample:feature-checkout` | Feature module. Applies `dev.androidbroadcast.featured`. | `new_checkout` (local Boolean, default `false`), `checkout_variant` (local enum `dev.androidbroadcast.featured.sample.checkout.CheckoutVariant`, default `LEGACY`) |
| `:sample:feature-promotions` | Feature module. Applies `dev.androidbroadcast.featured`. | `promo_banner_enabled` (remote Boolean, default `false`) |
| `:sample:feature-ui` | Feature module. Applies `dev.androidbroadcast.featured`. | `main_button_red` (local Boolean, default `true`), `new_feature_section_enabled` (local Boolean, default `true`) |
| `:sample:shared` | Aggregator. Applies `dev.androidbroadcast.featured.application`. Compose UI lives here (`FeaturedSample`, `SampleApp`). No flag declarations. | — |
| `:sample:android-app` | Android shell. DataStore local provider, four `ConfigValues`, and `FeatureFlagsDebugScreen`. | — |
| `:sample:desktop` | JVM shell. `main()` entry point. In-memory local provider. | — |
| `iosApp/` | Xcode shell. Imports the static `FeaturedSampleApp` framework produced by `:sample:shared`. | — |

Per-feature ViewModels live in the feature modules: `CheckoutFlagsViewModel`, `PromotionsFlagsViewModel`, and `UiFlagsViewModel`. They are not in `:sample:shared`.

`checkout_variant` is a local flag. The declaration in `:sample:feature-checkout` is the source of truth, not the section label in `FeaturedSample`.

## Feature modules declare flags

Each feature module applies `dev.androidbroadcast.featured` and declares flags in `featured { }`. Checkout, from `sample/feature-checkout/build.gradle.kts`:

```kotlin
featured {
    localFlags {
        boolean("new_checkout", default = false) {
            description = "Enable the redesigned checkout flow"
            category = "checkout"
        }
        enum(
            key = "checkout_variant",
            typeFqn = "dev.androidbroadcast.featured.sample.checkout.CheckoutVariant",
            default = "LEGACY",
        ) {
            description = "Controls which checkout flow variant is shown to the user"
            category = "checkout"
        }
    }
}
```

`:sample:feature-promotions` declares `promo_banner_enabled` under `remoteFlags`, Boolean, default `false`. `:sample:feature-ui` declares `main_button_red` and `new_feature_section_enabled` under `localFlags`, both Boolean, defaults `true`.

## Public bridges

Generated objects stay internal to the declaring module:

- `GeneratedLocalFlagsSampleFeatureCheckout`
- `GeneratedRemoteFlagsSampleFeaturePromotions`
- `GeneratedLocalFlagsSampleFeatureUi`

UI does not import them. Each feature module's `*FlagObservers.kt` is the observation API: public `ConfigValues` flows and suspend setters. The checkout bridge, from `CheckoutFlagObservers.kt`:

```kotlin
public fun ConfigValues.newCheckoutFlow(): Flow<Boolean> = observe(GeneratedLocalFlagsSampleFeatureCheckout.newCheckout).map { it.value }

public fun ConfigValues.checkoutVariantFlow(): Flow<CheckoutVariant> =
    observe(GeneratedLocalFlagsSampleFeatureCheckout.checkoutVariant).map {
        it.value
    }

public suspend fun ConfigValues.setNewCheckout(value: Boolean) {
    override(GeneratedLocalFlagsSampleFeatureCheckout.newCheckout, value)
}
```

Promotions exposes `promoBannerEnabledFlow` and `setPromoBannerEnabled`. UI exposes `mainButtonRedFlow`, `setMainButtonRed`, `newFeatureSectionEnabledFlow`, and `setNewFeatureSectionEnabled`.

## Per-feature ViewModels

`CheckoutFlagsViewModel`, `PromotionsFlagsViewModel`, and `UiFlagsViewModel` each take only that module's `ConfigValues` and collect that module's bridges. Excerpt of `CheckoutFlagsViewModel`:

```kotlin
public class CheckoutFlagsViewModel(
    private val configValues: ConfigValues,
) : ViewModel() {
    public val newCheckout: StateFlow<Boolean> =
        configValues
            .newCheckoutFlow()
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000L), false)
    // matches default declared in :sample:feature-checkout build.gradle.kts

    public val checkoutVariant: StateFlow<CheckoutVariant> =
        configValues
            .checkoutVariantFlow()
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000L), CheckoutVariant.LEGACY)
    // matches default declared in :sample:feature-checkout build.gradle.kts

    public fun setNewCheckout(value: Boolean) {
        viewModelScope.launch { configValues.setNewCheckout(value) }
    }
}
```

`checkoutVariant` is also a `StateFlow` collected from `checkoutVariantFlow()`. The checkout ViewModel does not write that enum. `FeaturedSample` observes it and the other ViewModel `StateFlow`s:

```kotlin
val buttonColor by uiViewModel.mainButtonColor.collectAsStateWithLifecycle()
val newFeatureSectionEnabled by uiViewModel.newFeatureSectionEnabled.collectAsStateWithLifecycle()
val promoBannerEnabled by promotionsViewModel.promoBannerEnabled.collectAsStateWithLifecycle()
val checkoutVariant by checkoutViewModel.checkoutVariant.collectAsStateWithLifecycle()
```

The enum is changed from the Android debug screen.

## Aggregation in :sample:shared

`:sample:shared` applies `dev.androidbroadcast.featured.application` and declares `featuredAggregation` on the three feature projects. This is an excerpt of `sample/shared/build.gradle.kts`, not the whole file:

```kotlin
id("dev.androidbroadcast.featured.application")
```

```kotlin
featuredAggregation(project(":sample:feature-checkout"))
featuredAggregation(project(":sample:feature-promotions"))
featuredAggregation(project(":sample:feature-ui"))
```

The application plugin wires `generateFeaturedRegistry` into `commonMain`. The sample does not add a manual `srcDir`. The task writes `build/generated/featured/registry/GeneratedFeaturedRegistry.kt`. The Android debug screen consumes `GeneratedFeaturedRegistry.all`.

## Platform shells

Every platform builds three per-feature `ConfigValues` over one shared `LocalConfigValueProvider`. No sample shell passes a `remoteProvider`. The sample does not demonstrate Firebase. See [Providers](Providers.md) for provider switching.

### Android

`sample/android-app` (`MainActivity`) uses DataStore via `defaultLocalProvider`, registers `enumConverter` for `CheckoutVariant`, and adds a fourth `debugConfigValues`:

```kotlin
val provider = defaultLocalProvider(applicationContext)
(provider as? DataStoreConfigValueProvider)
    ?.registerConverter(enumConverter<CheckoutVariant>())
```

```kotlin
private val checkoutConfigValues by lazy { ConfigValues(localProvider = sharedLocalProvider) }
private val promotionsConfigValues by lazy { ConfigValues(localProvider = sharedLocalProvider) }
private val uiConfigValues by lazy { ConfigValues(localProvider = sharedLocalProvider) }

private val debugConfigValues by lazy { ConfigValues(localProvider = sharedLocalProvider) }
```

Each ViewModel receives only its module's instance. The debug screen is Android-only:

```kotlin
FeatureFlagsDebugScreen(configValues = debugConfigValues, registry = GeneratedFeaturedRegistry.all)
```

### Desktop and iOS

`sample/desktop` (`Main.Desktop.kt`) and `:sample:shared` iosMain (`MainViewController.kt`) use `InMemoryConfigValueProvider`, the three feature instances only, and no debug screen:

```kotlin
val sharedLocalProvider = InMemoryConfigValueProvider()

val checkoutConfigValues = ConfigValues(localProvider = sharedLocalProvider)
val promotionsConfigValues = ConfigValues(localProvider = sharedLocalProvider)
val uiConfigValues = ConfigValues(localProvider = sharedLocalProvider)
```

## Debug screen and enums

`FeatureFlagsDebugScreen` renders `EnumDropdown` itself when a registry param has enum constants. `checkout_variant` demonstrates that. The sample does not call `EnumDropdown`. See [Debug UI](Debug-UI.md).

## Build

Verified tasks:

```bash
./gradlew :sample:android-app:assembleDebug
./gradlew :sample:desktop:assemble
./gradlew :sample:desktop:run
./gradlew :sample:shared:linkDebugFrameworkIosSimulatorArm64
```

`:sample:desktop:assemble` packages the desktop app and does not launch the window. `:sample:desktop:run` launches it.

`iosApp/` is the Xcode shell that consumes the `FeaturedSampleApp` framework from `:sample:shared`. Its Compile Kotlin Framework phase runs `./gradlew :sample:shared:embedAndSignAppleFrameworkForXcode`. There is no Gradle application module for iOS. `:sample:shared:linkDebugFrameworkIosSimulatorArm64` links the Apple Silicon simulator framework.

## How to add a flag

1. Declare it in the feature module's `featured` block.
2. Add a public observer or setter in that module's `*FlagObservers.kt`.
3. If the UI needs it, expose a `StateFlow` on that module's `*FlagsViewModel`.

Do not point UI at a shared generated object. The generated flag objects stay internal to the declaring module; the public bridge is the observation API.
