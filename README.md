# LearnStep Kids — Android project

This Android Studio project packages the latest LearnStep V2 frontend into an offline-first Android WebView app, branded as **LearnStep Kids**.

## Included from LearnStep V2
- Student and teacher demo workspaces and role switcher
- Lessons and worked examples
- Practice questions, staged hints and answer feedback
- Progress tracking and adaptive question selection (rule-based)
- Focus timer, planner, homework and leaderboard
- Materials library and teacher assignment tools
- Local browser storage for demo activity and preferences
- Easter egg theme interaction from the latest V2 build

## Android integration
- Portrait-first phone layout
- Offline HTML/CSS/JavaScript bundled in `app/src/main/assets/index.html`
- WebView JavaScript and DOM storage enabled
- Android document picker support for material uploads
- External web links open in the device browser
- No runtime third-party SDK dependency

## Build the APK
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`LearnStep-Kids-Android`) in Android Studio.
3. Allow Gradle sync to download Android Gradle Plugin 8.7.3 and its Gradle distribution if needed.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will place the debug APK under `app/build/outputs/apk/debug/app-debug.apk`.

Command line after Android SDK and Gradle are installed:

```bash
gradle assembleDebug
```

## Important product limitations
This is a frontend app wrapper around the existing LearnStep V2 prototype. It does not provide real authentication, server-side student accounts, cloud sync, secure teacher/student permissions, real assignment delivery, or a production database. The teacher roster and class analytics remain sample data. Those features require a backend and a separate security/privacy implementation before deployment to real schools or children.

## App identity
- Application ID: `com.learnstep.kids`
- Version: `1.0.0`
- Minimum Android: 7.0 (API 24)
- Target SDK: 35
