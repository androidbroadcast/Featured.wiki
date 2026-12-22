# Share checkout rules across Android, iOS and JVM

Keep a single group in `shared`. Let each Kotlin target supply its own cart limit. All screens call the same Kotlin code, and the iOS app can receive a small model through the shared framework.

## Configure the shared module

Use the [repositories from setup](https://github.com/androidbroadcast/Featured/wiki/V2-Setup#repositories). This is an example `shared/build.gradle.kts` for Android, JVM and Apple Silicon. In an existing KMP module, keep your current target declarations and merge the dependencies and `featured` block.

```kotlin
plugins {
    id("org.jetbrains.kotlin.multiplatform") version "2.4.21"
    id("com.android.kotlin.multiplatform.library") version "9.2.1"
    id("dev.androidbroadcast.featured") version "2.0.0-alpha01"
}

kotlin {
    jvmToolchain(17)
    jvm()
    android {
        namespace = "store.shared"
        compileSdk = 36
        minSdk = 23
    }
    listOf(iosArm64(), iosSimulatorArm64()).forEach { target ->
        target.binaries.framework {
            baseName = "StoreShared"
            isStatic = true
        }
    }

    sourceSets {
        commonMain.dependencies {
            implementation("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")
        }
    }
}

featured {
    packageName = "example.checkout"
    flags("CheckoutFlags") {
        "newCheckout"(key = "checkout.enabled", default = false) {
            remoteKey("checkout_enabled")
        }
        "maxItems"(key = "checkout.limit", default = 20) {
            remoteKey("size")
            defaultFor(target("android"), 30)
            defaultFor(target("jvm"), 40)
            defaultFor(target("iosArm64"), 25)
            defaultFor(target("iosSimulatorArm64"), 35)
        }
    }
}
```

Use the actual Kotlin target names. If a target is called `desktop`, use `target("desktop")`. Remove rules for targets you do not declare. A plain Android application uses [variant names](https://github.com/androidbroadcast/Featured/wiki/V2-Builds). A KMP Android target uses its Kotlin target name.

## Read the same fields in commonMain

Create `shared/src/commonMain/kotlin/Checkout.kt`. This self-contained example opens a local session and returns one order’s settings.

```kotlin
package store

import dev.androidbroadcast.featured.Featured
import example.checkout.CheckoutFlags

data class OrderSettings(val useNewCheckout: Boolean, val limit: Int)

object CheckoutDemo {
    suspend fun initialOrder(): OrderSettings = Featured.create().use { session ->
        val order = session.configValues.snapshot(CheckoutFlags)
        OrderSettings(order.newCheckout, order.maxItems)
    }
}
```

For a signed-in app, [reuse the active account session](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions) instead of opening a new one for each order. Keeping the generated group internal lets the shared module return just the fields the UI needs. To offer generated getters to other Kotlin modules, [export the group and use an API dependency](https://github.com/androidbroadcast/Featured/wiki/V2-Modules).

## Run on Apple platforms

On a Mac with Xcode, build the shared framework for the destination.

```sh
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64
./gradlew :shared:linkReleaseFrameworkIosArm64
```

Use the matching `StoreShared.framework` from `shared/build/bin/<target>/<buildType>Framework` in your existing Xcode integration. The static framework is linked into the app. In a Swift async context, the example can be called like this.

```swift
import StoreShared

func checkoutLimit() async throws -> Int32 {
    let order = try await CheckoutDemo.shared.initialOrder()
    return order.limit
}
```

| Target | Expected initial limit |
| --- | ---: |
| Android | 30 |
| JVM or Desktop | 40 |
| iOS device, arm64 | 25 |
| iOS Simulator, arm64 | 35 |

A valid active remote `size` overrides these defaults under the standard resolver. The example above has no provider, so it always uses the target’s default.

For an app with a shared Compose screen and a Swift bridge, see [the sample’s framework configuration](https://github.com/androidbroadcast/Featured/blob/2.0/sample/shared/build.gradle.kts) and [the Swift wrapper](https://github.com/androidbroadcast/Featured/blob/2.0/iosApp/iosApp/FeatureFlags.swift). That app uses SKIE and explicitly exports selected Kotlin modules. The small model above keeps Featured types inside Kotlin.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Share a flag across Gradle modules](https://github.com/androidbroadcast/Featured/wiki/V2-Modules)
