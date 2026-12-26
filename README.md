# Phone-For-Claude
A plugin make claude to create apk and ipa


## What it does

Describe an app to Claude. Claude writes it with Flutter, pushes it to a GitHub repository you choose, and GitHub Actions builds the files. The APK and IPA appear on that repository's Releases page.

## Install in Claude Code

```
/plugin marketplace add ibapcorn-bit/Phone-For-Claude
/plugin install phone-for-claude@phone-for-claude
```

Then ask: "Build me an Android and iPhone app that does X."

You need a GitHub repository for each app, connected to Claude with push access.

## Limits

- The APK uses a temporary debug key that changes on each build. Uninstall the old version before installing a new one, which deletes the app's data. Google Play needs a permanent signing key.
- The IPA is unsigned. An iPhone will not install it until it is signed with an Apple account.
