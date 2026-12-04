# screens: success

- commit: 120ef543f60736dff33cc905f4f745bf9cab6416
- ref: main
- run: https://github.com/plentysoftware/plenty-music/actions/runs/47231708388
- time: 2026-12-04T00:27:37Z

## Errors
```
```
## End of the log
```
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuItemPopup.kt:124:50 'val width: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuView.kt:144:35 'val defaultDisplay: Display!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuView.kt:144:50 'val width: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/ConnectJoinActivity.kt:222:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/ConnectJoinActivity.kt:235:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/FamilyContacts.kt:301:24 Unnecessary non-null assertion (!!) on a non-null receiver of type 'JsonObject'.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:54:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:55:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:56:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:57:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/PlentySettingsScreen.kt:402:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/ui/PlentyUi.kt:328:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:335:20 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:357:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-music/plenty-music/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:417:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.

> Task :plenty-apps:commons:compileDebugJavaWithJavac
> Task :plenty-apps:commons:compressDebugJavaRes
> Task :plenty-apps:commons:bundleLibCompileToJarDebug
> Task :plenty-apps:commons:bundleLibRuntimeToDirDebug
> Task :app:mapFossDebugSourceSetPaths
> Task :app:compileFossDebugNavigationResources
> Task :app:createFossDebugCompatibleScreenManifests
> Task :app:extractDeepLinksFossDebug

> Task :app:processFossDebugMainManifest
/home/runner/work/plenty-music/plenty-music/app/src/main/AndroidManifest.xml Warning:
	uses-permission#com.samsung.android.providers.context.permission.WRITE_USE_APP_FEATURE_SURVEY was tagged at AndroidManifest.xml:0 to remove other declarations but no other declaration present

> Task :app:processFossDebugManifest
> Task :app:processFossDebugManifestForPackage
> Task :app:mergeLibDexFossDebug
> Task :app:mergeFossDebugJniLibFolders
> Task :app:mergeFossDebugNativeLibs

> Task :app:stripFossDebugDebugSymbols
Unable to strip the following libraries, packaging them as they are: libandroidx.graphics.path.so. Run with --info option to learn more.

> Task :app:processFossDebugResources
> Task :app:validateSigningFossDebug
> Task :app:writeFossDebugAppMetadata
> Task :app:writeFossDebugSigningConfigVersions

> Task :app:compileFossDebugKotlin
w: file:///home/runner/work/plenty-music/plenty-music/app/src/main/kotlin/org/plentysoftware/music/Http.kt:75:86 Condition is always 'true'.
w: file:///home/runner/work/plenty-music/plenty-music/app/src/main/kotlin/org/plentysoftware/music/listen/Listen.kt:93:68 Cast is redundant.

> Task :app:compileFossDebugJavaWithJavac
> Task :app:compressFossDebugJavaRes
> Task :app:mergeFossDebugJavaResource
> Task :app:dexBuilderFossDebug
> Task :app:mergeProjectDexFossDebug
> Task :app:packageFossDebug
> Task :app:createFossDebugApkListingFileRedirect
> Task :app:assembleFossDebug
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run-1796343141130.json

[Incubating] Problems report is available at: file:///home/runner/work/plenty-music/plenty-music/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 4m 12s
62 actionable tasks: 62 executed
Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.8.2/userguide/configuration_cache_enabling.html

## light

- light: tab Library, tab 3 of 4: opened Liked songs, Playlist · 0 songs
- Settings > Music sources, 1 on: opened a new screen or dialog
- Settings > Sound, Flat on This phone: opened a new screen or dialog
- Settings > Streaming and downloads: opened a new screen or dialog
- Settings > Listen, Shazam: opened a new screen or dialog
- Settings > Requests: opened a new screen or dialog
- Settings > Speakers: opened a new screen or dialog
- Settings > Car mode, Opens by itself in the car: opened a new screen or dialog
- Settings > Make it yours: opened a new screen or dialog
- Settings > Accessibility: opened a new screen or dialog
- Settings > Language and region: opened a new screen or dialog
- Settings > Notification settings: opened another app (com.android.settings)
- Settings > About Notification settings: opened a new screen or dialog
- Settings > Plenty Connect: opened a new screen or dialog
- Settings > Your data: opened a new screen or dialog
- Settings > Recycle bin: opened a new screen or dialog
- Settings > About Recycle bin: opened a new screen or dialog
- Settings > Privacy and security: opened another app (com.google.android.apps.nexuslauncher)
- Settings > Advanced: opened a new screen or dialog
- Settings > Help: opened another app (com.android.chrome)
- Settings > About: opened a new screen or dialog

## dark

- dark: tab Library, tab 3 of 4: opened Liked songs, Playlist · 0 songs
- Settings > Music sources, 1 on: opened a new screen or dialog
- Settings > Sound, Flat on This phone: opened a new screen or dialog
- Settings > Streaming and downloads: opened a new screen or dialog
- Settings > Listen, Shazam: opened a new screen or dialog
- Settings > Requests: opened a new screen or dialog
- Settings > Speakers: opened a new screen or dialog
- Settings > Car mode, Opens by itself in the car: opened a new screen or dialog
- Settings > Make it yours: opened a new screen or dialog
- Settings > Accessibility: opened a new screen or dialog
- Settings > Language and region: opened a new screen or dialog
- Settings > Notification settings: opened another app (com.android.settings)
- Settings > About Notification settings: opened a new screen or dialog
- Settings > Plenty Connect: opened a new screen or dialog
- Settings > Your data: opened a new screen or dialog
- Settings > Recycle bin: opened a new screen or dialog
- Settings > About Recycle bin: opened a new screen or dialog
- Settings > Privacy and security: opened a new screen or dialog
- Settings > Advanced: opened a new screen or dialog
- Settings > Help: opened another app (com.android.chrome)
- Settings > About: opened a new screen or dialog

## The icon on the home screen

0 problems
```
