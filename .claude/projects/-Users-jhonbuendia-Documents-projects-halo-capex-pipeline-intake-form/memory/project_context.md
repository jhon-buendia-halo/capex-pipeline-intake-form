---
name: CapEx Pipeline Intake Form - Project Context
description: Core project context for the Mercer TPM CapEx/Business Brief intake form — scope, stakeholders, deadline, and MVP requirements
type: project
---

HALO is building a production-ready intake form for Mercer's TPM workstream supporting the Business Brief / CapEx process. Hard deadline: April 10, 2026. SOW-funded engagement; strategically important as feeder into a larger follow-on initiative.

**Why:** Mercer's current intake process is fragmented/manual. ePMO needs structured submission with operational nuance (not just CRUD) — delegated editing, soft removal, carryover, auditability.

**How to apply:** Every decision should favor speed-to-delivery and compatibility with Mercer's existing ePMO workflows and SharePoint ecosystem. Avoid over-engineering beyond MVP scope.

## Stakeholders
- Budget: Prashanthi
- TPM oversight: Heena
- End users: ePMO team at Mercer

## MVP Scope (Phase 0)
1. **Submission + SharePoint persistence** — form stores records in SharePoint lists/libraries aligned with ePMO workflows
2. **New fields** — Product Type and CapEx Continuation dropdowns (required)
3. **Delegated editing** — owner grants/revokes time-bound edit access by email; audit logged
4. **Remove from pipeline** — soft-delete (flag, hide from dashboards, retain for audit, notify contacts)
5. **Configurable dropdowns** — admin-editable via SharePoint-backed config (no redeploy)
6. **2026-to-2027 carryover** — duplicate/preload prior initiatives into new-year records linked to originals

## Tech Stack
- Lightweight web form application
- SharePoint as system of record (list/library storage)
- Notification + audit support (native or integrated)
- SharePoint-backed config for dropdown values

## Open Decisions (TBD)
- Exact SharePoint architecture, list structure, and permission model (Owner: Heena / Engineering)
- Carryover approach: preloaded continuation vs. user-initiated duplication (Owner: Product + Mercer stakeholders)

## Success Criteria
- Live by April 10 with no critical defects
- Zero-loss SharePoint sync
- ePMO adoption without additional tooling or process changes