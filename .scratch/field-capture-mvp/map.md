# Field capture MVP

Labels: wayfinder:map

## Destination

A build-ready MVP spec for Android field capture: photos, text notes and voice notes filed to the right Job automatically, uploaded reliably, and kept together in Office storage. Prototype tickets test the risky parts on a real phone along the way.

## Notes

- Domain: Field Capture. Use the terms in `CONTEXT.md` (Company, Customer, Operator, Office, Contract, Job, Job source, Capture, Job guess, Evidence tag).
- Skills: grilling tickets call `grilling` + `domain-modeling`; prototype tickets call `prototype`; research tickets call `research`.
- Product: GYST Now installs it for small contractor Companies; self-hostable, privacy-first, separate storage per Company.
- Scope is field capture + Job sync only. The CRM (or manual entry) is where Jobs are defined.
- Job guess is shown to the Operator in a banner and corrected with one tap; nothing is filed silently.
- Office adds Evidence tags (draw line, punch-list item) after upload, not in the field.
- Job source: Office-side manual entry is the baseline; CRMs connect through a generic adapter, no specific CRM assumed (GoHighLevel is a likely first).
- Android first, but prefer choices that keep a later iPhone/iPad version cheap.
- Buy options have been pricey and hard to customize for a Company in J's experience; build-vs-buy is a quick check, not a market study.

## Decisions so far

- [Build-vs-buy check](issues/01-build-vs-buy.md): build; CompanyCam is the closest match but is cloud only, priced per user, and has no Job guess or Evidence model. Keep it as the offline-behavior benchmark; consider a self-hosted store (Immich/WebDAV) underneath.
- [What signals the Job guess can use](issues/03-job-guess-signals.md): one high-accuracy location fix at capture time, ranked against Job locations and narrowed to the Operator's assigned Jobs, falling back to the most recent Job; no geofencing or background location in the MVP.
- [Offline capture and upload](issues/06-offline-capture-upload.md): app-private outbox, WorkManager uploads, tus resumable uploads to the Company's server, local copy deleted only after the server confirms; a PWA can't upload in the background on iOS and is weak on Android.
- [What makes a Capture usable as draw evidence](issues/08-draw-evidence-requirements.md): no fixed photo standard; aim for Fannie Mae's bar (unaltered, provable from metadata and location, kept for the life of the loan). Capture in-app, hash on the phone, keep the original and metadata unchanged; 12 fields recorded per Capture.
- [The generic CRM adapter](issues/10-generic-crm-adapter.md): a read-only, one-way Job feed (Customer, optional Contract, site address), polling first and webhooks optional; a six-call interface; GoHighLevel needs per-Company field mapping.
- [How the app should take pictures](issues/02-how-app-takes-pictures.md): in-app camera only, no watching the camera folder; imports allowed but marked as Imported; the app opens onto the camera (plus a lock-screen shortcut and quick tile); voice and text notes are separate Captures that can link to one photo.
- [How Operators are tied to Jobs](issues/04-operators-tied-to-jobs.md): optional Crew lists narrow the guess; the phone carries all active Jobs; an amber banner when Jobs are adjacent; Unfiled when far from every Job; corrections stick; the Office places Site pins, with an optional public geocoder.

## Not yet specified

- Operator sign-in and how a Company's phones get set up.
- Voice note transcription, probably on the Company's own hardware.
- Office screen for reviewing Captures and adding Evidence tags; draw and punch-list reports built from them.
- Deploying and backing up a self-hosted Company installation.
- CSV import of Jobs, if manual entry proves too slow.
- Parcel boundaries (county GIS) as a Job's site area in place of a single Site pin, which may sharpen the Job guess on adjacent lots.

## Out of scope

- Quoting, scheduling, invoicing, payments: outside the capture-and-sync destination.
- The polished demo build: follows this spec as its own effort.
- iOS/iPadOS: Android only for now; may return as a later effort.
- Video and drone footage: not essential for the MVP. Drone footage needs more thought in a later effort; drone stills can already come in as Imported Captures ([How the app should take pictures](issues/02-how-app-takes-pictures.md)).
