# Using the Tuya SDK docs

Local copy of the Tuya Smart App SDK docs (Android and iOS), downloaded 2026-12-31. Check here before writing code that uses the Tuya SDK.

## Finding a page

1. Grep `INDEX.md` for the topic, for example `grep -i "pairing" INDEX.md`. Do not read the whole file (about 100 KB).
2. For a class, method or error code, grep the docs directly: `grep -rl --include='*.md' "ThingHomeSdk" "Android Platform"`.
3. Read the matching `.md` file. Skip the PDFs: they hold the same pages, and some are older than the Markdown.

Paths here are relative to this folder. They contain spaces, so quote them.

## Choosing the right page

- Stay in the branch you are building for: `Android Platform/` or `iOS Platform/`. APIs differ between them.
- Titles repeat (Changelog, Device Pairing, Error Codes). Use the sidebar position in `INDEX.md` to tell them apart.
- Home SDK: core APIs, you build the UI. BizBundle SDK: business logic layer. UI BizBundle: ready-made screens. Extension SDK: cameras, locks, robot vacuums, travel devices.

## Following links

Links inside the docs point to developer.tuya.com. Take the `id=` value and grep it in `INDEX.md` to get the local file. If it is not there, the page was not downloaded (for example Preparation, `Ka69nt983bhh5`). Read it online: adding `.md` before the `?` in the URL returns Markdown.

## Rules

- Do not guess API names, parameters or dependency versions. Take them from the docs.
- If the docs are unclear or disagree, check the official samples next to this folder:
  - Android: `../tuya-home-android-sdk-sample-kotlin`, `../tuya-home-android-sdk-sample-java`.
  - iOS: `../tuya-home-ios-sdk-sample-swift` (SDK 7.11, updated October 2026).
  - Do not base new code on `../tuya-home-ios-sdk-sample-objc`. Tuya stopped maintaining it in July 2024, at SDK 5.8.
- Write iOS code in Swift. Where a page only has an Objective-C example, translate it and check the call against the Swift sample.
- Class-level API reference for Android: `../tuya-home-android-sdk-sample-java/Api Reference/`.
- Say which page you relied on when you implement an SDK feature.
