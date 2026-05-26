---
layout: default
title: Sajilo — Privacy Policy
description: How Sajilo Nepali Keyboard handles your data (it doesn't).
---

# Sajilo — Privacy Policy

**Last updated:** May 25, 2026

Sajilo is a Nepali keyboard for Android. This policy explains exactly what
data Sajilo handles, where it lives, and what it does not do.

## TL;DR

- Sajilo runs **entirely on your device**.
- **Nothing you type is sent to us or to any third party.**
- We have no analytics, no telemetry, no cloud sync, no ads, no tracking.
- The keyboard does not request the Android `INTERNET` permission.

## What data Sajilo handles

| Data | Where it lives | What it's used for |
|---|---|---|
| Words you commit while typing | Private app storage on your device (`/data/data/com.sajilo.keyboard/`) | The keyboard ranks frequently-used words higher in future predictions. Cleared instantly via **Settings → Learned words → Clear my learned words**. |
| Your preference choices (theme, haptic feedback, etc.) | Private app storage on your device (Android Jetpack DataStore) | To remember your settings between launches. |
| The current text input field's contents while you're actively typing in another app | Held briefly in memory only while you're typing — not persisted. | The IME's standard transliteration/prediction loop. Discarded as soon as you leave the field. |

## What Sajilo does NOT do

- Sajilo **does not collect or transmit** any personal data, keystrokes,
  contacts, location, device IDs, advertising IDs, or anything else.
- Sajilo **does not require an internet connection**. The keyboard does
  not declare the `INTERNET` permission in its Android manifest.
- Sajilo **does not include third-party SDKs**. There is no Google
  Analytics, Firebase, Crashlytics, Facebook SDK, or any ad network code.
- Sajilo **does not share** any data with anyone. There is no sharing
  because there is nothing to share.
- Sajilo **does not target children specifically** but, given that it
  collects no data of any kind, it also poses no risk to anyone under 13
  who happens to use it.

## How to remove your data

Two options, both effective immediately:

1. In Sajilo: **Settings → Learned words → Clear my learned words**. This
   wipes the on-device learned-word history without uninstalling the app.
2. Uninstall Sajilo from Android Settings → Apps → Sajilo → Uninstall.
   Android purges the app's private storage when the app is removed.

## Permissions Sajilo requests

Sajilo requests the standard Android Input Method Service permission
(`BIND_INPUT_METHOD`) which is required for any third-party keyboard. No
other permissions are requested.

## Open-source resources

Sajilo bundles two open-source fonts (Tiro Devanagari Hindi and Instrument
Serif, both SIL Open Font License v1.1). The Nepali prediction lexicon,
the input method service, the app interface, and the underlying engine
are developed in-house.

## Changes to this policy

If we ever change what Sajilo does with data, this document will be
updated and the "Last updated" date at the top will change. Material
changes will also be flagged in the in-app Settings → Privacy policy
view of a future release.

## Contact

For privacy questions: [support@mail.evanjay.com](mailto:support@mail.evanjay.com)
