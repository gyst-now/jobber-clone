# What makes a Capture usable as draw evidence

Type: research
Status: resolved
Blocked by: 

## Question

What do construction lenders, title companies and draw inspectors expect from photo evidence for draw requests and punch-list sign-off: timestamps, location, unedited originals, chain of custody, tamper checks (hashes), required views? What must the app record at capture time to meet that?

## Answer

No US lender, title or HUD draw form requires photos in a fixed format. Draws are released on sworn statements, lien waivers (in Illinois, usually through title-company construction escrow) and an inspector's percent-complete. The useful bar comes from Fannie Mae's completion rule (B4-1.2-05, Dec 2025). Photo exhibits must be unaltered, provable as genuine from their metadata and the property's location, and kept for the life of the loan, with exterior and interior views. Lender inspection practice adds many labelled progress photos per visit and favors live capture over camera-roll uploads. A matching SHA-256 hash is the accepted way to show a copy is the original (FRE and IRE 902(14)).

So the app captures in-app only, never edits the original, hashes it on the phone, and keeps the original and a metadata sidecar unchanged all the way into Office storage. Evidence tags and before/after pairing are added at the Office.

Fields recorded at capture: Capture ID; Job ID plus the Job guess and whether the Operator corrected it; Operator and device IDs; UTC time with offset and the clock's source; GPS position, accuracy, altitude, fix time and provider, with a mock-location flag; distance from the Job site; compass heading and orientation; capture method (live; gallery imports flagged); on-phone SHA-256 of the original; the original file with its EXIF; media type and caption; server receipt time and hash-check result (an append-only custody log). Later options: a C2PA manifest signed with a device-bound key, and a trusted timestamp.

Findings: branch `research/draw-evidence-requirements`, `.scratch/field-capture-mvp/research/draw-evidence-requirements.md` (commit 8f4d501).
