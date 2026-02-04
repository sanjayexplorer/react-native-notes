# React Native Notes — Android Build Guide

This guide provides a clear, step-by-step process for building Android artifacts with Expo Application Services (EAS). It also covers optional keystore creation and converting an `.aab` into a universal `.apk` for distribution.

## What You’ll Produce

- **Preview builds** for testing
- **Production builds** for release
- (Optional) A **universal APK** generated from an `.aab`

## Prerequisites

- An Expo account: https://expo.dev
- EAS CLI installed globally:

```bash
npm install -g eas-cli
```

## Build Android Artifacts with EAS

1. **Authenticate with Expo**

```bash
eas login
```

2. **Configure EAS for the project**

```bash
eas build:configure
```

3. **Run an Android build**

Preview build:

```bash
eas build -p android --profile preview
```

Production build:

```bash
eas build -p android --profile production
```

### Optional: Prebuild for Bare Workflow Projects

If the project uses the bare workflow, generate native projects first:

```bash
npx expo prebuild --skip-dependency-update react-native,react
```

## Generate a Keystore (Manual Signing)

If you need to sign the app manually, create a release keystore:

```bash
keytool -genkey -v \
  -keystore my-release-key.keystore \
  -alias my-key-alias \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

> **Security note:** Do not commit keystores or passwords to version control.

## Convert `.aab` to a Universal `.apk`

1. Download the `.aab` file produced by EAS.
2. Use `bundletool` to generate a universal APK:

```bash
java -jar bundletool-all-1.17.1.jar build-apks \
  --bundle=your-app.aab \
  --output=your-app.apks \
  --mode=universal \
  --ks=my-release-key.keystore \
  --ks-key-alias=my-key-alias \
  --ks-pass=pass:YOUR_KEYSTORE_PASSWORD \
  --key-pass=pass:YOUR_KEY_PASSWORD
```

3. Extract the APK:

```bash
unzip your-app.apks
```

The universal APK will be located at:

```
your-app.apks/universal.apk
```

## Quick Summary

- Install EAS CLI
- Log in to Expo
- Run `eas build:configure`
- Build with `eas build -p android --profile production`
- (Optional) Convert `.aab` to `.apk` using `bundletool`
