_The knowledge is provided with thanks to ChatGPT-5 on Oct 8, 2025_

[Reference link](https://chatgpt.com/c/68e57c03-00e4-832a-80e8-062819ce1071)

# What Was Learned
_while trying to change Android `namespace` and the `applicationId`_

## `namespace` ≠ `applicationId`
They’re decoupled — `namespace` affects internal code; `applicationId` defines the published/installed app identity.

## Manifest no longer drives the package name
As of AGP 8+, Gradle uses `namespace` instead of the manifest’s package attribute.

## Generated files can cache old namespaces
React Native’s autolinking system uses whatever `namespace` existed at generation time — so after renames, a full clean is essential.

## Rebuild from a clean slate when in doubt
Clearing Gradle and React Native caches is safer (and often faster) than chasing mysterious “package does not exist” errors.

## To set it early for new projects
Use:

`npx react-native init MyAppName --package com.foundationalthings.myappname`

to get a consistent `namespace` and `applicationId` from day one.


***

# Changing Android `namespace` and `applicationId` (React Native Project)

## Goal

Rename the Android app’s internal and external identifiers from
`com.appname → com.foundationalthings.appname`
to reflect the project’s brand and structure consistently.


## Key Concepts
Term | What It Means | Affects | Notes
-- | -- | -- | --
`namespace` | Internal code `namespace` (for generated classes, resources, etc.) | Java/Kotlin source code | Introduced in AGP 7+, required in AGP 8+
`applicationId` | External identifier Android uses for install, update, and Play Store | Installed package name | Can be different from `namespace`
package attribute (in manifest) | Used to be the same as `namespace` | `AndroidManifest.xml` | Deprecated in AGP 8+ — now inferred automatically


## Modern Standard (AGP 8+)

In `android/app/build.gradle`:

```
android {
    namespace "com.foundationalthings.appname"

    defaultConfig {
        applicationId "com.foundationalthings.appname"
        minSdkVersion rootProject.ext.minSdkVersion
        targetSdkVersion rootProject.ext.targetSdkVersion
        versionCode 7
        versionName "0.1.3"
    }
}
```


✅ `namespace` defines your internal package name

✅ `applicationId` defines your installable app identifier

🚫 No package attribute needed in `AndroidManifest.xml`


## Steps to Safely Rename Your Android Package
1. Update `namespace` and `applicationId`

Edit `android/app/build.gradle` (the `Module: app` file in Android Studio’s Gradle Scripts section).

2. Rename the Java/Kotlin folder path

From:
```
android/app/src/main/java/com/appname/
```

To:
```
android/app/src/main/java/com/foundationalthings/appname/
```

Then update the top line of each file (e.g. `MainActivity.java`, `MainApplication.java`):
```
package com.foundationalthings.appname;
```

3. Verify the Manifest

In `android/app/src/main/AndroidManifest.xml`:

Top-level tag should not include a package attribute.

Update any component references if they use full paths:
```
android:name=".MainApplication"
```

or

```
android:name="com.foundationalthings.appname.MainApplication"
```

4. Clean all generated code and caches

Remove all traces of the old namespace:
```
cd android
./gradlew clean
rm -rf app/build
rm -rf .gradle
cd ..
```

Optional (recommended):
```
npx react-native-clean-project
```

Then rebuild fresh:

```
npx react-native run-android
```

If you had the app installed before, uninstall it first:

```
adb uninstall com.appname
```

5. Verify new namespace

Check that everything references the new identifier:

```
grep -R "com.appname" android/app/build
```

Should return no results.