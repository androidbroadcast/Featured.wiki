# Test a rollout without a server

Choose the smallest test that exercises the decision. All examples use the [checkout group and route function](https://github.com/androidbroadcast/Featured/wiki/V2-Flags). Test helpers keep their state in memory.

| Question | Tool |
| --- | --- |
| Which screen opens when enabled? | `testConfigValues` |
| How does the resolver handle a bad response? | `TestRemoteConfig` |
| What happens after a temporary value is reset? | `TestSession` |
| What does the first Activity frame show? | `FeaturedRule` |

## Add the test dependency

For Android unit tests or JVM tests, add the following to the module.

```kotlin
dependencies {
    testImplementation("dev.androidbroadcast.featured:featured-testing:2.0.0-alpha01")
}
```

For a KMP project, use `implementation("dev.androidbroadcast.featured:featured-testing:2.0.0-alpha01")` inside `commonTest.dependencies`. Use the existing test runner. For the suspending examples call the functions from `runTest` with the project’s `kotlinx-coroutines-test` dependency.

## Test both routes

The synchronous helper supplies a final typed value. This test needs neither a session owner nor a coroutine.

```kotlin
import dev.androidbroadcast.featured.testing.testConfigValues
import example.checkout.CheckoutFlags

fun checkRoutes() {
    val classic = testConfigValues { set(CheckoutFlags.newCheckout, false) }
    val rollout = testConfigValues { set(CheckoutFlags.newCheckout, true) }

    check(checkoutRoute(classic) == "checkout")
    check(checkoutRoute(rollout) == "checkout/v2")
}
```

Each call returns isolated values. Unset parameters follow their ordinary rules with no provider. The compiler rejects a `String` supplied for a Boolean flag. A parameter fixed by `forceFor` rejects any assignment, even one equal to the fixed value.

## Test the remote input

To exercise decoding and the resolver, supply the remote key and raw string. A final `set` would mask this part of the decision.

```kotlin
import dev.androidbroadcast.featured.CandidateStatus
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.UpdateResult
import dev.androidbroadcast.featured.testing.TestRemoteConfig
import example.checkout.CheckoutFlags
import example.checkout.getMaxItems

suspend fun checkBadLimit() {
    val remote = TestRemoteConfig(active = mapOf("size" to "large"))
    Featured.create { provider(remote) }.use { session ->
        val flags = session.configValues
        check(flags.getMaxItems() == 20)
        check(flags.inspect(CheckoutFlags.maxItems).candidate == CandidateStatus.INVALID)

        remote.respondWith(mapOf("size" to "42"))
        check(session.refresh() == UpdateResult.Success)
        remote.failNextRefresh(IllegalStateException("offline"))
        check(session.refresh() is UpdateResult.Failure)
        check(flags.getMaxItems() == 42)
        check(remote.refreshCount == 2)
    }
}
```

Use [the staging example](https://github.com/androidbroadcast/Featured/wiki/V2-Updates#see-the-transition-without-a-backend) to verify fetch and activation separately. Each response is a complete map. The counters `fetchCount`, `activateCount` and `refreshCount` track explicit commands independently.

## Change a value while the screen is open

```kotlin
import dev.androidbroadcast.featured.testing.TestSession
import example.checkout.CheckoutFlags
import example.checkout.getMaxItems

suspend fun checkReset() {
    TestSession.create {
        remote { put("size", "20") }
        set(CheckoutFlags.maxItems, 6)
    }.use { test ->
        val flags = test.featured.configValues
        test.remote.respondWith(mapOf("size" to "42"))
        test.featured.refresh()
        check(flags.getMaxItems() == 6)

        test.reset(CheckoutFlags.maxItems)
        check(flags.getMaxItems() == 42)
    }
}
```

This tests the interaction between an in-memory override and a changing source. For persistence across launches, use a temporary private file and [a QA coordinator](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides).

## Install a session before an Activity starts

Add `androidTestImplementation("dev.androidbroadcast.featured:featured-testing-junit4:2.0.0-alpha01")` for Android instrumentation or `testImplementation` for JVM. Use JUnit 4.13 or newer. The test rule supplies the portable helpers transitively.

The application must look up the session from a replaceable binding when the Activity starts. For example, a debug graph can expose an `AtomicReference<Featured?>`. In the test, wrap that **same** reference in one stable environment per graph.

```kotlin
import dev.androidbroadcast.featured.Featured
import dev.androidbroadcast.featured.testing.junit4.TestEnvironment
import java.util.concurrent.atomic.AtomicReference

fun testEnvironment(binding: AtomicReference<Featured?>): TestEnvironment =
    TestEnvironment { session ->
        val previous = binding.getAndSet(session)
        AutoCloseable { binding.set(previous) }
    }
```

In a Compose instrumentation test with your `environment` and `MainActivity`, place these rules in the test class. Import `org.junit.Rule`, `dev.androidbroadcast.featured.testing.junit4.FeaturedRule`, `example.checkout.CheckoutFlags` and your Compose test rule factory.

```kotlin
@get:Rule(order = 0)
val flags = FeaturedRule(environment) {
    set(CheckoutFlags.newCheckout, true)
    remote { put("size", "20") }
}

@get:Rule(order = 1)
val ui = createAndroidComposeRule<MainActivity>()
```

If a DI rule creates the graph, give it the first position and shift the other two orders. Installation runs on the test runner thread and must restore the previous binding on close. A failed installation must leave the graph unchanged. The rule cannot replace references captured before installation.

During the test, call `flags.remote.respondWith(...)` and trigger refresh through the UI. Use `flags.set` or `flags.reset` from a coroutine to exercise changes. The [complete instrumentation test](https://github.com/androidbroadcast/Featured/blob/2.0/sample/android-app/src/androidTest/kotlin/dev/androidbroadcast/featured/sample/CheckoutUiTest.kt) verifies the first frame, reset, refresh and Activity recreation.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Keep manual QA choices across restarts](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides)
