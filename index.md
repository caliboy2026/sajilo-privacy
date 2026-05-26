---
layout: default
title: Privacy Policy
description: Privacy policy for Sajilo (Android) and Roman to Nepali (iOS).
---

# Privacy Policy

**Effective date:** May 25, 2026
**Last updated:** May 25, 2026

This Privacy Policy describes how the **Sajilo** Nepali keyboard application
for Android (package `com.sajilo.keyboard`) and its iOS counterpart
**Roman to Nepali** (bundle identifier `com.romantonepali.app` and the
companion keyboard extension `com.romantonepali.core`) handle information.
Both applications are developed and maintained by the same team and share
the same on-device data practices; references in this document to "the
application" or "the keyboard" apply to both unless explicitly stated
otherwise.

## 1. Overview

The application is a Romanised-input Nepali keyboard. It runs entirely
on the user's device. We do **not** collect, transmit, sell, share, or
otherwise process any personal data on remote servers. The application
does not require an active internet connection in order to function, and
on Android it does not declare the `INTERNET` permission in its
manifest.

The remainder of this document is provided for transparency and to
satisfy app-store, regulatory, and user-trust requirements, but the
substantive answer to any "what happens to my data" question is: it
never leaves your device.

## 2. Information We Do Not Collect

The application does not collect, log, transmit, or have access to any
of the following:

- Keystrokes, text content typed by the user, or text content read from
  any other application.
- Personally identifiable information such as name, email address,
  postal address, telephone number, or government identifiers.
- Device identifiers such as IMEI, Android Advertising ID, iOS
  Identifier for Advertisers (IDFA), MAC address, or device serial
  number.
- Location data (precise or approximate, foreground or background).
- Contacts, calendars, photos, microphone audio, camera input, or any
  other system data source.
- Usage analytics, crash reports, telemetry, or behavioural metrics.
- Cookies or any other browser-style tracking technology.

The application contains no third-party software development kits
(SDKs) for analytics, advertising, attribution, social login, push
messaging, or any similar purpose. No data is shared with any third
party because no data is gathered to begin with.

## 3. Information Stored Locally on Your Device

To function as a keyboard, the application stores a small amount of
data in private, sandboxed storage on the user's own device. This data
is not transmitted off the device and is not accessible to other
applications.

| Information | Where it is stored | Why it exists |
|---|---|---|
| Words you commit while typing ("learned words") | Android: private app storage under `/data/data/com.sajilo.keyboard/` via Jetpack DataStore. iOS: the keyboard extension's shared App Group container, scoped to `com.romantonepali.app`. | The keyboard ranks words you have used before higher in subsequent predictions so common words surface faster. |
| User preferences (selected theme, vibration setting, etc.) | Android: Jetpack DataStore in the same private app storage. iOS: shared `UserDefaults` in the App Group container. | To restore your chosen settings between launches. |
| The active text field's contents during composition | Held in volatile memory only while you are actively typing in another application. | The standard input-method composition / prediction loop. Discarded when the field loses focus. |

No copies of this information are made to external storage, cloud
services, or backup destinations controlled by us.

## 4. Permissions and System Access

### Android

The application declares the standard input-method system binding
permission, `android.permission.BIND_INPUT_METHOD`. This permission is
required by the Android operating system in order to register the
application as a keyboard, and may only be granted to system
input-method services. The application does **not** declare the
`INTERNET` permission and is therefore unable to make network
connections of any kind.

### iOS

The iOS keyboard extension operates by default in Apple's restricted
keyboard mode, which prevents the extension from communicating with
remote servers, reading the device's clipboard outside of explicit user
actions, or accessing sensitive system data.

The user may optionally enable **Allow Full Access** for the keyboard
in iOS Settings. The application uses Full Access exclusively to permit
the system haptic engine to fire vibration feedback on key press,
because iOS suppresses haptic feedback from extensions running in
restricted mode. **Even with Full Access enabled, the application does
not send any data over the network, contact any remote service, or
share any information with third parties.** No code path in the
application initiates a network request, regardless of the Full Access
setting.

## 5. How to Delete Your Data

Because no data leaves the device, deleting it does not require a
request to us. Two options, both effective immediately:

1. **Inside the application**, navigate to **Settings → Learned words
   → Clear my learned words** (Android) or **Settings → Clear my
   learned words** (iOS). This permanently removes the on-device
   learned-word history.
2. **Uninstall the application** through your device's standard
   application-management interface. The operating system erases the
   application's private storage as part of the uninstall process.

## 6. Children's Privacy

The application is not directed to children under the age of 13. It
does not knowingly collect personal information from any user,
including children. Because no personal information is collected, the
application poses no specific risk to users of any age in respect of
data collection.

## 7. Your Rights Under Privacy Laws

The application's complete absence of data collection means there is no
personal data on our systems to access, port, correct, restrict, or
delete in response to a rights request under regulations such as the
European Union's General Data Protection Regulation (GDPR), the United
Kingdom's UK GDPR, or the California Consumer Privacy Act / California
Privacy Rights Act (CCPA / CPRA).

If you nevertheless wish to make a formal request for any reason —
including to confirm that we do not hold data about you — you may do so
via the contact address below.

## 8. International Users

Data created by the application never leaves the user's device, and
the application does not initiate any international data transfer of
any kind.

## 9. Third-Party Services

The application is self-contained. It does not integrate any
third-party SDKs, services, or APIs. The application bundles two
open-source typefaces (Tiro Devanagari Hindi by David Březina /
Rosetta, and Instrument Serif by Instrument, both under the SIL Open
Font License version 1.1); these typefaces operate as static font
files and do not transmit data.

## 10. Changes to This Policy

If we change the application in a way that affects this policy, we
will update the document and revise the **Effective date** at the
top. Material changes will additionally be surfaced through the in-app
"Privacy policy" view in a subsequent release.

The canonical version of this policy is the one published at this URL.
Versions distributed inside the application package may lag the
canonical document by one release cycle.

## 11. Contact

For privacy questions, requests, or correspondence regarding either
application, contact us at:

<a href="mailto:support@mail.evanjay.com">support@mail.evanjay.com</a>

We will respond within a reasonable period and in any case within 30
days where applicable law so requires.

---

<small>Sajilo and Roman to Nepali are trademarks of their authors. This
document is provided for informational purposes; in the event of any
inconsistency between this policy and the actual behaviour of the
application, the behaviour of the application as observed on a current
release on a user's device prevails.</small>
