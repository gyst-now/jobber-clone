# How Operators are tied to Jobs

Type: grilling
Status: resolved
Blocked by: 03

## Question

With scheduling out of scope, what does the Job guess know about which Jobs an Operator might be on: Office assigns Operators to Jobs, location alone, or both? What happens when two Jobs are adjacent, or the Operator is off-site (supply house, office)?

## Context

- [What signals the Job guess can use](03-job-guess-signals.md): narrowing to the Operator's assigned Jobs for today is the main help when Jobs are close together.
- [The generic CRM adapter](10-generic-crm-adapter.md): CRMs can optionally supply `assignedTo` and scheduled start/end per Job, but not all do. Manual entry would need its own way to assign Operators.

## Answer

- **Crews narrow the guess.** The Office keeps a standing Crew list per Job (no dates, no schedule), or the CRM supplies assignments. Where a Job has a Crew, its members rank it first. With no Crews anywhere, every nearby active Job is a candidate.
- **The phone carries all active Jobs** for the Company, with the Operator's own Crew Jobs ranked first. An Operator helping on another site still gets a correct guess.
- **Adjacent Jobs:** the shutter is never blocked. The Capture goes under the best guess, and the banner turns amber ("2 Jobs nearby: Lot 11 ▾") with one-tap switching.
- **No location fix:** use the most recent Job, with an amber banner.
- **A fix far from every Job** (supply house, shop, home): the Capture goes to **Unfiled**. The Operator can assign it with a tap; anything left there reaches the Office for sorting.
- **Corrections stick** for following Captures until the Operator moves about 300 m away or a few hours pass.
- **Site pin:** the Office places each Job's pin on a map when creating it. An optional "find this address" helper uses a free public geocoder (e.g. the US Census Bureau's), and a Company can switch it off. No self-hosted geocoder in the MVP: Nominatim and Photon need roughly 95 GB to 1 TB of disk and several GB to 64+ GB of RAM, which is out of proportion to a few lookups a week. A shared, GYST-run Photon server is a later option if pin-dropping proves tedious.
