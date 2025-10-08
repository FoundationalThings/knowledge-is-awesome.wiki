_The knowledge is provided with thanks to ChatGPT-5 on Oct 8, 2025_

[Reference link](https://chatgpt.com/c/68e57c03-00e4-832a-80e8-062819ce1071)

# What Was Learned
_while trying to change Android namespace and the applicationId_

## namespace ≠ applicationId
They’re decoupled — namespace affects internal code; applicationId defines the published/installed app identity.

## Manifest no longer drives the package name
As of AGP 8+, Gradle uses namespace instead of the manifest’s package attribute.

## Generated files can cache old namespaces
React Native’s autolinking system uses whatever namespace existed at generation time — so after renames, a full clean is essential.

## Rebuild from a clean slate when in doubt
Clearing Gradle and React Native caches is safer (and often faster) than chasing mysterious “package does not exist” errors.

## To set it early for new projects
Use:

`npx react-native init MyAppName --package com.foundationalthings.myappname`

to get a consistent namespace and applicationId from day one.



***

# Changing Android Namespace and Application ID (React Native Project)

## Goal

Rename the Android app’s internal and external identifiers from
`com.appname → com.foundationalthings.appname`
to reflect the project’s brand and structure consistently.


## Key Concepts
Term | What It Means | Affects | Notes
-- | -- | -- | --
`namespace` | Internal code namespace (for generated classes, resources, etc.) | Java/Kotlin source code | Introduced in AGP 7+, required in AGP 8+
`applicationId` | External identifier Android uses for install, update, and Play Store | Installed package name | Can be different from namespace
package attribute (in manifest) | Used to be the same as namespace | `AndroidManifest.xml` | Deprecated in AGP 8+ — now inferred automatically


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