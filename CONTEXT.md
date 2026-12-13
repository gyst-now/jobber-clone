# Field Capture

Lets field workers record photos, notes and voice notes on site and have them filed against the right job at the office without manual sorting, so the record can support construction draws, punch-list sign-off and field reports.

## Parties

**Company**:
A small contracting business that runs its own installation of the product.
_Avoid_: Client, tenant, account

**Customer**:
The person or organization a Company does work for.
_Avoid_: Client, owner

**Operator**:
A Company's field worker who captures on site with an Android phone.
_Avoid_: Tech, crew member, user

**Office**:
The Company's home-office staff, and the side of the product they use to review and keep Captures.
_Avoid_: Back office, admin, HQ

## Work

**Contract**:
An agreement between a Company and a Customer; draws are requested against it.
_Avoid_: Project, agreement

**Job**:
A unit of field work at a site, under a Contract; the thing every Capture belongs to.
_Avoid_: Work order, ticket, visit

**Crew**:
The Operators assigned to a Job; a standing list, not a schedule.
_Avoid_: Team, assignment, roster

**Site pin**:
The point on a map where a Job's work happens.
_Avoid_: Geocode, job location, coordinates

**Job source**:
Where a Company's Jobs are defined: manual entry at the Office, or a CRM through a CRM adapter.
_Avoid_: Integration, sync

## Captures

**Capture**:
One photo, text note or voice note taken by an Operator in the field.
_Avoid_: Media, upload, attachment, file

**Live Capture**:
A Capture taken through the app at the moment it happened, with its location and fingerprint recorded then.
_Avoid_: Native capture, in-app photo

**Imported Capture**:
A Capture brought in from outside the app (another camera, a drone, an older photo), without capture-time location or fingerprint.
_Avoid_: Upload, gallery photo

**Linked note**:
A voice or text note Capture that describes one particular photo Capture.
_Avoid_: Caption, attachment, annotation

**Job guess**:
The app's automatic choice of which Job a Capture belongs to, shown to the Operator and correctable with a tap.
_Avoid_: Classification, auto-tag

**Unfiled**:
Where a Capture waits when it can't be tied to any Job, until the Operator or the Office files it.
_Avoid_: Inbox, unassigned, orphan

**Evidence tag**:
An Office-added link from a Capture to a draw line or punch-list item, marking it as proof.
_Avoid_: Label, category
