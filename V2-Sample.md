# Try the checkout demo with two accounts

Checkout lab lets you change a rollout while an order is open. It includes a local provider with predictable responses. You can try the entire flow without a Firebase project or service credentials.

<img src="https://raw.githubusercontent.com/androidbroadcast/Featured/2.0/sample/checkout-lab.png" width="285" alt="Checkout lab on Android for Alex, with a cart limit of 30, remote update buttons and QA controls">

## Run the demo

Use the [2.0 branch](https://github.com/androidbroadcast/Featured/tree/2.0) with JDK 17. Start from the repository root. The sample uses the source modules in this checkout. To integrate the published dependency in an existing app, use [setup](https://github.com/androidbroadcast/Featured/wiki/V2-Setup).

| Platform | How to start |
| --- | --- |
| Android | Select `:sample:android-app` and debug in Android Studio. Run on API 24 or newer. To build the APK only, run `./gradlew :sample:android-app:assembleDebug`. |
| Desktop | Run `./gradlew :sample:desktop:run`. |
| iOS | Open [iosApp.xcodeproj](https://github.com/androidbroadcast/Featured/tree/2.0/iosApp/iosApp.xcodeproj) on an Apple Silicon Mac with Xcode. Select the `iosApp` scheme and an iPhone simulator. |

Start with a fresh installation or select **Reset limit** if a previous Android debug session pinned the value.

## Keep one order unchanged

Start as Alex. The initial limit is 30 on Android, 40 on Desktop and 35 on the iOS simulator. The table shows Android.

| Action | Live limit | Frozen limit | What happened |
| --- | ---: | ---: | --- |
| Open the app | 30 | — | The classic checkout uses the Android default. |
| **Freeze current limit** | 30 | 30 | The order captures its value and source. |
| **Fetch** | 30 | 30 | The next response is staged. |
| **Activate** | 42 | 30 | New checkout and free shipping become visible. |
| **Refresh** | 30 | 30 | The next response omits the limit. The target default applies again. |
| **Activate** | 30 | 30 | Nothing is staged. The status shows no changes. |

The old order would still be valid if its snapshot had never been read before activation. See [snapshots](https://github.com/androidbroadcast/Featured/wiki/V2-Sessions) and [staged updates](https://github.com/androidbroadcast/Featured/wiki/V2-Updates).

## Switch accounts

Select **Switch to Sam**. Sam starts at 70. One **Refresh** changes Sam’s limit to 71. Return to Alex and check that Alex’s value stayed the same. The screen resets its local snapshot display when switching accounts.

## Try a persistent override

In Android debug, select **Set limit to 6**. Both accounts now see 6. Stop the process and reopen the same installation. After restart, refresh Sam once while the override is active. Select **Reset limit** to reveal 71 for Sam and 30 for Alex. The release screen omits these controls.

## Find the implementation

- [Checkout declarations](https://github.com/androidbroadcast/Featured/blob/2.0/sample/feature-checkout/build.gradle.kts) define the target defaults and rollout policy.
- [Provider and shared UI](https://github.com/androidbroadcast/Featured/blob/2.0/sample/shared/src/commonMain/kotlin/dev/androidbroadcast/featured/SampleApp.kt) show both sessions, pending responses and snapshots.
- [Android debug entry point](https://github.com/androidbroadcast/Featured/blob/2.0/sample/android-app/src/debug/kotlin/dev/androidbroadcast/featured/sample/Debug.kt) shares one override coordinator.
- [Desktop UI test](https://github.com/androidbroadcast/Featured/blob/2.0/sample/desktop/src/jvmTest/kotlin/dev/androidbroadcast/featured/CheckoutDesktopTest.kt) walks through the two accounts.
- [Android UI test](https://github.com/androidbroadcast/Featured/blob/2.0/sample/android-app/src/androidTest/kotlin/dev/androidbroadcast/featured/sample/CheckoutUiTest.kt) installs a known session before the Activity starts.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Build the same behavior in your own app](https://github.com/androidbroadcast/Featured/wiki/V2-Flags)
