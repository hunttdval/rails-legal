---
title: Rails Privacy Policy
permalink: /
---

# Rails Privacy Policy

**Effective date:** 30 December 2026

Rails ("Rails", "we", "us") is a road-safety navigation app for Android phones and
Android Auto. Rails is developed by Allan Mutai, an independent developer based in
Kenya, who is the data controller for the personal data described below.

Contact: **[hunttdval@gmail.com](mailto:hunttdval@gmail.com)**

This policy explains what data Rails collects, why, who it is shared with, how long
it is kept, and the choices you have.

## Summary

- Rails uses your **precise location** only while you are using the app or while
  navigation / Safe Driving alerts are running as a visible foreground service. Rails does
  **not** request background ("all the time") location access.
- **Hazard reports you submit are public** so that other drivers can be warned.
- Your **saved routes and recorded trips are private** to your account.
- Hazard **photos stay on your device** and are not uploaded.
- Rails shows **no ads**, contains **no advertising or analytics SDKs**, and we
  **do not sell** your data.
- You can **delete your account** in the app at any time (Profile → Delete account).
  See [Delete your Rails account](./delete-account/).

## Data we collect and why

### 1. Account information

| Data | Source | Purpose |
| --- | --- | --- |
| Email address and password | You, when signing up with email | Create and secure your account. Passwords are stored only as salted hashes by our authentication provider. |
| Name, email address and profile picture link | Your Google account, if you choose "Sign in with Google" | Create your account and show your name/picture in the app. |
| Display name and profile photo (optional) | You, in the Profile screen | Personalise your profile. |

Profile photos are stored in our cloud storage under a hard-to-guess link. Anyone who
has that exact link can view the photo, but other users cannot list, change or delete
your files.

### 2. Location

Rails needs **precise location** to work. It is used to:

- show your position on the phone and car map and follow you while driving;
- calculate routes and give turn-by-turn and voice guidance;
- warn you about road hazards ahead of you (Safe Driving alerts);
- attach a location to a hazard you report;
- record a trip/route, if you choose to record one.

Location is collected **while the app is in use**. When navigation or Safe Driving
alerts are active, Rails runs a location foreground service that Android always shows to
you (as a "Safe Driving Active" notification and/or in the Active apps list), so
location updates continue while the screen is off or you are using Android Auto.
Stopping navigation/alerts stops this service.

Most location processing (alert distance checks, route progress) happens **on your
device**. Your location leaves the device only in these cases:

- **Nearby hazards:** your current coordinates are sent to our backend to fetch hazards
  around you. They are used for the lookup and are not stored with your account.
- **Directions and search:** origin, destination and your approximate current position
  are sent to Mapbox (directions, place search, map tiles) and to Google Places (place
  search results near you).
- **Hazard reports and saved routes:** when you report a hazard or save/sync a recorded
  route, those coordinates are stored on our backend (see below).

### 3. Hazard reports (public)

When you report a hazard we store: type, title, description, severity, location,
direction of travel/heading, alert radius, tags, the time it was reported/updated and
your account identifier (a random ID, not your name or email).

**Hazard reports are public.** They are shown to all Rails users and can be read
through our public API so that drivers can be warned. Do not include personal
information in hazard titles or descriptions.

You can edit or delete hazards you reported from within the app. Deleted hazards are
hidden from everyone immediately.

Photos you attach to a hazard are **kept only on your device** and are never uploaded.

### 4. Routes and trips (private)

If you save or record routes, we store the route details and the recorded GPS points
(latitude, longitude, accuracy, altitude and time). Routes are **private** to your
account and protected by access rules so that other users cannot see them.

### 5. Crash reports and diagnostics

To find and fix crashes we use **Sentry**. When the app crashes or encounters an error
it sends a report containing technical information such as the device model, Android
version, app version, the error and stack trace, and the screens visited shortly before
the error. A small sample (about 10%) of app sessions also sends performance timing
data. We do not attach your name, email address or screenshots to these reports.

### 6. Data stored only on your device

Your settings and preferences (theme, drive mode, voice and alert settings), alert
history, downloaded offline maps, unsynced changes and hazard photos are stored locally
on your device. Voice prompts use your device's built-in text-to-speech engine.

### 7. Android Auto

When you use Rails on a car display, the car screen shows the same information as the
phone app (map, route, guidance and hazard alerts) and lets you report a hazard. Rails
does not collect data from your vehicle.

## Device permissions

| Permission | Why Rails uses it |
| --- | --- |
| Precise & approximate location | Map position, navigation and hazard alerts (see above). |
| Foreground service (location) | Keep navigation and hazard alerts running while driving, with a visible notification. |
| Android Auto (navigation templates, car surface) | Show the map, guidance and alerts on a compatible car display. |
| Internet, network & Wi-Fi state | Connect to our services and sync when you are back online. |
| Keep awake (wake lock) | Keep location updates running while navigating. |
| Biometric (declared by Google's sign-in library) | Rails does not use or collect biometric data. |

Rails does not request camera or storage permissions. Hazard photos are taken with your
device's camera app and profile photos are chosen with the Android photo picker, only
when you choose to.

## Who we share data with

We do not sell or rent personal data and we do not share it for advertising. We use the
following service providers to run Rails, each under its own privacy terms:

| Provider | What it does for Rails | Data involved |
| --- | --- | --- |
| [Supabase](https://supabase.com/privacy) | Account sign-in, database and file storage (hosted in the EU, Ireland) | Account, profile, hazard reports, routes, nearby-hazard lookups |
| [Mapbox](https://www.mapbox.com/legal/privacy) | Maps, offline maps, directions and place search | Coordinates, search text, device/usage data collected by the Mapbox SDK |
| [Google](https://policies.google.com/privacy) | Sign in with Google; Google Places search | Google account sign-in; search text and approximate location |
| [Sentry](https://sentry.io/privacy/) | Crash and performance reporting | Technical diagnostics described above |

Some providers process data outside Kenya, including in the European Union and the
United States. We rely on these providers' contractual and security safeguards for such
transfers.

**Mapbox telemetry:** the Mapbox map component sends de-identified location and usage
data to Mapbox to improve its maps. You can opt out at any time by tapping the
**(i)** attribution button on the map and choosing **Telemetry Settings**.

We may also disclose information if required by law or to protect the safety of users
and the public.

## How long we keep data

| Data | Retention |
| --- | --- |
| Account and profile (including profile photo) | Until you delete your account. |
| Saved routes and recorded trips | Until you delete them or delete your account. |
| Hazard reports | Kept to keep roads safe for other drivers. When you delete your account, your hazard reports are **anonymised** (the link to your account is permanently removed). You can delete individual reports in the app before deleting your account. |
| Crash reports (Sentry) | Up to 90 days. |
| Backups | Deleted data may remain in encrypted backups for a limited period before being overwritten automatically. |
| Data on your device | Until you delete it, delete your account, sign out and clear app data, or uninstall the app. |

## Security

Data is encrypted in transit (HTTPS/TLS). Database access is protected by
authentication and row-level access rules so that users can only change their own data
and only see their own private routes. No method of transmission or storage is 100%
secure, but we work to protect your information.

## Your rights and choices

Under the Kenya Data Protection Act, 2019 (and, where applicable, other data protection
laws such as the GDPR) you have the right to:

- be informed about how your data is used;
- access the personal data we hold about you;
- correct inaccurate data (you can edit your profile in the app);
- object to processing and withdraw consent (for example, by revoking location
  permission in Android settings, which will stop navigation and alerts);
- have your data deleted (see [Delete your Rails account](./delete-account/));
- data portability.

To exercise these rights, email **[hunttdval@gmail.com](mailto:hunttdval@gmail.com)** from
the email address linked to your Rails account. We will respond within 30 days.

If you are not satisfied with our response you may complain to the
[Office of the Data Protection Commissioner (Kenya)](https://www.odpc.go.ke/) or your
local data protection authority.

## Children

Rails is a driving app intended for adults. It is not directed to children under 18 and
we do not knowingly collect personal data from children. If you believe a child has
given us personal data, contact us and we will delete it.

## Changes to this policy

We may update this policy from time to time. The effective date at the top shows when it
was last changed. For material changes we will notify you in the app or on the Google
Play listing.

## Contact

Allan Mutai (Rails)<br>
Kenya<br>
[hunttdval@gmail.com](mailto:hunttdval@gmail.com)
