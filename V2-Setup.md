# Add Featured to a project

Choose the module that owns the flags. For a single Android app, start in `app`. For behavior shared between Android and iOS, start in `shared`. Declare each flag once.

These examples use **2.0.0-alpha01** from Maven Central. They assume an existing Android, Kotlin Multiplatform or Kotlin/JVM project. Merge the blocks into the files you already have.

## Repositories

Put this in `settings.gradle.kts`. Gradle looks up the plugin and the libraries separately.

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

## Android app

Keep the existing `com.android.application` plugin. Add the application plugin and core to `app/build.gradle.kts`.

```kotlin
plugins {
    id("dev.androidbroadcast.featured.application") version "2.0.0-alpha01"
}

dependencies {
    implementation("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")
}
```

The libraries require Android API 23 or newer and compile SDK 36 or newer. The [small Android app](https://github.com/androidbroadcast/Featured/tree/2.0/integration/android-quick-start) uses JDK 17. Its repository settings also support local development. Use the settings above to resolve Featured directly from Central.

## Kotlin Multiplatform

In `shared/build.gradle.kts`, keep your Kotlin Multiplatform plugin and targets, then add the library plugin and core to `commonMain`.

```kotlin
plugins {
    id("dev.androidbroadcast.featured") version "2.0.0-alpha01"
}

dependencies {
    commonMainImplementation("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")
}
```

Write the reader in `src/commonMain/kotlin`. Targets available for core are Android, JVM, `iosArm64` and `iosSimulatorArm64`. See [target defaults and iOS integration](https://github.com/androidbroadcast/Featured/wiki/V2-Multiplatform) for a shared module with all four targets.

## Kotlin/JVM

For a JVM library or a Desktop app, apply `dev.androidbroadcast.featured` alongside the Kotlin/JVM plugin. Here is a complete plugin and dependency setup for a small console app.

```kotlin
plugins {
    id("org.jetbrains.kotlin.jvm") version "2.4.21"
    id("dev.androidbroadcast.featured") version "2.0.0-alpha01"
    application
}

kotlin { jvmToolchain(17) }
application { mainClass.set("MainKt") }

dependencies {
    implementation("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")
}
```

Add the [checkout declaration](https://github.com/androidbroadcast/Featured/wiki/V2-Flags#declare-the-group) to this file. Create `src/main/kotlin/Main.kt` with the following content and run `./gradlew run`. The output is `Classic checkout, limit 20`.

```kotlin
import dev.androidbroadcast.featured.Featured
import example.checkout.getMaxItems
import example.checkout.isNewCheckoutEnabled

suspend fun main() {
    Featured.create().use { session ->
        val flags = session.configValues
        val screen = if (flags.isNewCheckoutEnabled()) "New" else "Classic"
        println("$screen checkout, limit ${flags.getMaxItems()}")
    }
}
```

## Add only the modules you use

The group is `dev.androidbroadcast.featured`. Match the plugin and libraries to the same version. The BOM aligns these six libraries.

| Artifact | Where it goes | When to use it |
| --- | --- | --- |
| `featured-core` | Main or `commonMain` | Open a session and read values |
| `featured-compose` | Compose UI module | [Observe a flag or group](https://github.com/androidbroadcast/Featured/wiki/V2-Compose) |
| `featured-firebase-provider` | Android module | [Use Firebase Remote Config](https://github.com/androidbroadcast/Featured/wiki/V2-Firebase) |
| `featured-overrides` | Selected QA variants | [Persist a local choice](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides) |
| `featured-testing` | Tests or `commonTest` | [Control values and remote responses](https://github.com/androidbroadcast/Featured/wiki/V2-Testing) |
| `featured-testing-junit4` | Android or JVM tests | [Install a session before an Activity launches](https://github.com/androidbroadcast/Featured/wiki/V2-Testing#install-a-session-before-an-activity-starts) |

For example, an Android Compose app can replace the single core dependency above with this block.

```kotlin
dependencies {
    implementation(platform("dev.androidbroadcast.featured:featured-bom:2.0.0-alpha01"))
    implementation("dev.androidbroadcast.featured:featured-core")
    implementation("dev.androidbroadcast.featured:featured-compose")
    testImplementation("dev.androidbroadcast.featured:featured-testing")
}
```

The BOM does not set the version of a Gradle plugin. The plugin handles its optional compiler dependency. For [multiple modules](https://github.com/androidbroadcast/Featured/wiki/V2-Modules), centralize plugin versions and choose the correct marker in each module.

## Tested build combinations

| Use case | Gradle | Kotlin | Android Gradle Plugin |
| --- | --- | --- | --- |
| Android and shared module | 9.4.1 | 2.4.21 | 9.2.1 |
| Small Android app | 9.1.0 | 2.3.0 | 9.0.0 |
| JVM | 9.0.0 | 2.3.0 | — |

The Android quick start also works with AGP 9.2.1 using its built-in Kotlin without a separate Kotlin plugin declaration. The optional optimization runs only with Kotlin 2.4.21. Other tested compilers use the generated readers directly. See [build behavior](https://github.com/androidbroadcast/Featured/wiki/V2-Builds).

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Declare your first flag](https://github.com/androidbroadcast/Featured/wiki/V2-Flags)
