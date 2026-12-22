# Share one flag across modules

The cart, checkout and receipt screens all need the same cart limit. Declare it once in the checkout library. Other modules import the generated API or call a domain function exposed by that library.

## Give the library ownership

In `checkout/build.gradle.kts`, keep the Android library plugin. The public group exposes Featured types, so use `api` for core.

```kotlin
import dev.androidbroadcast.featured.gradle.FeaturedVisibility

plugins {
    id("com.android.library")
    id("dev.androidbroadcast.featured")
}

dependencies {
    api("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")
}

featured {
    packageName = "example.checkout"
    flags("CheckoutFlags") {
        visibility = FeaturedVisibility.PUBLIC
        "maxItems"(key = "checkout.limit", default = 20) {
            remoteKey("size")
        }
    }
}
```

This example assumes the Android plugins are already versioned in the root build. Put the following two lines inside `pluginManagement.plugins` in `settings.gradle.kts`, alongside the [plugin repositories](https://github.com/androidbroadcast/Featured/wiki/V2-Setup#repositories). If your build already manages plugin versions centrally, use that existing mechanism.

```kotlin
id("dev.androidbroadcast.featured") version "2.0.0-alpha01"
id("dev.androidbroadcast.featured.application") version "2.0.0-alpha01"
```

## Read from the application

Keep the application plugin even when the app has no declarations of its own. In `app/build.gradle.kts`, depend on the owning module.

```kotlin
plugins {
    id("com.android.application")
    id("dev.androidbroadcast.featured.application")
}

dependencies {
    implementation(project(":checkout"))
}
```

The checkout library exposes both the group and the Kotlin extension. In the app, import the extension explicitly.

```kotlin
import dev.androidbroadcast.featured.ConfigReader
import example.checkout.getMaxItems

fun canAddItem(flags: ConfigReader, count: Int): Boolean =
    count < flags.getMaxItems()
```

For KMP, put `api("dev.androidbroadcast.featured:featured-core:2.0.0-alpha01")` in `commonMain.dependencies` if you expose the group. If only a domain function crosses the boundary, leave the declarations internal and keep the dependency private to the module.

## Diagnose duplicate keys

Two independent declarations of `checkout.limit` are a build error, even with identical defaults. Reaching the **same producer** through a direct dependency and a second library is fine. If two features need different defaults for the same backend setting, choose distinct application keys and use `remoteKey("size")` on both.

Build the application variant and inspect its ownership report. For an unflavored debug app, run the following.

```sh
./gradlew :app:verifyFeaturedKeysDebug
cat app/build/featured/debug/keys.txt
```

The Android task inspects the selected runtime artifacts, including classes from AAR dependencies. JVM applications use `verifyFeaturedKeysJvm`. A separate Xcode framework graph does not run the Android or JVM application check.

## Keep a long declaration list in a separate script

Gradle compiles an applied Kotlin script separately. Put the plugin types on its classpath, then use a typed extension. The [working buildSrc example](https://github.com/androidbroadcast/Featured/blob/2.0/integration/maven-local/buildSrc/build.gradle.kts) contains both marker coordinates, AGP and the Kotlin Gradle plugin. Use `google()`, `mavenCentral()` and `gradlePluginPortal()` in `buildSrc`. Omit the local repository when consuming the public artifacts. With plugins already on the classpath, apply their IDs without repeating versions.

Replace the inline `featured` block in the library with `apply(from = "featured.gradle.kts")`. Put the following in `checkout/featured.gradle.kts`.

```kotlin
import dev.androidbroadcast.featured.gradle.FeaturedExtension
import dev.androidbroadcast.featured.gradle.FeaturedVisibility

extensions.configure<FeaturedExtension> {
    packageName = "example.checkout"
    flags("CheckoutFlags") {
        visibility = FeaturedVisibility.PUBLIC
        "maxItems"(key = "checkout.limit", default = 20) {
            remoteKey("size")
        }
    }
}
```

The [independent multi-module example](https://github.com/androidbroadcast/Featured/tree/2.0/integration/maven-local) also exercises a prebuilt AAR, a transitive dependency, KMP target defaults and an Android variant fallback.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Resolve build and IDE problems](https://github.com/androidbroadcast/Featured/wiki/V2-Troubleshooting)
