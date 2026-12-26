---
name: build-mobile-app
description: Creates a mobile app and builds it into an Android APK and an unsigned iOS IPA. Use when the user asks to make, build, compile, update or fix an Android app, iPhone app, APK or IPA.
---

# Build a mobile app

Write a Flutter app, push it to the user's GitHub repository, and let GitHub Actions compile it. Do not try to compile locally: the workspace usually cannot download the Android SDK, and IPA builds need macOS.

Assume the user may be on a phone with no terminal. Do every technical step for them where tools allow.

## 1. Settle the request

Ask only for what is missing:

- What the app does
- The app's name
- Android, iOS or both
- Which GitHub repository to use

If the user has no repository, ask them to create one at github.com/new with a README, so that it is not empty. Mention that anyone can see the code in a public repository, and that macOS builds in a private one use up included Actions minutes faster.

Tell the user before starting an iOS build that the IPA is unsigned. See "Installing" below.

## 2. Write the app

Create these files at the repository root:

- `lib/main.dart` and other Dart files under `lib/`
- `pubspec.yaml`, with `name` in lowercase_with_underscores
- `.github/workflows/build.yml`, copied from `${CLAUDE_PLUGIN_ROOT}/skills/build-mobile-app/assets/build.yml`

Minimal `pubspec.yaml`:

```yaml
name: my_app
description: Short description.
publish_to: none
version: 1.0.0+1
environment:
  sdk: ">=3.4.0 <4.0.0"
dependencies:
  flutter:
    sdk: flutter
flutter:
  uses-material-design: true
```

In the workflow, set:

- `APP_TITLE`: the name under the icon. Use letters, digits and spaces only.
- `APP_ORG`: a reverse domain such as `com.example`. Never change it after the first release.

Remove the `android` or `ios` job if the user does not want that platform. The workflow generates the `android/` and `ios/` folders. Commit those folders only when the app needs native changes, such as camera permission text.

Keep dependencies few. Never put API keys or passwords in the code: anyone can extract them from an APK or IPA.

## 3. Push and build

Attach the repository with push access, then commit and push to its default branch once the user agrees. A push to `main` or `master` starts the build. It can also be started from the Actions tab.

If GitHub refuses the workflow file for lack of permission, give the user the file's contents to add through GitHub's website at `.github/workflows/build.yml`.

## 4. Check the result

Watch the run. If it fails, read the failing step's log, fix the cause and push again. Never say the app is built until the run has succeeded and the file is listed on the release.

Then give the user the repository's Releases page, where the APK and IPA are attached.

## Installing

**APK**: open the file on the Android phone and allow installs from that source when asked. It is signed with a temporary debug key, which changes on each build. The user must therefore uninstall the old version before installing a new one, which deletes the app's data. Google Play needs a permanent signing key.

**IPA**: an iPhone will not install an unsigned IPA directly. It must first be signed with an Apple account, either through a paid Apple Developer membership (needed for TestFlight and the App Store) or through a sideloading tool with a personal account.

Never ask for signing keys, certificates or passwords in chat. The user adds them to the repository's Actions secrets themselves.
