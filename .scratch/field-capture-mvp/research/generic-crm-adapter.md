# Research: the generic CRM adapter

Ticket: `issues/10-generic-crm-adapter.md`
Question: What must a CRM adapter provide so Jobs (and their Contracts, Customers, addresses) flow in from a small-business CRM? Covers auth, job/deal objects, addresses, and webhooks vs polling for GoHighLevel, Jobber, Housecall Pro and JobNimbus.

Checked: 2026-12-12 and 2026-12-13. Sources are vendor docs and help-center pages unless marked **(secondary)**. Anything not confirmed from a primary page is marked **unverified**.

## 1. GoHighLevel (HighLevel / LeadConnector)

**API status and plans.** API V1 "reached end-of-support on December 31, 2025". V2 is the public OAuth API. V3 is "available for supported endpoints". Legacy API-key generation is being phased out. API access (OAuth and Private Integration Tokens) is included on Starter ($97/mo), Unlimited ($297/mo) and Founder ($497/mo). Rate limits for OAuth V2 are a burst of 100 requests per 10 seconds and 200,000 requests per day, counted per app and per Location. Source: [HighLevel API Documentation (help article)](https://help.gohighlevel.com/support/solutions/articles/48001060529-highlevel-api-documentation), last modified 2026-11-27.

**Auth, option A: OAuth 2.0 marketplace app.** Uses the authorization-code grant. Access tokens last 86,399 s (about 24 h). Refresh tokens last up to a year or until used, and every refresh returns a new refresh token, so the stored one must be replaced. Auth codes expire after 5 minutes. A Location (sub-account) token is what reads contacts and opportunities; an Agency token can mint Location tokens. Source: [OAuth 2.0 docs](https://marketplace.gohighlevel.com/docs/Authorization/OAuth2.0/index.html).

**Auth, option B: Private Integration Token (PIT).** A static bearer token generated in the HighLevel UI, with scopes chosen at creation and editable later. It works at agency or sub-account level and does not expire. HighLevel recommends rotating it every 90 days, and old and new tokens overlap for 7 days during rotation. Sources: [PIT docs](https://marketplace.gohighlevel.com/docs/Authorization/PrivateIntegrationsToken.md), [Private Integrations help article](https://help.gohighlevel.com/support/solutions/articles/155000003054-private-integrations) (modified 2026-11-16). A PIT is the simplest fit for a single-Company self-hosted install: the Company pastes in a token and no marketplace app is needed.

**Job-like object: the Opportunity.** HighLevel has no "job" object. The pipeline object is the Opportunity. `GET https://services.leadconnectorhq.com/opportunities/search` takes the header `Version: v3` and the scope `opportunities.readonly`, and works with both an OAuth Location token and a PIT. Its filters include `locationId` (required), `pipelineId`, `pipelineStageId`, `status` (open/won/lost/abandoned/all), `contactId`, `assignedTo`, `date`/`endDate` and `order` (added_asc/desc). `limit` goes up to 100. Page-based paging is capped at `page*limit ≤ 10,000`; past that, use the `startAfter`/`startAfterId` cursor. Each Opportunity has `id`, `name`, `status`, `pipelineId`, `pipelineStageId`, `monetaryValue`, `assignedTo`, `contactId`, a `contact` sub-object (`id`, `name`, `companyName`, `email`, `phone`, `tags`), `customFields[] {id, fieldValue}`, `createdAt`, `updatedAt`, `lastStatusChangeAt` and `lastStageChangeAt`. Source: [Search Opportunity](https://marketplace.gohighlevel.com/docs/ghl/opportunities/search-opportunity.md).
- The documented filters are on date added, not `updatedAt`. Incremental polling therefore needs either a full re-list of open opportunities or webhooks. (This is an inference from the documented parameter list.)

**Addresses.** The Opportunity has **no address**. The address lives on the Contact (`address1`, `city`, `state`, `postalCode`, `country`) or in a custom field. Source: [ContactCreate webhook schema](https://marketplace.gohighlevel.com/docs/webhook/ContactCreate.md). For a contractor with several job sites per Customer, the job-site address has to come from an Opportunity custom field. That makes it **per-Company configuration**: the adapter needs a field mapping.

**Webhooks (marketplace app).** Endpoints and events are set in the marketplace app's settings. Opportunity events include `OpportunityCreate`, `OpportunityStageUpdate`, `OpportunityStatusUpdate` and `OpportunityDelete`, and contact events include `ContactCreate`/`ContactUpdate`. Opportunity payloads carry `id`, `locationId`, `contactId`, `name`, `status`, `pipelineId`, `pipelineStageId`, `monetaryValue`, `assignedTo`, `source` and `dateAdded`, with no address and no custom fields. Requests are signed with `X-GHL-Signature` (Ed25519 over the raw body). **The signing key rotates on 2026-12-21 07:30 UTC**, and receivers should accept both keys during the changeover. Failed deliveries (non-2xx or timeout) are retried up to 12 times with exponential backoff and jitter. Sources: [Webhook Integration Guide](https://marketplace.gohighlevel.com/docs/webhook/WebhookIntegrationGuide.md), [OpportunityCreate](https://marketplace.gohighlevel.com/docs/webhook/OpportunityCreate.md), [OpportunityStageUpdate](https://marketplace.gohighlevel.com/docs/webhook/OpportunityStageUpdate.md), [OpportunityStatusUpdate](https://marketplace.gohighlevel.com/docs/webhook/OpportunityStatusUpdate.md), [OpportunityDelete](https://marketplace.gohighlevel.com/docs/webhook/OpportunityDelete.md).
- Whether a PIT-only setup can subscribe to these app webhooks is **not stated** in the docs I read.

**Webhooks without an app: workflow "Webhook (Outbound)" action.** A Company can build a workflow (for example, triggered by Opportunity/Pipeline changed) that POSTs to any URL. The payload includes contact data with the address, all standard and custom contact fields, and opportunity data when the trigger is opportunity-related. The page documents no signing. Source: [Workflow Action - Webhook (Outbound)](https://help.gohighlevel.com/support/solutions/articles/155000003299-workflow-action-webhook) (modified 2026-03-16). This is usable with a PIT, but the endpoint must be authenticated some other way, such as a secret in the URL or a header the workflow sets.

## 2. Jobber

**API.** GraphQL at `POST https://api.getjobber.com/api/graphql`. Required headers are `Authorization: Bearer`, `X-JOBBER-GRAPHQL-VERSION` (date-based; each version is supported for at least 12 months; the latest is **2026-11-26** per the changelog) and `Content-Type: application/json`. Sources: [Developer Center](https://developer.getjobber.com/docs/), [Changelog](https://developer.getjobber.com/docs/changelog/).

**Auth.** Only OAuth 2.0 authorization code is offered. Access tokens expire after 60 minutes and refresh tokens are long-lived and rotated. A custom (unlisted) app needs no App Review unless it connects to more than 5 paying Jobber accounts. That matters for GYST Now: one developer app serving many Companies would hit the review requirement after five. Source: [Developer Center](https://developer.getjobber.com/docs/).

**Rate limits.** A cost-based budget of 10,000 points per app/account, restoring at 500 points/s, with each query's cost reported in `extensions.cost`. There is also a cap of 2,500 requests per 5 minutes. Source: [Developer Center](https://developer.getjobber.com/docs/).

**Objects.** Jobber has a native Job with a Client and a Property, where the Property is the service address, separate from the client's billing address. Collections are Relay-style (`first`/`last`, `pageInfo { hasNextPage endCursor }`). Source: [API queries and mutations](https://developer.getjobber.com/docs/using_jobbers_api/api_queries_and_mutations/), which shows `clients(first:25){ nodes { id firstName lastName billingAddress { city } } pageInfo {...} }`. **Unverified:** exact Job/Property field names (`jobNumber`, `title`, `jobStatus`, `property.address.street1/city/province/postalCode/country`) and any `updatedAt` filter. The schema reference is only browsable in GraphiQL with a developer login. Confirm there before building.

**Webhooks.** Topics are named `OBJECT_ACTION` (for example `CLIENT_CREATE`). The full list is in `WebHookTopicEnum`. Job topics are expected but **unverified** without schema access. The payload carries **IDs only** (`topic`, `appId`, `accountId`, `itemId`, `occurredAt`), so the receiver must re-query. Requests are signed with `X-Jobber-Hmac-SHA256` (base64 HMAC-SHA256 of the raw body, keyed with the OAuth client secret). Delivery is at-least-once with a 1 s response deadline. Jobber may disable webhooks that are slow or failing and sends no failure alerts. `APP_DISCONNECT` must be handled. Source: [Setting up webhooks](https://developer.getjobber.com/docs/using_jobbers_api/setting_up_webhooks).

## 3. Housecall Pro

**Access.** The API and webhooks are available only on the **MAX plan**. Auth is an **API key** (full or read-only) created under My Apps > All Apps > API Key Management. No OAuth is mentioned for Pros. Sources: [API overview](https://help.housecallpro.com/en/articles/8505035-api-overview) (updated 2026-07-08), [How to enable webhooks](https://help.housecallpro.com/en/articles/5683520-how-to-enable-webhooks) (updated 2026-07-16).

**Objects.** Jobs and customers (a customer has addresses), on base `https://api.housecallpro.com`. The reference at [docs.housecallpro.com](https://docs.housecallpro.com/) is a JavaScript-only Stoplight site and could not be read. The header format (`Authorization: Token <key>`) is **unverified**; it comes only from a secondary sketch ([Activepieces, 2026-11-23](https://www.activepieces.com/blog/housecall-pro-api-keys-and-limits-for-developers), **secondary**). Job field names are also unverified.

**Webhooks.** Configured in the Webhooks app with a URL, after which HCP issues a **signing secret**. The events include 14 `job.*` events (created, updated, scheduled, rescheduled, started, completed, canceled, deleted, pros assigned/unassigned, and others), plus `customer.created/updated/deleted`, `estimate.*`, `invoice.*`, `lead.*` and `pro.created`. The signature header, payload shape and retries are not on the help page (**unverified**). Source: [How to enable webhooks](https://help.housecallpro.com/en/articles/5683520-how-to-enable-webhooks).

## 4. JobNimbus (roofing / exterior contractors)

**Access.** A REST/JSON API at `https://app.jobnimbus.com/api1/` (GET, PUT, POST). The API key is created under Settings > Integrations > API > New API key, and an access profile (for example Owner) sets its permissions. Sources: [Official Postman docs](https://documenter.getpostman.com/view/3919598/S11PpG4x) (only the intro rendered), [JobNimbus support: Solo integration](https://support.jobnimbus.com/how-do-i-enable-the-integration-with-solo).

**Objects.** Contacts and Jobs as separate records, with tasks and files also exposed. Job field names, including whether address fields sit on the Job itself, are **unverified**: the Postman page body did not render. Outbound webhooks were not found in primary docs, so **plan on polling**.

## Cross-CRM observations

| | Auth for a self-hosted Company | Job-like object | Where the site address lives | Push |
|---|---|---|---|---|
| GoHighLevel | PIT (static), or OAuth app (24 h access, rotating refresh) | Opportunity (sales-pipeline deal) | Contact address or an Opportunity custom field (mapping needed) | App webhooks (Ed25519, retries) or a workflow outbound webhook; payloads lack the address |
| Jobber | OAuth only (60 min access); review needed past 5 accounts | Job (native), under Client + Property | Property | Webhooks with IDs only, HMAC, at-least-once |
| Housecall Pro | API key (MAX plan) | Job (native) | Customer address on the job (unverified) | Webhooks with signing secret (MAX plan) |
| JobNimbus | API key | Job (native), linked to Contact | Unverified | None found: poll |

What follows from this:
1. **No CRM has "Contract" as a first-class object.** GHL's Opportunity can stand in as a Contract or as a Job depending on how the Company uses pipelines. In Jobber and HCP the nearest Contract-like things are the quote/estimate or the client. The Contract must therefore be optional in the adapter output, or mapped by configuration.
2. **Addresses are inconsistent**: on the job (Jobber Property), on the customer (GHL Contact), or in a custom field. The adapter must return one normalized site address per Job and may need per-Company field mapping.
3. **Webhook payloads are hints, not data.** Jobber sends IDs only, and GHL omits the address and custom fields. Every adapter should treat an event as "re-fetch this ID", and polling must exist anyway for initial load, missed events, and CRMs without webhooks. Delivery is at-least-once (Jobber) or retried (GHL), so processing must be idempotent per external ID.
4. **Signature schemes differ** (Ed25519 with key rotation, HMAC-SHA256, unspecified HCP secret, none for GHL workflows). Verification belongs inside each adapter.
5. **Credentials differ in shape**: a static key or PIT versus OAuth with rotating refresh tokens. The adapter must be able to persist updated credentials it receives.
6. **Read-only is enough** for field capture. Every CRM above supports read scopes or read-only keys (GHL `opportunities.readonly`, HCP read-only key, JobNimbus access profile).

## Answer

An adapter only needs to give a read-only, one-way feed of Jobs, with the Customer, an optional Contract, and one normalized site address. Webhooks are an optional speed-up; polling is the baseline, because GoHighLevel, Jobber, Housecall Pro and JobNimbus differ in auth (static key/PIT vs. rotating OAuth), in object (GHL has only Opportunities; the others have native Jobs), in where the address lives (Jobber Property vs. GHL Contact or custom field), and in push support (Jobber IDs-only webhooks, GHL Ed25519-signed app webhooks or unsigned workflow webhooks, HCP MAX-plan webhooks, none found for JobNimbus). Webhook events should be treated as "re-fetch this ID", and everything should be idempotent on the external ID. Contract must be optional, and GHL needs per-Company mapping (which pipeline/stages count as Jobs, which field holds the site address).

Proposed minimal interface:
- `describe() -> {crm, supportsWebhooks, configSchema}`: the config covers credentials plus any field/pipeline mapping.
- `testConnection(config) -> {ok, accountLabel}`
- `listJobs(cursor?) -> {jobs: JobRecord[], nextCursor}`: full or incremental pull used for the initial load and periodic reconciliation.
- `getJob(externalId) -> JobRecord | Gone`
- `parseWebhook(headers, rawBody) -> ChangeNotice[] | Rejected`: optional. It verifies the signature and returns `{entity: job|customer|contract, externalId, action: upsert|delete}`.
- `onCredentialsUpdated` callback: lets the host persist rotated OAuth refresh tokens.
- **JobRecord:** `externalId`, `number?`, `title`, `status` (`active|closed|cancelled`, plus `rawStatus`), `siteAddress {line1, line2?, city, region, postalCode, country?, lat?, lng?}`, `customer {externalId, name, company?, phone?, email?}`, `contract? {externalId, name, value?}`, `scheduledStart?`, `scheduledEnd?`, `assignedTo?[]` (CRM user names/emails, as a hint for Job guess), `updatedAt`, `crmUrl?`.

Open items to confirm before building: Jobber Job/Property field names and job webhook topics (GraphiQL), Housecall Pro job fields and webhook signature (Stoplight docs), JobNimbus job address fields and push options, and whether a GHL PIT can receive app webhooks.
