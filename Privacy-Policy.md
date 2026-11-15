# AmsatDroid Privacy Policy

Effective date: 15 November 2026

AmsatDroid (package `uk.me.g4dpz.amsatdroid`) is a free, open source amateur radio satellite pass predictor for Android, written by David Johnson, G4DPZ. Source code: https://github.com/g4dpz/AmsatDroidFree

The short version: the app has no accounts, no advertising and no analytics. Test versions can send a crash report if the app crashes, and you can switch that off in Settings. The app does not send your location, or anything that identifies you, to the developer or to anyone else.

## Information the app uses

**Your home location.** The app needs your position to work out when satellites pass overhead. You can type an IARU (Maidenhead) locator or latitude and longitude, or you can ask the app to find your position with the "Use GPS" or "Use network location" buttons. Location permission is optional and is only used when you press one of those buttons, to get a single fix. The result is stored on your device only. Network location is provided by the Android system's location services, which are governed by your device's and Google's terms; the app only receives the resulting coordinates.

**Settings and data on your device.** The app stores your chosen satellite, display and alert settings, downloaded orbital elements ("keps"), the transponder database, and any pass alerts you set, all on your device. Android Auto Backup is switched off for this app, so this data is not copied to your Google account or transferred to a new phone. You will need to set your home location again on a new device.

**Notifications and alarms.** Pass alerts are scheduled and shown on your device. If you turn on spoken alerts, the app uses your device's text-to-speech engine, which is provided and governed by the engine's supplier.

**Sensors.** The compass and Aim mode read your device's motion and magnetic sensors while those screens are open. Sensor readings are not stored or sent anywhere.

## What the app sends over the internet

The app downloads public data. It sends no personal data with these requests.

- **Orbital elements (keps)** from the source you choose in Settings: `amsat.org` or `celestrak.org`. The app fetches them when you ask, and automatically about every 24 hours if you leave automatic updates on.
- **The transponder database** from `tle.oscarwatch.org`, maintained by the OscarWatch project.
- **Crash reports**, only if you have them switched on (see below), to Sentry.

Like any web request, these reveal your device's IP address to the server, and the app identifies itself with a user agent such as `AmsatDroid/2.0.0 (Android 15; amateur radio satellite tracker)`, which shows the app version and Android version. Your location, your settings and any device or advertising identifiers are not included. The operators of those servers have their own privacy policies.

## Crash reports
When the app crashes or stops responding, it can send a report to Sentry (sentry.io, hosted in the EU) so the developer can find and fix the fault. The report contains the error and its stack trace, the app version, the Android version, the device model, and the time. The app does not add your location, locator, callsign, name, email address, or any account or advertising identifier to the report. It removes the user, the device's own name and its install identifier before sending, and it sends no screenshots, usage data or session data. The error message itself comes from the app's code, and the app does not put personal details into it. Like any web request, it reveals your device's IP address to Sentry's server.
Internal and closed test versions send crash reports unless you switch them off. In the production version the switch is off until you turn it on. The switch is in Settings, under Privacy, "Send anonymous crash reports", and it only appears in versions that can send reports. Sentry processes the reports under its own privacy policy.
## What the app does not do

- No accounts or sign-in.
- No advertising and no tracking.
- No analytics or usage tracking.
- No crash reports unless the switch in Settings is on (it is on by default in test versions only).
- No sale or sharing of data with third parties.

The app includes no analytics code. If you have chosen to share usage and diagnostic data with Google, Google Play may give the developer anonymous crash and performance statistics for the app.

## Beta testers

If you volunteer as a tester, I ask for the email address of your Google account so Google Play can invite you to the test. I use it only for that, keep it in the Play Console tester list, and delete it when the test ends. I do not share it. Google handles your account and Play data under its own privacy policy.

## Your choices

You can deny or withdraw location permission in Android Settings and enter your location by hand. You can delete everything the app stores by clearing its data or uninstalling it.

## Children

The app is a general utility for amateur radio operators and is not directed at children. It collects no personal information from anyone.

## Changes

If this policy changes, the new version will be published on this page with a new effective date.

## Contact

David Johnson, G4DPZ: dave@g4dpz.me.uk
