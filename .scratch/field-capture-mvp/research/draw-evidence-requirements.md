# What makes a Capture usable as draw evidence

Research for ticket `issues/08-draw-evidence-requirements.md`. Sources were checked 2026-12-12/13. Where a source carries its own date it is given.

## Short version

No US rule sets a single photo standard for construction draws. Most draw paperwork has no photo field at all: the HUD 203(k) draw form, Fannie Mae's renovation escrow rules and the Illinois sworn-statement and lien-waiver process all leave photos out. Photos matter in three places:

1. **Fannie Mae completion evidence** is the strictest primary rule found. Since Dec 2025, completion exhibits "must be unaltered and able to be authenticated using metadata and the geocode for the subject property", and borrower/builder attestations must include exterior and interior photos.
2. **Lender draw-inspection practice** (inspector scopes and draw-management platforms) asks for many labelled progress photos tied to a site visit date, with geolocation-verified photos where remote or self-inspection replaces a site visit. Verified-capture vendors list live capture only (no camera roll), verified GPS and time, tamper/edit prevention and camera orientation.
3. **Evidence law**: hash matching is the recognised way to show a copy is identical to the original (FRE 902(14), with an Illinois equivalent since 2018).

In Illinois, what releases money is mostly paper: the contractor's sworn statement, lien waivers and title-company construction escrow. Photos back up percent-complete figures. They don't replace those documents.

## Findings by source

### Fannie Mae: completion evidence (strongest photo rule)

[Selling Guide B4-1.2-05, Requirements for Verifying Completion and Postponed Improvements](https://selling-guide.fanniemae.com/sel/b4-1.2-05/requirements-verifying-completion-and-postponed-improvements), topic dated 12/10/2025 (announcement SEL-2025-10):

- Form 1004D: "All completion documentation must include one or more visually verifiable exhibits." "These exhibits must be unaltered and able to be authenticated using metadata and the geocode for the subject property." Digital exhibits may be linked if Fannie Mae can reach them "for the life of the loan".
- Appraisers may verify completion from digital photos or site video instead of a site visit.
- Borrower/builder attestation letter (new construction) must include "exterior and interior photos of the property", plus borrower name, address or legal description, certification language, signatures and dates. The same "unaltered … metadata and the geocode" sentence applies to exhibits in attestation letters.
- Existing-construction repairs: borrower attestation with "visually verifiable exhibits of the completed work".

What this means for the app: the original file, its capture metadata (time, GPS) and a long-lived retrievable link are all things a lender may ask for. Contractor photos can be accepted as completion evidence. These alternatives are not allowed for HomeStyle Renovation.

### Fannie Mae: renovation escrow draws

[B5-3.2-04 HomeStyle Renovation: Costs and Escrow Accounts](https://guide-selling.fanniemae.com/sel/b5-3.2-04/homestyle-renovation-mortgages-costs-and-escrow-accounts) (12/10/2025): funds are released only after work "has been completed" and "after receipt of a specific request". The lender must "obtain periodic inspections to confirm the work is being completed as planned". Payment goes by joint check or by wire with the borrower's written consent. No photo rule. Lien waivers are covered in B5-3.2-06.

### HUD / FHA 203(k)

- [Form HUD-9746-A Draw Request](https://www.hud.gov/sites/dfiles/OCHCO/documents/9746-A.pdf) (edition 8/2021; OMB 2502-0527 shows an expiry of 8/31/2024, so check for a newer edition): 36 cost lines, previous % and requested % per line, and an inspector-adjusted column. The borrower and contractor certify under penalty of perjury, and the inspector certifies the inspection "on this date" with an ID number. **No photo field.**
- [HUD 203(k) program and consultant requirements deck](https://www.hud.gov/sites/dfiles/SFH/documents/sfh_203_k_program_and_consultant_requirements_09_22_22.pdf) (09/22/2022): the consultant must personally inspect on site (HB 4000.1 II.A.9.b.ii). The consultant and borrower sign the draw request, the mortgagee disburses a joint check, and 10% of each draw is held back. No photo rule found.
- [Mortgagee Letter 2024-13](https://archives.hud.gov/news/2024/2024-13hsgml.pdf) (July 9, 2024; for case numbers assigned on or after Nov 4, 2024): per-draw consultant inspection fee capped at $375. No photo rule.

### Bank supervision (applies to the Companies' lenders)

[OCC Comptroller's Handbook, Commercial Real Estate Lending](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/commercial-real-estate-lending/pub-ch-commercial-real-estate.pdf) (v2.0, March 2022, updated March 2025): calls for "disbursement controls confirming construction draws are commensurate with verified improvements". An architect, engineer or independent consultant inspects before each draw. Inspection reports confirm work matches plans and support percent-complete. Each draw carries sub and supplier lien waivers, and the title policy is updated with each draw. Holdback is 10–20%. Photos are not mentioned.

### Lender inspection scopes and draw platforms (practice, not regulation)

- [PNC inspector scope, Periodic Progress – Standard](https://links.pnc.com/links/showinspctrperiodicprogressstandard) (undated): the report must give the inspection date, time of day, weather, attendees, AIA requisition number and period, work in place, percent complete and stored materials. It must also include "comprehensive, labeled photos" of overall progress at the visit plus areas of concern. No count or metadata rule.
- [Built Technologies inspector guide](https://help.getbuilt.com/docs/fr/a-guide-for-lender-and-inspector-roles-in-on-site-inspections): at least 20 photos per inspection, plus address or permit photos where available. Photos are not tied to individual line items.
- [Built: draw inspections overview](https://getbuilt.com/blog/construction-lending-basics-draw-inspections/) (vendor): "geolocation-verified photo evidence" for remote monitoring "can replace routine progress checks".
- [Truepic: verified virtual inspections](https://www.truepic.com/blog/how-verified-virtual-inspections-are-changing-private-lending) (vendor) lists the fraud controls lenders buy: real-time capture with "no uploads from the camera roll", verified date and timestamp, verified GPS with spoofing protection, tamper detection and edit prevention, and camera orientation. The orientation example is photos of "several units" that were really one unit shot from different angles.

These show what a lender will trust from a contractor's own photos. They are vendor claims, not rules.

### Punch list

[AIA G704–2017 instructions](https://help.aiacontracts.com/hc/en-us/articles/1500009322461-Instructions-G704-2017-Certificate-of-Substantial-Completion): the Certificate of Substantial Completion attaches a list of items to be completed or corrected. The page gives two accounts of who writes it: in one the contractor prepares it and the architect verifies and amends it, in the other the architect provides it. There is no photo requirement. Photos are optional proof that each item was closed, so each item needs its own before and after photos.

### Evidence law (tamper checks)

- [FRE 902(13)/(14)](https://law.cornell.edu/rules/fre/rule_902) (2017): data copied from a device is self-authenticating with a qualified person's certification of "a process of digital identification". The committee note says "Identical hash values for the original and copy reliably attest to the fact that they are exact duplicates." A SHA-256 hash taken at capture and checked again at the Office supports this.
- **Illinois:** the Illinois Supreme Court amended IRE 902 on Sept 28, 2018 to add the same two categories: certified records from an electronic process or system, and certified data copied from a device, storage medium or file ([ISBA summary](https://www.isba.org/node/58298); see also [Illinois Rules of Evidence](https://www.illinoiscourts.gov/courts-supreme-court-illinois-rules-of-evidence/)).
- [C2PA Content Credentials spec 2.2](https://spec.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification) (May 2025; 2.3 is published) is an open standard. It covers a signed manifest with a hard-binding hash of the asset bytes and optional trusted timestamps. It is not required by any lender source found, but it is the interoperable way to make "unaltered" checkable by a third party.

### Illinois-specific

- [770 ILCS 60/5](https://www.ilga.gov/Documents/legislation/ilcs/documents/077000600K5.htm), Mechanics Lien Act: before any payment, the contractor must give the owner a sworn statement listing every party furnishing labor, services, materials or equipment and the amounts due to each. For owner-occupied single-family homes, a boldface notice is also required before the first payment.
- [38 Ill. Adm. Code 1075.520](https://my.ilga.gov/ftp/JCAR/AdminCode/038/038010750E05200R.html), savings banks: disbursements must follow the contractor's statement. A written statement that the work is complete, from an authorised person, comes before disbursement, and lien waivers come before each disbursement unless a lien-free title policy is issued.
- Title-company construction escrow is the normal Illinois draw channel ([Chicago Title construction disbursing](https://cmetro.ctic.com/construction-disbursing)): funds are released when lien waivers and architect and lender approvals are in order, and then a date-down endorsement is issued. Title reviewers check that sworn statements and waivers agree ([Illinois Lawyer Now, 2020](https://www.illinoislawyernow.com/2020/07/project-owners-should-not-over-rely-on-title-insurer-review-of-payment-applications/)). Title companies review paper. They don't inspect photos.
- BIPA, [740 ILCS 14/10](https://lig.ilga.gov/legislation/ilcs/documents/074000140K10.htm): photographs are excluded from "biometric identifier", but scans of face geometry and voiceprints are covered. The app must not use face recognition for the Job guess, and voice-note transcription must not do speaker identification. Either would bring BIPA consent duties.

### Android capture detail

[Android shared media docs](https://developer.android.com/training/data-storage/shared/media#media-location-permission): on Android 10 and later, location EXIF is redacted for apps without `ACCESS_MEDIA_LOCATION`. Getting the original bytes needs `setRequireOriginal()` and runtime consent. So a photo picked from the gallery may lose its geocode. In-app capture that records location separately avoids this.

## Gaps

- No lender or title company found publishes a photo rule for small residential or commercial draws beyond the sources above. Each lender's inspector scope governs, so the Office should be able to export whatever a given lender asks for.
- Draw requests are G702/G703-style schedules of values. Mapping Captures to lines is the Office's Evidence tag, which matches the map's decision.

## Answer

No US lender, title or HUD draw form requires photos in a fixed format. Draws are released on sworn statements, lien waivers (in Illinois, usually through title-company construction escrow) and an inspector's percent-complete. Where photos do count, the bar is set by Fannie Mae's completion rule (B4-1.2-05, Dec 2025): exhibits must be **unaltered and authenticatable by metadata and the property's geocode**, retrievable for the life of the loan, with exterior and interior views. Lender inspection practice adds many labelled progress photos per visit, address or permit shots, and live capture rather than camera-roll uploads. Hash matching (FRE and IRE 902(14)) is the accepted way to prove a copy is the original. So the app should capture in-app only, never edit the original, hash it on the device, and keep the original plus a metadata sidecar unchanged through upload into Office storage. Evidence tags (draw line, punch item) and before/after pairing are added at the Office.

**Fields to record at capture time:**
1. Capture ID (UUID made on the device)
2. Job ID, plus the Job guess and whether the Operator corrected it
3. Operator ID and device ID
4. Capture time in UTC with timezone offset, plus the device clock source (network or GNSS time if available)
5. GPS latitude, longitude, accuracy (m), altitude, location fix time and provider; flagged if mock location is detected
6. Distance from the Job's site address or geofence at capture
7. Compass heading and device orientation (azimuth, pitch)
8. Capture method = in-app live capture (flag and reject or mark any gallery import)
9. SHA-256 of the original file bytes, computed on the device before upload, and later verified at the Office
10. Original file, stored unmodified, with camera EXIF kept (make, model, capture time)
11. Media type (photo, note or voice) plus the Operator's free-text caption
12. Upload received time and hash-verified status (server side), giving an append-only custody log

Optional, later: a C2PA manifest signed with a device-bound key, and a trusted timestamp.
