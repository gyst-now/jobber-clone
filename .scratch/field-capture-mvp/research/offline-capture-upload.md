# Research: offline capture and upload

Ticket: `issues/06-offline-capture-upload.md`
Checked: 2026-12-13. Sources are first-party docs, specs or browser-compat data. Each line below names its source; "updated" dates are the dates the page itself shows.

## Question

How can an Android app keep Captures safe and upload them reliably from poor or no coverage (WorkManager, resumable uploads such as tus, being offline for days, storage limits)? What can a PWA do here on Android and on iOS (Background Sync, Periodic Background Sync, Background Fetch, behaviour when closed)?

## 1. Native Android: background upload

### WorkManager (the default tool)

- Work persists across app restarts and reboots: "Scheduled work is stored in an internally managed SQLite database and WorkManager takes care of ensuring that this work persists and is rescheduled across device reboots." It follows Doze and other power-saving rules. [Task scheduling, updated 2026-12-07](https://developer.android.com/develop/background-work/background-tasks/persistent)
- Constraints include network type (e.g. `UNMETERED`), battery not low, storage not low, charging and device idle. [Define work requests, updated 2026-12-10](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)
- Retry: return `Result.retry()`. The default backoff is `EXPONENTIAL` starting at 30 s, and the minimum is 10 s (`MIN_BACKOFF_MILLIS`). `LINEAR` is the other option. (same page)
- Expedited work runs right away but draws on a per-app execution quota. When the quota runs out, `OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST` turns it into normal work. (same page)
- Long-running workers (over 10 minutes) call `setForeground()` and show a notification. Apps targeting Android 14+ "must specify a foreground service type for all long-running workers". [Long-running workers, updated 2026-12-07](https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running)
- On Android 15+, `dataSync` foreground services are limited to 6 hours in any 24-hour period. After that, `onTimeout()` is called and the app must stop the service. Starting another one throws `ForegroundServiceStartNotAllowedException` until the user brings the app to the foreground, which resets the timer. [FGS timeouts, updated 2026-12-09](https://developer.android.com/develop/background-work/services/fgs/timeout)
- Android's own guidance names WorkManager for "downloading or uploading media on the network" and other background-started work under about 10 minutes. [Data transfer options, updated 2026-02-26](https://developer.android.com/develop/background-work/background-tasks/data-transfer-options)

### User-initiated data transfer (UIDT) jobs, Android 14+

- These are `JobScheduler` jobs with `setUserInitiated(true)` and the `RUN_USER_INITIATED_JOBS` permission. They "must be scheduled while the application is visible to the user", need a notification, start immediately, and can run for a long time "as system conditions allow". App Standby Bucket quotas don't apply to them. They accept network, storage-not-low, persisted and exponential-backoff settings. [UIDT, updated 2026-12-04](https://developer.android.com/develop/background-work/background-tasks/uidt)
- "There is currently no Jetpack library that supports UIDT jobs." For older Android versions the fallback is WorkManager's foreground-service mode. (same page)
- Fit for this app: it suits an Operator tapping "upload now" on a large batch. A Capture taken offline that goes out later on its own is background work, so WorkManager is the better fit for that.

### Standby buckets (risk only if the app sits unused)

- On Android 13+, an app with no user interaction for 8 days can be placed in the **restricted** bucket. There, jobs run "once per day in a 10-minute batched session", and fewer expedited jobs are allowed. Restrictions loosen when the device is charging, idle and on an unmetered network. [App Standby Buckets, updated 2026-12-04](https://developer.android.com/topic/performance/appstandby)
- An Operator who opens the app daily stays in active or working-set buckets. The risk is a phone that sits untouched for over a week with Captures still queued.

## 2. Resumable uploads

### tus 1.0

- Core protocol: the client sends `HEAD` to read `Upload-Offset`, then `PATCH`es the rest from that offset (`application/offset+octet-stream`). If the offsets don't match, the server answers `409`. [tus protocol 1.0](https://tus.io/protocols/resumable-upload)
- Extensions: **creation** (`POST` with `Upload-Length` and `Upload-Metadata`), **expiration** (`Upload-Expires`; "After this date the upload can not be resumed"; then 404/410 and the client starts over), **checksum** (`Upload-Checksum`, sha1 required, a mismatch returns `460` and the chunk is discarded), **termination** (`DELETE`), and **concatenation**. (same page)
- Server: tusd is the official Go reference implementation. It is a single binary, MIT licensed, can be embedded in Go, stores to local disk, S3/S3-compatible, GCS or Azure, and has script, HTTP or gRPC hooks for auth, validation and post-processing. [tusd docs](https://tus.github.io/tusd/), [tusd repo](https://github.com/tus/tusd) (v2 on main). Local-disk storage fits "self-hosted, separate storage per Company".
- Android client: `tus-android-client` (0.1.12 per its README) works alongside `tus-java-client`. It keeps upload URLs in SharedPreferences (`TusPreferencesURLStore`), so a resume survives app restarts. [tus-android-client](https://github.com/tus/tus-android-client). **Not verified:** release dates and maintenance activity. GitHub API and Maven Central were blocked from this session, and the README shows no dates. Check both before committing. The protocol is small, so a thin in-house client on OkHttp inside a Worker is a realistic fallback.

### IETF Resumable Uploads (the tus successor)

- `draft-ietf-httpbis-resumable-upload-16` (2026-11-22) is **in WG Last Call** and is not an RFC yet. It uses `Upload-Complete`, `Upload-Offset` and a `104 (Upload Resumption Supported)` interim response, and resumes with HEAD then PATCH (`application/partial-upload`). [Datatracker](https://datatracker.ietf.org/doc/draft-ietf-httpbis-resumable-upload/)
- What this means for us: start on tus 1.0, which is stable, and keep the upload layer behind one interface so the code can move to the RFC later.

### Do Captures need resumable uploads at all?

- A photo is a few MB and a voice note is about 1 MB per minute (my estimate, not sourced). One plain `PUT` per Capture with an idempotency key (a client UUID) plus retry would work for most of them. Resumable uploads pay off for long voice notes and video on weak rural signal, where a full retry keeps failing near the end. tus also gives server-side checksums. Either way, the client-generated Capture ID is what makes retries safe.

## 3. Staying safe offline for days, and storage

- Store Captures in **app-specific internal storage** (`filesDir`), not `cacheDir`. "When the device is low on internal storage space, Android may delete these cache files." Internal storage is private and encrypted on Android 10+. [App-specific storage, updated 2026-12-09](https://developer.android.com/training/data-storage/app-specific)
- Check space before large writes with `StorageManager.getAllocatableBytes()` and `allocateBytes()`. If it falls short, send the user to `ACTION_MANAGE_STORAGE`. (same page)
- App-specific files are deleted on uninstall. Anything not yet uploaded is lost if the app is uninstalled or its data cleared. The Office should see "pending on device" counts, and the app should warn before sign-out while uploads are pending. (same page)
- Being offline for days: WorkManager's queue lives in SQLite and survives reboots (section 1). Backoff keeps growing, but a network constraint makes the work wait for connectivity rather than burn retries. If tusd's expiration is shorter than the offline window, the client must handle 404/410 by creating a new upload. Set tusd expiration longer than the longest expected gap, or turn it off.

## 4. PWA on Android and iOS

Browser support (caniuse, retrieved 2026-12-12, built from MDN browser-compat-data):

| API | Chrome / Edge / Samsung (Android) | Firefox | Safari macOS / iOS |
|---|---|---|---|
| Background Sync (`SyncManager`) | Yes (Chrome 49+) | No | No (through Safari 27.x) |
| Periodic Background Sync | Yes (Chrome 80+) | No | No |
| Background Fetch | Yes (Chrome 74+) | No | No |

Sources: [caniuse background-sync](https://caniuse.com/background-sync), [caniuse PeriodicSyncManager](https://caniuse.com/mdn-api_periodicsyncmanager), [caniuse BackgroundFetchManager](https://caniuse.com/mdn-api_backgroundfetchmanager). MDN marks Background Sync and Background Fetch as "Limited availability … not Baseline". [MDN Background Sync](https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API), [MDN Background Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Background_Fetch_API)

### Android (Chrome)

- **Background Sync:** this one helps. It fires in the service worker once connectivity returns, even with the page closed. Failed syncs retry with exponential backoff, and "the event execution time is capped". [Chrome: Background sync (2015)](https://developer.chrome.com/blog/background-sync). With no retry count or time budget given, a large multi-file upload inside one sync event could time out. It suits sending a small queue a few items at a time.
- **Periodic Background Sync:** only for an installed PWA with site engagement above zero, only on a network the device has used before, and timing is up to the browser. It is a chance to run, not a guarantee. [Chrome: Periodic Background Sync, updated 2025-08-19](https://developer.chrome.com/docs/capabilities/periodic-background-sync)
- **Background Fetch:** it is download-only. "Chrome's implementation currently only accepts requests without a body," so it cannot upload Captures. [Chrome: Background Fetch](https://developer.chrome.com/blog/background-fetch)
- **Storage:** an origin can use up to 60% of the disk, but data is "best effort" by default and can be evicted, least-recently-used origin first, under storage pressure. Only "persistent" storage (`navigator.storage.persist()`) is safe from that. [web.dev Storage for the web, updated 2024-09-23](https://web.dev/articles/storage-for-the-web)

### iOS / iPadOS (Safari and Home Screen web apps)

- None of Background Sync, Periodic Background Sync or Background Fetch is available. The Safari 26.0 features post, the Safari 27 beta post and the Safari 27.3 beta release notes (2026-12-07) add none of them. Safari 27 adds Service Worker static routing, and 27.3 adds streaming `fetch()` request bodies. [Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/), [WWDC26 / Safari 27 beta](https://webkit.org/blog/17967/news-from-wwdc26-webkit-in-safari-27-beta/), [Safari 27.3 beta notes](https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes). In practice an iOS PWA uploads only while it is open in the foreground.
- iOS 26: "By default, every website added to the Home Screen opens as a web app", and installing needs no manifest. [Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)
- Storage: Home Screen web apps get browser-level quotas (an origin can use up to 60% of the disk). Data is best-effort until `persist()` is granted, and WebKit grants it by heuristics such as being a Home Screen web app. [WebKit storage policy, 2023-08-10](https://webkit.org/blog/14403/updates-to-storage-policy/). In Safari itself, ITP deletes script-writable storage (IndexedDB, Cache API, SW registrations) after 7 days of Safari use with no interaction. Home Screen web apps "have their own counter of days of use", and WebKit calls deleting their first-party data a bug. [WebKit ITP, 2020-03-24](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)

### Verdict on PWA

- On Android, a PWA can keep Captures in IndexedDB or OPFS and send them with Background Sync once signal returns. It cannot upload large files reliably in the background, and storage is best-effort unless persist() is granted. It is weaker than WorkManager plus `filesDir`, but usable.
- On iOS, a PWA cannot upload in the background at all. Captures upload only while the Operator has the app open. For a field-capture app this is the main gap, which makes a cheap iPhone version by PWA risky. An iPhone version would need a native or cross-platform shell that uses `URLSession` background transfers (not researched here).

## Open items

- Confirm tus-android-client / tus-java-client release dates and maintenance (blocked from this session).
- Prototype: kill the app and reboot mid-upload, then leave the phone offline for 3+ days, and confirm the WorkManager plus tus path resumes on a real phone.

## Answer

Build it native on Android. Each Capture is written to app-specific internal storage (`filesDir`, never cache) and recorded in a local outbox with a client-generated ID. A unique WorkManager job with a network constraint and exponential backoff uploads it, and the job survives app kills, reboots and days offline. The local copy is deleted only after the server confirms receipt. Use tus 1.0 (tusd on the Company's server, expiration off or longer than any offline gap) for resumable, checksummed uploads, behind an interface so it can move to the IETF Resumable Uploads draft (in WG Last Call, not yet an RFC) later. A UIDT job on Android 14+ is optional, for user-started "upload all now". The only real risks are uninstall or clearing app data, and the restricted standby bucket after 8 or more days without use. A PWA is a weaker fallback on Android (Background Sync works, Background Fetch can't upload, storage is best-effort). On iOS it can't upload in the background at all, because Safari 27.x supports none of Background Sync, Periodic Background Sync or Background Fetch.
