# Edenfall

A browser driving game (Passo Sera), packaged for Android with Capacitor.

**Status:** loads and renders in a desktop browser test. Some original files are replaced by simple stand-ins.

## Folders
- `www/`: the game
- `android-extra/`: fullscreen and keep-screen-on code
- `.github/workflows/android.yml`: APK build

## Build the APK
1. In your GitHub repo: Add file > Upload files > `edenfall-android.zip`, then commit. Keep the name exactly.
2. Add file > Create new file, name it `.github/workflows/android.yml`, paste the contents of `android.yml`, then commit.
3. Open Actions, wait for the build, and download `Edenfall-apk`.

This is a debug APK for testing. A Play Store release needs a signed build.

## Performance
If it stutters, lower the graphics quality or choose 30 FPS.

## Stand-ins
Replace these with the originals (same names) if you recover them.
- `www/surface/`: generated textures and data
- `www/models/contact.bin`: blank data
- `www/models/forte.bin`, `promontorio.bin`: empty, so that scenery does not appear
- Falco R and Strale 82 reuse the first car's model (set in `index.html`)
- `www/plates/`: one loading image repeated
