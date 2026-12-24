# Android APK build path

The Android APK is not generated yet. After deploying the web app, use Capacitor to wrap it:

```bash
npm install @capacitor/core @capacitor/cli
npx cap init "TIM PAY" "com.timpay.app"
npx cap add android
```

Set the hosted web app URL in Capacitor configuration (`server.url`) for a remote-web wrapper, then run `npx cap sync android` and open the Android project in Android Studio to build a signed APK. Keep the API on HTTPS. For production, configure a proper app-domain allowlist, secure storage, and phone verification.
