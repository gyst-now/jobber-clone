# The generic CRM adapter

Type: research
Status: resolved
Blocked by: 

## Question

What must a CRM adapter provide so Jobs (and their Contracts, Customers, addresses) flow in from a small-business CRM? Check the APIs of GoHighLevel and two or three other CRMs typical for small contractors: auth, job/deal objects, addresses, webhooks vs polling.

## Answer

An adapter only needs a read-only, one-way feed of Jobs: each with its Customer, an optional Contract and one normalized site address. Polling is the baseline and webhooks are an optional speed-up, because the CRMs checked differ a lot:
- **Sign-in:** a static key on some, rotating OAuth on others.
- **What a Job is:** GoHighLevel only has Opportunities; Jobber, Housecall Pro and JobNimbus have real Jobs.
- **Where the address lives:** Jobber has a Property; GoHighLevel puts it on the Contact or in a custom field.
- **Push support:** Jobber webhooks send IDs only; GoHighLevel has signed app webhooks; Housecall Pro has webhooks on its MAX plan; none found for JobNimbus.

Treat every webhook as "re-fetch this ID", and make every update safe to repeat, keyed on the CRM's own ID. Contract stays optional. GoHighLevel needs per-Company setup: which pipeline and stages count as Jobs, and which field holds the site address.

Proposed interface: `describe()`, `testConnection(config)`, `listJobs(cursor?)`, `getJob(externalId)`, optional `parseWebhook(headers, rawBody)`, and an `onCredentialsUpdated` callback. JobRecord carries: externalId, number?, title, status (active/closed/cancelled plus the CRM's own raw status), siteAddress (with optional lat/lng), customer, contract?, scheduledStart/End?, assignedTo?, updatedAt, crmUrl?.

Caveats: some Jobber, Housecall Pro and JobNimbus field names are unverified. GoHighLevel's webhook signing key changes on 2026-12-21.

Findings: branch `research/generic-crm-adapter`, `.scratch/field-capture-mvp/research/generic-crm-adapter.md` (commit a016905).
