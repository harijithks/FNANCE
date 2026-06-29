# Building FinanceTracker APK

## Option 1: Using Android Studio (Recommended)

### Prerequisites
1. Install [Android Studio Hedgehog (2023.1.1) or newer](https://developer.android.com/studio)
2. Install Android SDK (API 24-34) via Android Studio's SDK Manager
3. JDK 17 (bundled with Android Studio)

### Steps
1. Open Android Studio
2. Select **File → Open** and choose the `FinanceTracker` folder
3. Wait for Gradle sync to complete (this may take 5-15 minutes on first run)
4. Connect your Android phone via USB (enable USB Debugging in Developer Options)
5. Select your device from the device dropdown
6. Click the **Run** button (green play icon) or press `Shift + F10`

The app will be installed directly on your phone!

### Build APK without installing
1. Open the project in Android Studio
2. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**
3. Find the APK at: `app/build/outputs/apk/debug/app-debug.apk`
4. Transfer this file to your phone and install it

---

## Option 2: Using GitHub Actions (Zero Local Setup)

### Steps
1. Upload this project to a GitHub repository
2. Go to **Actions** tab in your repository
3. The workflow will automatically build the APK
4. Click on the latest successful run
5. Scroll down to **Artifacts** and download `app-debug.apk`
6. Transfer the APK to your phone and install

---

## Option 3: Using Command Line (Gradle Wrapper)

### Prerequisites
- JDK 17 installed
- Android SDK installed with `ANDROID_HOME` or `ANDROID_SDK_ROOT` environment variable set

### Steps
```bash
# Navigate to project folder
cd FinanceTracker

# Create local.properties with your SDK path (Windows example)
echo sdk.dir=C:\Users\%USERNAME%\AppData\Local\Android\Sdk > local.properties

# Build debug APK
./gradlew assembleDebug

# Find APK at:
# app/build/outputs/apk/debug/app-debug.apk
```

---

## Installing the APK on Your Phone

1. Transfer the APK file to your phone (via USB, email, cloud storage, or messaging)
2. On your phone, open the file manager and find the APK
3. Tap on the APK file
4. If prompted, allow **Install from unknown sources** for your file manager/browser
5. Tap **Install**
6. Open **FinanceTracker** from your app drawer!

---

## Troubleshooting

### Gradle Sync Issues
- If you see "Gradle sync failed", try: **File → Invalidate Caches / Restart → Invalidate and Restart**
- Make sure you have a stable internet connection (Gradle downloads dependencies on first run)

### Build Errors
- Ensure `local.properties` exists with correct `sdk.dir` path
- Check that Android SDK API 34 is installed in SDK Manager

### Install Issues on Phone
- Enable **Developer Options** and **USB Debugging** for direct install
- For APK install, allow installation from the source app (e.g., Chrome, Files)
- Minimum Android version: **Android 7.0 (API 24)**

---

## Signing the Release APK (Optional)

To create a signed release APK for distribution:

1. In Android Studio: **Build → Generate Signed Bundle / APK → APK**
2. Create a new keystore or use existing one
3. Select `release` build variant
4. The signed APK will be at `app/release/app-release.apk`
