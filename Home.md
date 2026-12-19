# AmsatDroid

Amateur radio satellite pass calculator and companion for Android, by David Johnson, G4DPZ.

AmsatDroid predicts amateur satellite passes for your location, shows a live sky view and ground track, and helps you work a pass with Doppler-corrected frequencies, pass alerts, a compass-oriented sky chart and an aiming aid. It is open source, with no ads, no accounts and no tracking.

## Get the app

- **Google Play:** [get AmsatDroid on Google Play](https://play.google.com/store/apps/details?id=uk.me.g4dpz.amsatdroid), free, for Android 10 or later. To try new versions before they reach everyone, join the [AmsatDroid group](https://groups.google.com/g/amsatdroid) with the Google account you use in the Play Store, then open [the test link](https://play.google.com/apps/testing/uk.me.g4dpz.amsatdroid) in Chrome with the same account and tap **Become a tester**.
- **From source:** build it yourself from the [GitHub repository](https://github.com/g4dpz/AmsatDroidFree). Requires Android 10 or later.

## Features

- **Setup guide** on first start: your location, then a first satellite.
- **Choose your satellites:** pick the ones you use; the satellite list, the overview and the contact planner's "My satellites" search then use only those. Until you choose, the list is just the ISS.
- **Pass prediction** for your location, with a selectable time window, start time and minimum elevation. Each card turns orange with a countdown from your alert lead time before AOS, and green with a countdown to LOS while the satellite is up; finished passes leave the list.
- **My satellites:** the passes of all your chosen satellites in one list, in time order, each card naming its satellite, with geostationary satellites above your horizon (such as QO-100 from Europe) shown as **Always up**. One satellite at a time stays the default.
- **Sky view** of the selected pass, with the live satellite position.
- **Ground-track map** with the satellite footprint and your home marker, updated every second.
- **Doppler-corrected frequencies** from the OscarWatch transponder database: choose a transponder mode and see the downlink to tune and the uplink to transmit, including inverting transponders and FM CTCSS tones.
- **Pass alerts** with a countdown notification and optional spoken announcements.
- **Compass-oriented sky chart** and **Aim mode**, which tells you which way to turn and tilt your device. It works on devices without a gyroscope.
- **All satellites overview:** everything above the horizon now, and what is coming next, across your chosen satellites.
- **Contact planner:** find when a satellite is above the horizon at both your station and another station, with the best moment and the look angles at both ends.
- **Orbital elements from two sources,** OscarWatch and AMSAT, combined so each satellite uses the newest elements, updated every 6, 12 or 24 hours or by hand. Elements are flagged as old after 7 days and not used after 30 days (90 for higher orbits). An **Orbital data diagnostics** screen in Settings compares the sources and can share a report.
- **Home screen widget** showing the next pass for your selected satellite, or across your satellites in **My satellites** mode.
- **Red night mode** to protect your night vision, which can switch automatically in the dark.
- **Phone and tablet layouts**, including a landscape dashboard.

## Setting your location

On a fresh install, a short **Setup guide** asks for your location, then a first satellite. You can skip it and reopen it from the menu, **Setup guide**. To change the location later, open the menu, choose **Settings**, then either type an IARU (Maidenhead) locator or latitude and longitude, or press **Use my location** for an approximate position. Location permission is optional, approximate only, and is only used when you press that button.

## Privacy

AmsatDroid does not send your location or anything that identifies you to the developer or anyone else. See the [[Privacy Policy]].

## Data sources and credits

- **Transponder frequencies:** the [OscarWatch](https://github.com/magicbug/OscarWatch-Tracker) transponder database by Peter Goodhall, MM9SQL, synced from tle.oscarwatch.org.
- **Orbital elements (keps):** [OscarWatch](https://tle.oscarwatch.org/) and [AMSAT](https://www.amsat.org/); earlier versions also used [Celestrak](https://celestrak.org/).
- **Orbit prediction:** the SGP4/SDP4 library in `uk.me.g4dpz.satellite`, covered by a golden regression test so predictions do not drift.

## Help and feedback

- How to use the app: see [[Help]].
- Questions, ideas and news: the [AmsatDroid group](https://groups.google.com/g/amsatdroid).
- Testing the app? Follow the [[Test Script]].
- Report a problem or suggest a feature on the [issue tracker](https://github.com/g4dpz/AmsatDroidFree/issues).
- Contributions are welcome through pull requests.
- Contact: dave@g4dpz.me.uk

## Licence and disclaimer

AmsatDroid is licensed under the GNU General Public License v3.0 or later. The source code is on [GitHub](https://github.com/g4dpz/AmsatDroidFree).

This software is provided "as is" with no explicit or implied warranties in respect of any properties, including, but not limited to, correctness and fitness for purpose.
