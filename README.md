# Nimbus Weather — Android APK

A self-contained weather app packaged as a native Android APK using [Capacitor](https://capacitorjs.com/).

## How the build works

Every push to `main` triggers the GitHub Actions workflow (`.github/workflows/build-apk.yml`), which:

1. Installs Capacitor CLI
2. Generates a fresh Android project (`npx cap add android`)
3. Copies `www/index.html` into it (`npx cap sync`)
4. Builds a debug APK with Gradle

The resulting APK is uploaded as a **build artifact** you can download straight from the Actions tab.

## Downloading your APK

1. Go to your repo on GitHub
2. Click **Actions** → pick the latest green run
3. Scroll to **Artifacts** → download `nimbus-weather-debug-<N>.zip`
4. Unzip → install `app-debug.apk` on your Android device

> **Enable "Install from unknown sources"** in Android Settings → Security before sideloading.

## App ID

The app is registered as `com.nimbusweather.app`. Change `appId` in `capacitor.config.json` before your first build if you want a different package name.

## Signed / Play Store release

See the commented-out `release` job in the workflow file. You'll need to:

1. Generate a keystore: `keytool -genkey -v -keystore my.jks -alias nimbus -keyalg RSA -keysize 2048 -validity 10000`
2. Base64-encode it: `base64 -i my.jks | pbcopy`
3. Add four secrets in **GitHub → Settings → Secrets and variables → Actions**:
   - `KEYSTORE_BASE64`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
   - `STORE_PASSWORD`
4. Uncomment the `release` job in the workflow

## Local development

```bash
npm install
# edit www/index.html
npm run sync        # copies assets to android/
npm run open        # opens Android Studio (requires local Android SDK)
```
