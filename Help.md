How to use AmsatDroid, written for version 2.7.0. The menu is the three dots at the top right of the main screen.

## Getting started

The first time you open the app, a short **Setup guide** asks for two things:

1. **Your location.** Passes are worked out for where you are. Type your IARU (Maidenhead) locator, such as IO91wm, or your latitude and longitude, or press **Use my location**.
2. **A first satellite.** Choose the satellite whose passes you want to see. You can change it at any time on the main screen.

Press **Done** to finish, or **Skip** to do it later. You can open the guide again from the menu, **Setup guide**.

Until your location is set, the app shows a message with a **Set up** button instead of passes, because passes for the wrong place would be misleading.

## Your home location

Menu, **Settings**, under **Home location**. Enter one of:

- an IARU locator: the latitude and longitude fill in for you;
- a latitude (-90 to 90) and longitude (-180 to 180) in degrees, east and north positive: the locator fills in for you;
- an approximate position from the device, with **Use my location** (a few kilometres, found once when you press it; it needs a network connection on Android 10 and 11). The app asks only for approximate location, never precise. If no position comes back, type your locator.

A locator is two letters (A to R), two digits, then two letters (A to X), for example IO91wm; two more digits may follow. As you type, the app points out the first character that cannot be right, for example a zero where the letter O belongs (`I091wm` instead of `IO91wm`), so you can correct it before you leave the field. A locator that is only half typed is not an error.

Location permission is optional. It is only used when you press one of those buttons, and your location stays on the device. If you deny it, you can still type a locator.

## Choosing your satellites

Until you choose, the app offers only the ISS, and the main screen says **Only the ISS is offered. Choose your favourite satellites.** Press **Choose satellites**, or **Not now** to hide the message; you can still choose later.

Open **Choose satellites** from Settings, or from the last entry of the Satellite list (**Choose satellites…**). Tick the satellites you use. Search by name or catalogue number; **Select all** and **Clear all** act on the satellites the search shows. Press **Done** to save, or the back arrow to leave without changes.

Your list is used by the Satellite list on the main screen, by **My satellites**, by **All satellites** and by the Contact planner's **My satellites** search. The satellite you have selected always stays in the Satellite list. A satellite in your list that is not in the current elements is shown under **Not in the current elements**, where you can remove it; it stays in your list in case its elements return.

## Passes

On the main screen:

1. Choose **One satellite** (the default) or **My satellites** at the top of the screen:
   - In **One satellite** mode, choose a **Satellite** (only your chosen satellites are offered; see above).
   - In **My satellites** mode, the list combines the passes of all your chosen satellites in time order, each card naming its satellite. Geostationary satellites above your horizon (such as QO-100 from Europe, Africa and the Middle East) appear under **Always up**.
2. Choose how far ahead to look in **Calculate passes for the next**: the next pass only, or 6, 12 or 24 hours.
3. Choose a **Minimum elevation** (0, 10, 20 or 30 degrees) to hide low passes. With a minimum set and **Next pass only**, the app looks up to 24 hours ahead for the next pass that reaches it. All satellites uses the same setting.
4. Passes start from now. To look ahead, press **Change start time** and pick a date and time; **Use current time** goes back to now.
5. Press **Calculate pass**.

Below **Calculate pass**, a line names the selected satellite, the source of its elements (**OscarWatch** or **AMSAT**) and their epoch (or summarises the result in **My satellites** mode).

Each pass card shows the date, start time, duration, the azimuth where the satellite rises (AOS) and sets (LOS), and the maximum elevation. Cards are grey until your **Alert lead time** before AOS, turn orange with an **AOS in** countdown as the pass approaches, and turn green with an **LOS in** countdown while the satellite is up; finished passes leave the list. (The same pass colours appear in **All satellites** and the **Contact planner**.) Tap a pass to open its sky view. On a phone, **Sky view** opens the sky chart and frequencies of the selected satellite even when it has no pass, for example QO-100; on a tablet the sky view is already beside the list.

## Sky view

The sky chart is a view of the sky from your location: the centre is straight up, the edge is the horizon, and north is at the top. It shows the track of the selected pass from AOS to LOS, and the satellite's live position.

- **Compass** turns the chart to match the way you are facing. If asked, move the device in a figure of eight to calibrate the compass.
- **Aim** tells you which way to turn and how far to raise or lower the device to point at the satellite, then shows **On target**. In Settings, **Aiming points along** sets whether you point with the top edge or the back of the device. Keep the device away from magnets and metal, including your radio: they disturb the compass. Aim needs a compass; a gyroscope is not required.

Below the chart are the satellite's position (elevation, azimuth, latitude, longitude and range) and its frequencies.

## Frequencies (Doppler)

For satellites in the OscarWatch transponder database, the **Frequencies (Doppler)** card shows, for the chosen **Transponder mode**:

- **Downlink (receive):** the nominal frequency and the **Tune** frequency, corrected for Doppler shift.
- **Uplink (transmit):** the **Transmit** frequency, corrected the other way.
- The uplink CTCSS tone for FM satellites that need one.

With an inverting transponder, the passband is reversed: moving your uplink higher moves your signal lower in the downlink. When the satellite is below the horizon, the card shows the values it would need now.

## Map view

Menu, **Map view**, shows the satellite's ground track (yellow), its footprint, the area from which it can be seen (red), your home and the satellite itself, with their positions below the map. On large tablets held sideways, the map is on the main screen instead and Map view is not in the menu. In Settings, under **Display**, **Centre the map on my location** puts your home longitude in the middle of the map and wraps the picture round, which suits stations far from Europe (Australia, New Zealand, the Pacific). It is off by default and needs your home location to be set.

## All satellites

Menu, **All satellites**, looks across your chosen satellites (the line under the controls says how many, with **Change** to edit the list): **Up now** shows what is above your horizon, with its azimuth and elevation and the time to LOS, and below it the passes coming up. Choose the time window and the **Minimum elevation**, and press **Calculate again** to refresh.

## Contact planner

Menu, **Contact planner**, finds when two stations can both use a satellite. It is for planning only: it has no alerts and no Doppler figures. Use the sky screen or your tracking software at the time of the contact.

1. Under **Stations**, choose **Add station** and enter a name and a locator (4, 6 or 8 characters) or latitude and longitude. You can save up to 10 stations. Your own station is your home location.
2. Choose the other station, and the **Minimum elevation** that both stations must reach (0 to 30 degrees).
3. Choose the **Time window** (12, 24 or 48 hours) and whether to search the **Selected satellite** or **My satellites**, your chosen satellites.
4. The **Mutual windows** list shows each window with its start, end, length and best moment. A window of less than a minute may be missed.
5. Tap a window to see the total path at the best moment, then each station's azimuth, elevation and range, and a timeline through the window. Tap it again to hide the detail.

The best moment is when the lower of the two elevations is highest.

## Pass alerts

Long-press a pass, on the main screen or in All satellites, to set an alert, and long-press it again to clear it. Allow notifications when asked. If Android asks, allow exact alarms too, or alerts may be a few minutes late.

In Settings, under **Pass alerts**:

- **Alert lead time** sets how many minutes before AOS the alert comes. It counts down to AOS, then, once the satellite is up, to LOS. Tap it to open the sky view.
- **Speak pass alerts** reads the alert aloud with your device's text-to-speech.

## Keps (orbital elements)

Pass predictions need up-to-date orbital elements (keps). Tap **Update keps** in the menu to download fresh elements immediately.

In Settings, under **Orbital elements (keps)**:

- **Orbital element sources:** **OscarWatch (tle.oscarwatch.org)** and **AMSAT.org JSON GP** are both ticked by default and combined on the device so each satellite uses the best available elements. You can untick either source, though at least one must remain enabled.
- **Automatic update interval:** **Every 6 hours**, **Every 12 hours**, **Every 24 hours** (the default), or **Manual updates only**.
- **Aggregation strategy:** **Newest valid orbital epoch** (the default, picking the freshest elements for each satellite) or **Preferred provider with fallback** (where you can set the **Provider priority order**).
- **Orbital data diagnostics:** compares the enabled sources, showing valid, rejected and selected counts, last update status, discrepancies, and a **Share report** button (the report holds only public orbital element details and no location or personal data).

Elements are flagged as old after 7 days, and expired elements are not used after 30 days (90 days for higher orbits).

## Home screen widget

Add the AmsatDroid widget from your launcher's widget list. It shows the next pass of your selected satellite — or, when **My satellites** is chosen, the next pass across your chosen satellites — with AOS time, time to go, maximum elevation and the AOS and LOS azimuths.

## Display

In Settings, under **Display**:

- **Theme:** system default, light, dark or **Red night**, which keeps everything in dim red to protect your night vision.
- **Switch to red night mode automatically in the dark** uses the light sensor.
- **Keep the screen on while tracking.**
- **App language.**

## Background activity

Some devices, including Samsung phones and tablets, restrict apps running in the background. That can delay automatic keps updates and pass alerts. If that happens, press **Open app settings** in Settings, under **Background activity**, and set the app's battery use to **Unrestricted**.

## Problems and questions

- Passes look wrong: check your home location in Settings, and download fresh keps.
- No satellites in the list: tap **Update keps** in the menu.
- The satellite you want is missing: check that both **OscarWatch** and **AMSAT.org JSON GP** are ticked in Settings under **Orbital elements (keps)**, tap **Update keps**, and check **Orbital data diagnostics** to see whether the satellite is in either feed or has expired elements.
- Report a problem or suggest a feature on the [issue tracker](https://github.com/g4dpz/AmsatDroidFree/issues), or ask in the [AmsatDroid group](https://groups.google.com/g/amsatdroid). Please include your device, Android version and the app version (menu, **About**), but not your exact home coordinates.
- Contact: dave@g4dpz.me.uk

See also the [[Home]] page and the [[Privacy Policy]].

73, Dave G4DPZ
