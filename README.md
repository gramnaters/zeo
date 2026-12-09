# Zeo — community patched Hotstar build

[![CI](https://github.com/gramnaters/zeo/actions/workflows/ci.yml/badge.svg)](https://github.com/gramnaters/zeo/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/gramnaters/zeo?label=release)](https://github.com/gramnaters/zeo/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gramnaters/zeo/total)](https://github.com/gramnaters/zeo/releases)

Patched Hotstar / Disney+ APK with premium auth baked in at the smali layer.
Rebuilt weekly when upstream ships a new version. Every build stays online —
grab the latest or roll back to any prior release.

[Latest release](https://github.com/gramnaters/zeo/releases/latest)

<!-- LATEST_BUILD_START -->
| Build | Version | APK |
|-------|---------|-----|
| `260121` | `26.11.23.1` | [Download](https://github.com/gramnaters/zeo/releases/download/260121/Zeo-v26.11.23.1-arm64.apk) |
<!-- LATEST_BUILD_END -->

## Install

- **Obtainium** (auto-update): [![Add to Obtainium](https://raw.githubusercontent.com/ImranR98/Obtainium/refs/heads/main/assets/graphics/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%7B%22id%22%3A%22in.startv.hotstar%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fgramnaters%2Fzeo%22%2C%22author%22%3A%22gramnaters%22%2C%22name%22%3A%22Zeo%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Afalse%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22Zeo.%2A%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22invertAPKFilter%5C%22%3Afalse%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22sortMethodChoice%5C%22%3A%5C%22date%5C%22%2C%5C%22versionDetection%5C%22%3Atrue%2C%5C%22about%5C%22%3A%5C%22Weekly%20community%20patch%20build%20of%20Hotstar%20with%20premium%20cookie%20injection.%5C%22%7D%22%7D)
- **Manual**: download the APK from [Releases](https://github.com/gramnaters/zeo/releases), sideload on arm64 Android. Uninstall the Play Store build first — signing key differs, Android won't allow an overwrite.

## How it works

A weekly CI run (Monday 06:00 UTC) checks APKPure for a new Hotstar version.
If one's out, the pipeline downloads the base APK, decompiles it with apktool,
injects two smali patches — `CookieSeeder` (seeds auth cookies from repo
secrets into `assets/cookies/` on first launch) and `CookieFileReader` —
patches `UserPreferences` to return the seeded token, recompiles, signs with
the repo keystore, and publishes a new release. Old releases are never pruned,
so every prior build stays available.

The auth JWT renews at build time through Hotstar's `switchProfile` BFF
endpoint, so a fresh build ships with a live token. The in-app seeder then
takes over for subsequent renewals.

## Build your own

Fork the repo, set these repo secrets under *Settings → Secrets and variables → Actions*:

| Secret | What |
|---|---|
| `COOKIE_SESSION_USER_UP` | Hotstar JWT (`userUP` cookie) |
| `COOKIE_USER_UP` | same JWT, static seed copy |
| `COOKIE_USER_HID` | `userHID` cookie |
| `COOKIE_USER_PID` | `userPID` cookie |
| `COOKIE_DEVICE_ID` | `deviceId` cookie |
| `COOKIE_MEDIA_TOKEN` | media/playback token (optional) |
| `SIGNING_KEYSTORE_BASE64` | base64 of your `.keystore` / `.jks` |
| `SIGNING_KEY_PASSWORD` | keystore password |
| `SIGNING_KEY_ALIAS` | key alias |

Then run the **Build** workflow manually, or wait for the weekly check.

## Disclaimer

Unofficial community patch build for personal use. Not affiliated with,
endorsed by, or related to Hotstar, Disney, Jio, or Star. The account
credentials seeded into this repo's builds belong to the repo owner — use your
own account's cookies to build for yourself.
