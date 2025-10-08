_Thanks to ChatGPT-5 on Oct 8, 2025_

# What You Learned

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