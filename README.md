# Tuya SDK docs

An offline copy of the [Tuya Smart App SDK documentation](https://developer.tuya.com/en/docs/app-development) for Android and iOS, arranged so that AI coding agents can search it while building an app.

This is an unofficial copy, downloaded on 2026-12-31. The documentation belongs to Tuya. For the current version, use the Tuya website.

## Contents

| Path | What it holds |
|---|---|
| `Android Platform/` | 217 pages, as Markdown and PDF |
| `iOS Platform/` | 213 pages as Markdown, 212 as PDF |
| `INDEX.md` | One line per page: sidebar position, title, local file and Tuya page ID |
| `AGENTS.md` | Lookup steps and rules for AI agents |
| `CLAUDE.md` | Loads `AGENTS.md` in Claude Code |

Folders follow the sidebar on the Tuya website. Each PDF has the same name as its Markdown file.

Prefer the Markdown. Tuya generates the PDFs separately, and 12 of them are more than 30 days older than the page they came from. The iOS page *Smart Travel SDK > Quick Start* has no PDF.

## Find a page

```bash
grep -i "pairing" INDEX.md
grep -rl --include='*.md' "ThingSmartHomeKit" "iOS Platform"
```

Links inside the pages point to the Tuya website. To open the local copy, search `INDEX.md` for the `id=` value in the link.

## Use it with an AI agent

Clone this repo next to your app, then add this line to the app's `AGENTS.md` or `CLAUDE.md`:

```text
Before writing code that uses the Tuya SDK, read ../tuya-sdk-docs/AGENTS.md and follow it.
```

`AGENTS.md` also refers to Tuya's sample projects. To make them available, clone them into the same parent folder:

- [tuya-home-android-sdk-sample-kotlin](https://github.com/tuya/tuya-home-android-sdk-sample-kotlin)
- [tuya-home-android-sdk-sample-java](https://github.com/tuya/tuya-home-android-sdk-sample-java)
- [tuya-home-ios-sdk-sample-swift](https://github.com/tuya/tuya-home-ios-sdk-sample-swift)
