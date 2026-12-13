# Build-vs-buy check

Type: research
Status: resolved
Blocked by: 

## Question

Do existing products (CompanyCam, Jobber's own photo features, and similar job-photo tools) already deliver what the Destination describes: automatic Job filing, reliable offline upload, Office storage the Company controls, Evidence tagging for draws and punch lists? For each: per-user price for a small Company, whether it can be self-hosted, and how far it can be customized. Is any of them a good enough fit that building is not worth it?

## Answer

Build. No checked product fits well enough to skip building. CompanyCam comes closest: solid offline queued upload, an API with webhooks, and tags. But it costs about $37 per user per month, it's cloud only, and Operators pick the project by hand, so there's no Job guess and no Evidence model. Jobber's photos are weaker on every point and would mean adopting Jobber as the CRM. Self-hosted stores (Immich, WebDAV) have no concept of a Job, but one could sit underneath our own app. Keep CompanyCam as the benchmark for offline behavior.

Findings: branch `research/build-vs-buy`, `.scratch/field-capture-mvp/research/build-vs-buy.md` (commit d038378).
