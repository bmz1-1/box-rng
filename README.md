# Box RNG

A mobile-first tabletop box-opening incremental game. Includes 10 crate tiers, loot rarities, autosave, auto-income, 100 upgrade levels across 10 skill-tree branches, and an Android APK build workflow.

## Play locally

```bash
npm install
npm run build
npm run dev
```

## Build the Android APK

1. Open the **Actions** tab in this repository.
2. Select **Build Android APK** and choose **Run workflow** (or wait for a push build).
3. Open the completed workflow run and download the **Box-RNG-debug-APK** artifact.
4. Extract the ZIP to find `app-debug.apk`.

The workflow creates the Capacitor Android project and builds a debug APK. This is an installable test build, not a Play Store-signed release.
