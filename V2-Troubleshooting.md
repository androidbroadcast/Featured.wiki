# Diagnose a build or an unexpected value

Start with the exact module, build variant or target, and the account that reproduces the problem. A library can legitimately have a different build default from its caller.

## Gradle and generated code

| Symptom | First check |
| --- | --- |
| Plugin not found | Put `mavenCentral()` in `pluginManagement.repositories` in settings. Check the [plugin ID and version](https://github.com/androidbroadcast/Featured/wiki/V2-Setup). |
| Core resolves, but the plugin or compiler does not | Check both repository blocks. If filtering by group, include the `dev.androidbroadcast.featured.application` marker subgroup. Check `buildSrc` separately. |
| The app resolves an older build | Check plugin management, the version catalog, BOM, dependency locks and any local repository placed before Central. |
| No `featured` extension in a library | Apply `dev.androidbroadcast.featured` in that module. For an applied script, use the [typed extension and shared classpath](https://github.com/androidbroadcast/Featured/wiki/V2-Modules#keep-a-long-declaration-list-in-a-separate-script). |
| Generated group is missing | Build the selected variant once. Check `packageName`, the flag group and the module that owns it. |
| The group resolves but `isNewCheckoutEnabled` is missing | Import the generated extension separately. Check whether `getter` changed its name and whether the group is public across modules. |
| `Unknown target or variant` | Use the full name in the owning module, such as `qaDebug` for Android or `target("iosArm64")` in KMP. |
| `Conflicting forceFor` | Remove `defaultFor` or `resolverFor` for that same condition. A fixed parameter needs neither. |
| `Duplicate Featured key` | Read the two owners in the error. Keep one declaration or assign distinct keys. See [module ownership](https://github.com/androidbroadcast/Featured/wiki/V2-Modules). |
| `Featured IR disabled` | Check the Kotlin compiler version. Ordinary generated reads still work. See [compiler behavior](https://github.com/androidbroadcast/Featured/wiki/V2-Builds#what-the-kotlin-compiler-can-optimize). |

For an unflavored Android app called `app`, build and inspect the resolved graph with these commands.

```sh
./gradlew :app:assembleDebug
./gradlew :app:dependencyInsight --configuration debugRuntimeClasspath --dependency featured-core
cat app/build/featured/debug/keys.txt
```

For a flavored app, substitute the actual variant in all three commands. In Android Studio select that same variant. Generated sources live under the module’s `build/generated/featured` directory. KMP produces common declarations and target-specific implementations.

## The wrong screen appears

1. Call [`explainCheckout(flags)`](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution). Check the source before changing any server values.
2. If the source is `FORCED`, inspect the build rule in the declaring module. If it is `OVERRIDE`, reset the application key in the QA build.
3. For `MISSING` or `INVALID`, verify the raw remote key and value. The checkout example maps the application key `checkout.enabled` to the remote key `checkout_enabled`. A Boolean string must be exactly `true` or `false`.
4. Check whether the session has an active response. A successful `fetch()` alone keeps the previous values. Look at `activate()` or `refresh()` and handle `UpdateResult.Failure`.
5. Check the reader’s lifetime. A snapshot intentionally keeps the previous version, and a different account may have its own active map.

## The screen does not refresh

- Calling `getMaxItems()` during composition reads one value. Use [`collectAsState`](https://github.com/androidbroadcast/Featured/wiki/V2-Compose) to observe changes.
- A group without an initial snapshot starts at `null`. Render a placeholder or supply a snapshot for the current account.
- If the value stayed equal while the source changed, the flow suppresses the repeat. Use `inspect` to see its current origin.
- A closed session ends its observations. Pass the new account’s values into the UI.

## A provider operation fails

| Symptom | Action |
| --- | --- |
| `UnsupportedOperationException` on fetch, activate or updates | Check whether the provider implements that operation. A refresh-only provider supports `refresh()`. |
| `UnsupportedOperationException` on a snapshot | Publish immutable versions using [`activeValues`](https://github.com/androidbroadcast/Featured/wiki/V2-Providers). |
| Provider initialization failed | Inspect `session.initializationError`. Recover with a successful activation or refresh. The property records the opening failure. |
| Firebase activated elsewhere | Coordinate access, then call [`reloadActive()`](https://github.com/androidbroadcast/Featured/wiki/V2-Firebase) on the shared adapter. |
| An override failed to load | Check the absolute private file path and storage error. Session creation fails if the override store cannot be prepared. |
| Overrides are unavailable in production | This is expected for [QA-only dependencies](https://github.com/androidbroadcast/Featured/wiki/V2-Overrides). Move override imports and actions into the selected source set. |

If you need to report a bug, include the version, platform, variant, minimal declaration, expected outcome and actual source and candidate status. Leave credentials and user data out of the report.

---

[All 2.0 guides](https://github.com/androidbroadcast/Featured/wiki/V2) · [Check the resolver table](https://github.com/androidbroadcast/Featured/wiki/V2-Resolution)
