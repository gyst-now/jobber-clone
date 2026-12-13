# Research: what signals the Job guess can use

Ticket: `issues/03-job-guess-signals.md`. Checked 2026-12-13. Facts below come from developer.android.com, the Google Play services reference, the Google Play policy help center, and the vendors' own help pages. Page "last updated" dates are the ones the pages showed when read.

## Framing

A Capture is always taken by an Operator who has the app open: the camera, a note, or the record button. So the Job guess can be worked out **at capture time, while the app is in the foreground**. Android counts that as *foreground* location use, which is the cheap and lightly restricted kind. Most of the battery and background limits below only matter if we also want to know a Job **before** the app is opened, for example a "you've arrived at Smith kitchen" prompt.

## 1. Location (fused location provider)

**One fresh fix at capture time.** `FusedLocationProviderClient.getCurrentLocation()` "gets a fresher, more accurate location more consistently" than `getLastLocation()` and is "the recommended way to get a fresh location when possible". `getLastLocation()` is quicker and cheaper but may be stale or null, for example after location was turned off. Google also warns against running `requestLocationUpdates()` yourself just to get a single fix.
Source: https://developer.android.com/develop/sensors-and-location/location/retrieve-current (updated 2026-12-04)

**`CurrentLocationRequest.Builder` defaults** (Play services reference):
- `setPriority`: default `PRIORITY_BALANCED_POWER_ACCURACY`
- `setMaxUpdateAgeMillis`: default 10 s. A cached fix younger than this is returned with no new computation.
- `setDurationMillis`: default unbounded, capped internally at about 30 s. Returns null if no fix arrives in time.
- `setGranularity`: default is the permission level (fine or coarse).
Source: https://developers.google.com/android/reference/com/google/android/gms/location/CurrentLocationRequest.Builder

**Priority vs power** (https://developer.android.com/develop/sensors-and-location/location/battery, updated 2026-11-02):
- `PRIORITY_HIGH_ACCURACY`: uses GPS, Wi-Fi, cell and sensors. "May cause significant battery drain". The page reserves it for foreground use.
- `PRIORITY_BALANCED_POWER_ACCURACY`: "very rarely uses GPS". Usually Wi-Fi plus cell.
- `PRIORITY_LOW_POWER`: mostly cell. "Coarse (city-level) accuracy".
- `PRIORITY_PASSIVE`: only reuses fixes that other apps computed.

**Accuracy you can expect**
- Precise permission: "usually within about 50 meters (160 feet), sometimes within a few meters". Approximate permission: about 3 km². Source: https://developer.android.com/develop/sensors-and-location/location/permissions (updated 2026-12-04)
- From the geofencing page: Wi-Fi fixes are usually 20–50 m and indoor fixes can be about 5 m. "In rural areas without Wi-Fi, accuracy can be hundreds of meters to several kilometers" when no GPS is used. Source: https://developer.android.com/develop/sensors-and-location/location/geofencing (updated 2026-12-04)
- `Location.getAccuracy()` is the radius around the fix with **68% confidence**: "there is a 68% chance that the true location of the device is within" it. Source: https://developer.android.com/reference/android/location/Location#getAccuracy()
- In Android 17, approximate location changes from a fixed 2 km grid to an area sized by local population density. Low-density areas get *larger* areas, so approximate location is close to useless for telling rural Jobs apart. Source: https://developer.android.com/blog/posts/redefining-location-privacy-new-tools-and-improvements-for-android-17 (2026-03-26)

**What this means for the Job guess:** rural job sites often have no known Wi-Fi, so the network-only modes can be off by hundreds of metres to kilometres there. A capture-time request should use `PRIORITY_HIGH_ACCURACY` so it gets GPS outdoors. It runs for a few seconds only, so the battery cost is small. The guess should also weigh the reported `accuracy` radius against how far apart the Company's nearby Jobs are, rather than just picking the nearest Job. Precise (`ACCESS_FINE_LOCATION`) permission is effectively required.

## 2. Geofencing

From https://developer.android.com/develop/sensors-and-location/location/geofencing (updated 2026-12-04):
- Limit: **100 geofences per app per device user**.
- Recommended minimum radius is **100–150 m**. Use a larger radius in rural areas with no Wi-Fi.
- Latency: alerts usually arrive in under 2 minutes. Under the background limits the average is 2–3 minutes, and up to about 6 minutes if the device has been stationary for a long time.
- Most devices trigger geofences from network location only. With Wi-Fi off, "alerts may never arrive".
- Geofences are lost on reboot, reinstall and similar events, so the app must register them again.
- The Geofencing API needs `ACCESS_FINE_LOCATION` **plus `ACCESS_BACKGROUND_LOCATION`** (API 29+).
- `GEOFENCE_TRANSITION_DWELL` with `setLoiteringDelay` reduces false alerts from people passing through.

Battery: geofencing is "optimized for battery performance". Google recommends a notification responsiveness of 5 minutes or more. Source: battery page above.

**What this means:** a 100–150 m fence can't separate two Jobs on neighbouring lots, and it arrives minutes late. Geofencing could support an arrival prompt or a warm-up of the guess. It is a poor way to make the guess itself, and it brings in the background-location permission (section 4).

## 3. Wi-Fi and cell hints

- Wi-Fi scan throttling, Android 9 and later: a foreground app can scan 4 times per 2 minutes. *All background apps combined* get 1 scan per 30 minutes.
- On Android 10+, reading scan results needs `ACCESS_FINE_LOCATION`, `ACCESS_WIFI_STATE` and Location turned on.
Source: https://developer.android.com/develop/connectivity/wifi/wifi-scan (updated 2026-12-04)

The fused provider already blends Wi-Fi and cell data into its fixes (battery page). Reading them ourselves gives nothing extra for locating a site. The one possible extra signal is "this phone has seen this BSSID at this Job before", which could help indoors at a repeat site. It costs the same fine-location permission and adds privacy weight. **Not worth it for the MVP.** I did not check the cell-ID APIs separately. They would add nothing beyond what fused location already uses.

## 4. Background execution and permission limits

- On Android 8.0+, a backgrounded app "can receive location updates only a few times each hour". Source: https://developer.android.com/develop/sensors-and-location/location/background (updated 2026-11-02)
- Foreground use means an activity is visible **or** a foreground service is running. Using the Geofencing API, or sharing location constantly, counts as background use. Source: permissions page above.
- Background location (Android 11+): the system dialog has no "Allow all the time" option. The user has to turn it on in a Settings page. Users who decline must still be able to use the app. Source: https://developer.android.com/develop/sensors-and-location/location/permissions/background (updated 2026-12-04)
- A `location` foreground service can't be **started** from the background without `ACCESS_BACKGROUND_LOCATION`. It also needs `FOREGROUND_SERVICE_LOCATION`. Source: https://developer.android.com/develop/background-work/services/fgs/service-types (updated 2026-12-10)
- Google Play policy restricts background location to apps whose core features need it. Foreground-service location is only allowed when it continues a direct, user-initiated action and stops right after. **From 2027-01-27**, apps targeting Android 17 (API 37) that only need precise location for one-time, user-initiated actions must use the system **location button** and declare `onlyForLocationButton`. Sources: https://developer.android.com/develop/sensors-and-location/location/permissions and https://support.google.com/googleplay/android-developer/answer/16909972
- Location button: `androidx.core:core-locationbutton` (1.0.0-alpha01, experimental) gives "momentary, session-based precise location access". On Android 16 and lower it falls back to the normal permission prompt. Source: https://developer.android.com/guide/topics/permissions/private-alternatives/location-button (updated 2026-09-08)
- Android 17 also shows a persistent indicator whenever a non-system app is using location (blog post above).

**What this means:** a fix taken at capture time sits well inside the light path: foreground permission only, no background permission, no Play declaration. Note that a camera-first app whose *only* location use is per-capture looks exactly like the "one-time, user-initiated" case. If the app targets API 37, it may have to use the location button, which is a Compose UI element the Operator taps, rather than a silent fix when the shutter is pressed. Before choosing the target SDK, check whether pressing the shutter counts as the user-initiated action. This is an open question, and the policy text doesn't settle it. If the app is distributed by sideload or MDM rather than through Play, the Play policy doesn't apply, but the OS behaviour still does. The location button is a policy requirement, not an OS rule.

## 5. Time of day and schedule

Android adds no restrictions here. The clock is free. Time only helps when the Job source holds scheduled dates or an assignment to the Operator: "Jobs assigned to this Operator today" cuts the candidates to a handful. Jobber uses the same narrowing (section 6). Whether the Job source carries schedule and assignment data is a Job source / CRM-adapter question, not an Android one.

## 6. How comparable apps pick the job

- **CompanyCam** ("projects" ≈ Jobs): the Operator picks the project. The home screen shows a **"nearby" section** built from "nearby jobs based on your location, recently visited projects, and anything you've starred". The guide says "project and photo data are based on location". Projects get an address or a dropped GPS pin. I found no claim of fully automatic filing. Sources: https://companycam.com/user-guides/crew-members ; https://help.companycam.com/en/articles/6828351-create-a-project-without-a-street-address ; https://help.companycam.com/en/articles/6828345-how-to-use-the-project-map
- **Jobber** Location Timers: geofences around client properties. Triggers within "200 meters (or 656 feet)". Exit updates lag up to 3 minutes. Only works for the Operator **assigned** to the visit. If several visits share a location, it falls back to a reminder that the user picks from. On Android it needs "Allow all the time", physical-activity access and battery set to Unrestricted. It needs a data connection; offline, timers don't start automatically. Source: https://help.getjobber.com/en/articles/location-timers-in-the-jobber-app/

The common pattern is location plus assignment/schedule to *shortlist* or *suggest*, with the user confirming. That matches our banner-and-one-tap design. Neither vendor documents a capture-time auto-file that skips confirmation.

## Answer

The Job guess should be made at capture time, while the app is in the foreground. Inputs: one `getCurrentLocation(PRIORITY_HIGH_ACCURACY)` fix with precise permission (usually within about 50 m with GPS, but hundreds of metres to kilometres on network-only fixes in rural areas), ranked against Job coordinates using the fix's 68% accuracy radius, and narrowed by the Operator's assigned or scheduled Jobs for today when the Job source has them. Fall back to "most recent Job" when there's no fix. This costs a few seconds of GPS per Capture and needs no background location, so most of Android's background limits and Play's background-location review don't apply. Geofencing (100–150 m minimum radius, 2–6 min latency, needs "Allow all the time", 100-fence cap) and raw Wi-Fi/cell scans add little over fused location and bring heavy permission and battery costs. Leave them out of the MVP, or keep geofencing for an optional later "arrived at Job" prompt. Comparable apps work the same way: CompanyCam shows a location-based "nearby" project list, and Jobber geofences assigned visits at about 200 m and asks the user when several visits share a site. In both, a person confirms the job, as our banner does. Open risk: from 2027-01-27, Play may require the Android 17 location button for one-time location use (when the app targets API 37). Check this against the capture flow before picking a target SDK.
