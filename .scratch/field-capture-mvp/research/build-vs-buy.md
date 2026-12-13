# Build vs buy: existing job-photo products

Ticket: `issues/01-build-vs-buy.md`. Sources checked 2026-12-13. This is a quick check, not a market study. Vendor pages and help articles came first. Third-party pages are used only where the vendor's own page doesn't give the figure, and they're labeled as third-party.

## What the Destination needs (from `map.md` / `CONTEXT.md`)

1. **Automatic Job filing.** The app makes a Job guess and shows it to the Operator, who can correct it with one tap.
2. **Reliable offline upload.**
3. **Office storage the Company controls.** The product is self-hostable, with separate storage per Company.
4. **Evidence tags.** The Office links Captures to draw lines and punch-list items.
5. **A generic Job source.** Manual entry by default, or a CRM through an adapter (GoHighLevel is likely first).
6. **Customizable by GYST Now** for each Company.

## CompanyCam

**Price.** From the [pricing page](https://companycam.com/pricing), fetched 2026-12-13:

| Plan | Price | Users included | Extra users |
|---|---|---|---|
| Core | $63/mo | 1 (2-user limit) | $29/user/mo |
| Crew | $129/mo | 3 | $29/user/mo |
| Scale | $199/mo | 3 | $29/user/mo |
| Enterprise | custom | 50+ | custom |

- Paying annually saves 20%. The page doesn't clearly say which billing period these figures are for.
- [PricingSaaS](https://pricingsaas.com/companies/companycam), a third-party tracker last checked 2026-12-07, lists different figures: Crew $119 and Scale $249, billed annually. It also records two price changes in Sep–Oct 2026, including the new 2-user cap on Core. Prices are moving.
- **Rough cost for a small Company:** a 5-person crew on Crew is about $129 + 2 × $29 ≈ **$187/mo, or about $37/user/mo**, before the AI or Marketing add-ons.

**Job filing.**
- Photos are "automatically organized within the project" ([beginner's guide](https://www.companycam.com/blog/beginners-guide-to-companycam)). The Operator still has to pick the project.
- The only location feature documented is suggesting nearby *addresses* when you create a project. I found no first-party documentation of a Job guess by location or schedule.
- With the Jobber integration, Jobber Requests, Quotes and Jobs automatically create CompanyCam Projects ([help: Using the CompanyCam–Jobber integration](https://help.companycam.com/en/articles/15483091-using-the-companycam-jobber-integration)).

**Offline.** Offline Mode works only in the mobile app ([help: Access Offline Mode](https://help.companycam.com/en/articles/6828443-access-offline-mode), dated 2026-09-09).
- Photos, videos, notes and tasks go into a queue and upload automatically when the phone reconnects.
- Only up to **60 recent, starred or assigned Projects** are cached, so the Project has to be opened before signal is lost.
- Voice captions are transcribed only after the phone is back online.

**Storage control.**
- It's cloud only, with unlimited storage on CompanyCam's servers. Photos stay "as long as you're a customer" ([pricing](https://companycam.com/pricing)).
- After you cancel, you can download photos until the billing period ends. The retention policy "may change" ([help: Cancel subscription](https://help.companycam.com/en/articles/6974546-cancel-your-companycam-subscription), 2026-08-11).
- **It can't be self-hosted**, and there's no bring-your-own-storage option on any page I checked.

**Evidence tagging.**
- It has tags and labels on photos and projects, checklists, and PDF or AI reports ([plans blog](https://companycam.com/blog/pro-premium-elite-companycam-pricing-plans), 2026-04-16).
- There's nothing built for construction draws, meaning a link to a draw line on a Contract. Tags would have to stand in for that.

**Customization.**
- A REST API and webhooks cover create, read, update and delete for Projects and Photos. The docs give examples such as creating Projects from a CRM and firing a webhook when a photo is tagged ([help: API and custom integrations](https://help.companycam.com/en/articles/6828353-api-and-custom-integrations), 2026-07-24; [docs.companycam.com](https://docs.companycam.com/reference)).
- The legacy API's support ends 2027-09-01.
- Prebuilt integrations include Jobber, AccuLynx, JobNimbus, JobTread, Leap and QuickBooks Online. I didn't find a GoHighLevel integration.
- The app's UI and workflow can't be changed.

## Jobber (built-in photos and notes)

**Price.** From the [pricing page](https://getjobber.com/pricing-plans/), fetched 2026-12-13:

| Plan | Annual billing | Monthly billing |
|---|---|---|
| Core | $29/mo | $49/mo |
| Connect | $99/mo | $139/mo |
| Grow | $149/mo | $199/mo |

- Each plan is listed with **1 user**. The cost of extra users isn't published on the page, and a third-party guide ([Activepieces](https://www.activepieces.com/blog/jobber-pricing-2026-plans-add-ons-and-total-cost.md), 2026-11-05) couldn't find it either.
- Add-ons include Marketing ($99), Receptionist ($99) and Pipeline ($49).
- Hands-free AI Voice notes appear to be on Grow only.

**Job filing.**
- Notes and attachments go on a Client, Request, Quote, Job, Visit or Invoice.
- "Open Camera" on a visit automatically creates a note with the photos attached ([help: Notes and Attachments in the Jobber App](https://help.getjobber.com/hc/en-us/articles/7447835963159), updated 2026-12-10).
- The worker has to be in the right visit first. There's no guess.

**Offline.**
- Notes and attachments can be saved offline and show "Waiting to sync until online." They sync only when the app is open.
- A queued note **is lost if the app is updated or deleted before it syncs** (same help article).
- Forms, visit details and time tracking work offline ([product update](https://productupdates.getjobber.com/134787-keep-working-in-jobber-even-without-internet), 2026-03-18).

**Storage control.** It's cloud only, with no self-hosting. The limit is 750 MB per attachment, and the app shows only the last 15 attachments.

**Evidence tagging.** None. Notes are only internal or client-facing.

**Customization.**
- Jobber *is* the CRM and Job source. Choosing it means adopting Jobber, which conflicts with the "no specific CRM assumed" note in map.md.
- Jobber's quoting and invoicing are out of scope for this effort.

## Self-hosted and other options

- **There's no self-hosted job-photo product to buy.** The r/selfhosted thread "[Self hosted alternative to CompanyCam](https://r.enesgenc.dev/r/selfhosted/comments/1jif966/self_hosted_alternative_to_companycam)" suggests only general photo libraries (Immich, PhotoPrism), an FTP server, or UploadCam (a commercial app that uploads to WebDAV, Drive or Dropbox).
- None of those know what a Job is. Immich or a WebDAV target could still serve as the *storage* layer of a build.
- **LibreCam** ([migration page](https://librecam.pages.dev/migrate-from-companycam)) is a free, offline-first, CompanyCam-style app.
  - The page gives no license, repo, self-hosting option or platform list, and its maturity is unknown.
  - It's worth a 10-minute look, but nothing shows it meets the storage requirement.
- Not checked, per the "quick check" scope: Fieldwire, Procore, Raken and other construction PM suites. They're generally priced and built for larger GCs.

## Fit against the Destination

| Need | CompanyCam | Jobber | Immich / WebDAV |
|---|---|---|---|
| Job guess with one-tap correction | No (pick the project manually; projects can be created from a CRM) | No (open the visit first) | No |
| Reliable offline upload | Yes (queue; 60-project cache) | Partial (queue lost on app update or delete) | Depends on the app |
| Company-controlled storage, self-hosted | No | No | Yes |
| Evidence tags for draws and punch lists | Workaround with tags and checklists | No | No |
| Generic Job source / GoHighLevel | API and webhooks; no GoHighLevel integration found | Jobber is the source | No |
| Per user, small Company | About $37/user/mo at 5 users | Extra-user price not published; from $29–$149/mo | Free (self-run) |

## Answer

No. None of the products checked is a good enough fit to make building not worth it, though CompanyCam comes closest. CompanyCam has reliable offline queued upload, an API with webhooks, and tags. It costs about $37 per user per month for a 5-person Company, and it's cloud only, with no self-hosting. Operators pick the project by hand, so it has no Job guess, and it has no draw or punch-list Evidence model. Jobber's built-in photos are weaker on every point: it has no Job guess, its offline queue can lose notes when the app updates, it's cloud only, and choosing it means adopting Jobber as the CRM. The self-hosted options (Immich, WebDAV) are storage only, with no concept of a Job. Build the capture-and-sync layer, and consider reusing a self-hosted store such as Immich or WebDAV underneath it. Keep CompanyCam as the benchmark for offline behavior and as a fallback for Companies that don't need self-hosting.
