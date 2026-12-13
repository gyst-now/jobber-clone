# How Operators are tied to Jobs

Type: grilling
Status: claimed
Blocked by: 03

## Question

With scheduling out of scope, what does the Job guess know about which Jobs an Operator might be on: Office assigns Operators to Jobs, location alone, or both? What happens when two Jobs are adjacent, or the Operator is off-site (supply house, office)?

## Context

- [What signals the Job guess can use](03-job-guess-signals.md): narrowing to the Operator's assigned Jobs for today is the main help when Jobs are close together.
- [The generic CRM adapter](10-generic-crm-adapter.md): CRMs can optionally supply `assignedTo` and scheduled start/end per Job, but not all do. Manual entry would need its own way to assign Operators.
