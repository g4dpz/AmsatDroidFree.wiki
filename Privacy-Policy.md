# AmsatDroid Privacy Policy

Effective date: 19 December 2026

AmsatDroid (package `uk.me.g4dpz.amsatdroid`) is a free, open source amateur radio satellite pass predictor for Android, written by David Johnson, G4DPZ. Source code: https://github.com/g4dpz/AmsatDroidFree

The short version: the app has no accounts, no advertising, no analytics and no crash reporting. It does not send your location, or anything that identifies you, to the developer or to anyone else.

## Information the app uses

**Your home location.** The app needs your position to work out when satellites pass overhead. You can type an IARU (Maidenhead) locator or latitude and longitude, or you can press **Use my location** to have the app ask the device for its approximate position. From version 2.7.0 the app asks only for approximate location, never precise location; the position Android gives it is good to a few kilometres. Location permission is optional and is only used when you press that button, to get a single position; nothing runs in the background. The result is stored on your device only. A location you type, or one saved by an earlier version, is used as entered. The position is provided by the Android system's location services, which are governed by your device's and Google's terms; the app only receives the resulting coordinates. Versions before 2.7.0 had separate "Use GPS" and "Use network location" buttons, and "Use GPS" asked for precise location.

**Settings and data on your device.** The app stores your chosen satellites, display and alert settings, downloaded orbital elements ("keps"), the transponder database, and any pass alerts you set, all on your device. Android Auto Backup is switched off for this app, so this data is not copied to your Google account or transferred to a new phone. You will need to set your home location again on a new device.

**Notifications and alarms.** Pass alerts are scheduled and shown on your device. If you turn on spoken alerts, the app uses your device's text-to-speech engine, which is provided and governed by the engine's supplier.

**Sensors.** The compass and Aim mode read your device's motion and magnetic sensors while those screens are open. Sensor readings are not stored or sent anywhere.

## What the app sends over the internet

The app downloads public data. It sends no personal data with these requests.

- **Orbital elements (keps)**. From version 2.6.0, by default from two sources that the app combines, using the newest elements for each satellite: OscarWatch (`tle.oscarwatch.org`) and AMSAT (`newark192.amsat.org`). You can switch either one off in Settings. The app fetches elements when you ask (menu, Update keps), and automatically every 6, 12 or 24 hours as you choose in Settings (24 hours unless you change it), or never if you choose to update by hand. It may send the server the date or tag of its stored copy, so an unchanged list is not downloaded again. Versions before 2.6.0 fetch from the one source chosen in Settings, `amsat.org` or `celestrak.org`, about every 24 hours if automatic updates are on.
- **The transponder database** from `tle.oscarwatch.org`, maintained by the OscarWatch project.

Like any web request, these reveal your device's IP address to the server, and the app identifies itself with a user agent such as `AmsatDroid/2.0.0 (Android 15; amateur radio satellite tracker)`, which shows the app version and Android version. Your location, your settings and any device or advertising identifiers are not included. The operators of those servers have their own privacy policies.

## Reports you choose to share

Settings has an Orbital data diagnostics screen, which compares the elements from each source. You can share a report from it, through Android's share menu, to an app and recipient you choose. Nothing is sent unless you do. The report holds only public orbital element details, counts from each source, which sources are switched on and the app version; it does not include your location, locator, callsign or any device identifier.

## What the app does not do

- No accounts or sign-in.
- No advertising and no tracking.
- No analytics or crash-reporting services.
- No sale or sharing of data with third parties.

The app itself includes no analytics or crash-reporting code. If you have chosen to share usage and diagnostic data with Google, Google Play may give the developer anonymous crash and performance statistics for the app.

## Beta testers

To join the test, you either send me the email address of your Google account, or join the AmsatDroid Google Group (https://groups.google.com/g/amsatdroid) with that account. Either way, Google Play uses the address to let you into the test. Only I can see the group's member list. I use the addresses only for the test, I do not share them, and I delete my copy when the test ends; you can leave the group at any time. The group is run by Google under its own privacy policy, and Google handles your account and Play data under that policy too. Messages posted in the group can be read by anyone on the web, so please do not post your exact location or other personal details there.

## Your choices

You can deny or withdraw location permission in Android Settings and enter your location by hand. You can delete everything the app stores by clearing its data or uninstalling it.

## Children

The app is a general utility for amateur radio operators and is not directed at children. It collects no personal information from anyone.

## Changes

If this policy changes, the new version will be published on this page with a new effective date.

## Contact

David Johnson, G4DPZ: dave@g4dpz.me.uk
