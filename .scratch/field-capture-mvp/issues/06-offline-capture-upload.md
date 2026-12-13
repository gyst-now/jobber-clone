# Offline capture and upload

Type: research
Status: resolved
Blocked by: 

## Question

How can an Android app keep Captures safe and upload them reliably from poor or no coverage: background upload (WorkManager), resumable uploads (e.g. tus), behaviour when offline for days, storage limits? Also check what a PWA can and cannot do here on Android and on iOS (Background Sync, Background Fetch, behaviour when closed).

## Answer

Write each Capture straight to app-private internal storage (never the cache) and record it in a local outbox with an ID the app generates. A WorkManager job, which needs a network connection and retries with increasing waits, uploads it. These jobs survive the app being killed, the phone rebooting and days offline. The local copy is deleted only after the server confirms receipt. Uploads use tus 1.0 (tusd on the Company's server, with expiry turned off or longer than any offline gap) for resumable, checksummed uploads. They sit behind an interface so the app can move to the IETF Resumable Uploads draft once it becomes a standard. Remaining risks: the app being uninstalled or its data cleared, and Android's restricted standby bucket after 8 or more days unused.

PWA: on Android, Background Sync works, but Background Fetch can't upload and storage can be evicted. On iOS, Safari 27.x supports none of the background APIs, so a PWA can't upload in the background at all. A PWA is too weak for the core requirement.

Unconfirmed: whether the tus Android/Java client is still maintained (GitHub and Maven Central couldn't be reached).

Findings: branch `research/offline-capture-upload`, `.scratch/field-capture-mvp/research/offline-capture-upload.md` (commit c42e2fc).
