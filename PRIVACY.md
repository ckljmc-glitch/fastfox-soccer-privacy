# First Touch Kids — Privacy Policy

**Effective date:** 20 May 2026
**App:** First Touch Kids (iOS)
**Developer:** Jimmy Choi (sole developer / publisher)
**Contact / Data Protection Officer:** ckljmc@gmail.com
**EU representative (GDPR Art. 27):** ckljmc@gmail.com — same individual,
   reachable for any data-protection inquiry from EU/UK residents.

First Touch Kids is designed for families. We built it to be safe for children
under 13 and compliant with the U.S. Children's Online Privacy Protection Act
(COPPA), the EU/UK GDPR-K, and Apple's Kids Category guidelines.

## Short version

- **We collect nothing.** No accounts, no email, no name, no birthday.
- **No analytics, no advertising, no third-party trackers.**
- **No network calls.** The app does not contact any server. Everything lives
  on the device.
- **No microphone, camera, location, contacts, photos, or notifications**
  without your explicit OS-level consent. The app currently uses none of these
  except optional local reminder notifications you can enable in Settings.
- **No social features, no chat, no user-generated content shared off-device.**

## What's stored on the device

All app state is written to a single JSON file in your device's local
Application Support directory:

- The child's nickname and age band (used only to size training drills)
- Training preferences (favourite skills, growth areas, helper availability)
- Completed missions and per-mission feedback (difficulty, enjoyment)
- Daily touch counts (the "Touch Ladder" feature)

Additionally, the standard iOS UserDefaults store keeps a few app
preferences and the timestamp of when your 7-day free trial began. None
of this is transmitted off the device.

This file never leaves the device. iCloud backup may copy it as part of the
standard device backup if you have iCloud Backup enabled, but Apple's iCloud
Backup is end-to-end encrypted to your Apple ID — we have no access to it.

You can delete every byte at any time from **Settings → Reset Everything**
inside the app, or by deleting the app.

## In-app purchases

If/when in-app purchases are enabled, payment is handled entirely by Apple
through the App Store. We never see or store your payment details. A
purchase unlocks premium missions on your device; no server-side account is
created.

## Children's privacy (COPPA)

We do not knowingly collect personal information from children. The nickname
and age band stored on-device are not transmitted to us or to any third party,
and the app cannot transmit them — there is no network call in the code path
that handles this data.

The app includes a **Parental Gate** (a math challenge) before any settings
that could affect data (Reset Everything, future external links). This
satisfies Apple's Kids Category requirement that protected actions are not
accidentally accessible to a young child.

## Crash logs and diagnostics

The app does not collect or send crash logs. If your iOS device's
**Settings → Privacy → Analytics & Improvements → Share with App Developers**
is enabled at the OS level, Apple may forward anonymised crash reports to us
through App Store Connect. We use these only to fix crashes. No personal data
is included.

## Third-party services

None. The app has no third-party SDKs of any kind — no analytics, no ads,
no attribution, no crash reporters, no remote-config. Audio uses Apple's
local on-device frameworks (AVFoundation). Voice cues use Apple's local
on-device text-to-speech.

**We do not share, sell, license, or otherwise transfer any personal
information about you or your child to any third party for advertising,
analytics, marketing, or any other purpose.** No information is shared
with any third party because no information is collected in the first
place.

## California residents (CCPA / CPRA)

We do not sell or share personal information for cross-context behavioural
advertising. We collect no personal information from anyone — including
California residents — and therefore have no data subject to a CCPA
deletion or "do not sell" request. If you have questions, email us at the
address above.

## Changes to this policy

If we change anything material we'll update the effective date above and
publish the new version at the same URL. We won't retroactively reduce
privacy — if a future version of the app starts collecting any data, we'll
ask in-app first and update this policy before that ships.

## Contact

Questions or concerns: ckljmc@gmail.com.
