# Description
We will deliver a lightweight but production-ready intake form experience for the Mercer TPM workstream that supports the Business Brief / CapEx process, stores submissions in SharePoint, and fits into the existing ePMO operating model without disruption. This is a small, fast-moving project with a hard delivery target of April 10, and it is strategically important because it serves as a feeder into a larger follow-on initiative.

The immediate goal is to replace manual or fragmented intake with a structured form that supports submission, editing, delegated access, pipeline removal, carryover into the next year, and auditability so that ePMO can manage records in their existing workflows.

This work will be delivered as an SOW-funded engagement, with budget supplied by Prashanthi and TPM oversight from Heena so that the team can move quickly through brief, estimate, and execution.

Success will be measured by on-time launch by April 10, clean SharePoint persistence with no data loss, and ePMO adoption without requiring additional tooling or process change.

# Problem Statement

Today, the Mercer TPM workflow appears to lack a fit-for-purpose intake experience that captures the required Business Brief / CapEx information, routes it into SharePoint correctly, and supports the practical record-management behaviors the ePMO team needs. As a result, the process is at risk of being fragmented, hard to govern, and difficult to scale into the larger initiative this work is meant to enable.

The current gap is not just form entry; it includes delegated editing, soft removal from pipeline views, configurable dropdown values, year-over-year carryover, and auditability, which means a basic form alone will not satisfy the real business need.

If we under-define this now, the team risks delivering a tool that technically collects data but still forces ePMO users into workarounds, manual cleanup, or disconnected administrative steps.

A concrete example is pipeline removal: the business does not want a record deleted, but rather flagged as removed, hidden from active dashboards, retained for audit, and immediately communicated to the right contacts—so the workflow must support operational nuance, not just CRUD behavior.

# Opportunity Statement

This project gives us the opportunity to deliver a fast, tightly scoped intake solution that solves an immediate operational need while positioning HALO as the trusted partner for the broader initiative that follows. By building this correctly now, we create value both in near-term execution and in long-term platform credibility.

The value to Mercer is a cleaner intake process, reduced administrative friction, and better record control inside the systems and workflows their teams already use so that adoption is fast and change management stays light.

The value to HALO is that this becomes an entry point into a larger transformation opportunity, where a successful April 10 launch demonstrates delivery speed, practical product thinking, and reliability under deadline.

The KPIs that should move are submission accuracy, ePMO processing efficiency, and stakeholder confidence in the intake-to-pipeline process, with on-time delivery and zero-loss SharePoint sync as the immediate proof points.

# MVP Initial Definition

The MVP should focus on the minimum complete solution that satisfies the operational workflow, preserves data integrity, and can be delivered quickly under the April 10 deadline.

Submission and SharePoint persistence: Build the intake form using the provided base structure and ensure every submission is stored in the appropriate SharePoint list or library in a way that aligns with current ePMO workflows so that no additional system or manual reconciliation is required. Acceptance: A user can submit a form and the record appears in SharePoint with all required values intact and editable.

New business logic fields: Add required dropdown fields for Product Type and CapEx Continuation so that the business can segment reporting and prepare for future pre-population logic. Acceptance: Both fields are required, saved correctly, and available in SharePoint-backed reporting views.

Delegated editing controls: Allow the form owner to grant and revoke time-bound edit access to a specific user by email so that collaboration can happen safely at the record level. Acceptance: A delegated user can edit only the designated submission, access expires automatically if configured, and all grant/revoke/edit events are logged.

Remove from pipeline behavior: Add an edit-mode action that marks an initiative as removed rather than deleting it so that records disappear from active dashboard views while remaining available for audit and admin retrieval. Acceptance: Removed records no longer appear in active pipeline dashboards, remain retrievable in the backend, and trigger immediate notifications to the defined contacts.

Configurable dropdown management: Store business appetite values in a non-code configuration source so that admins can update options without a redeploy. Acceptance: Admin users can update dropdown values and see them reflected immediately in the form experience.

2026 to 2027 carryover support: Enable continuation logic through either preloaded continuing records or user-initiated duplication so that legacy initiatives can be reused without altering source records. Acceptance: A user can load a prior initiative into a new-year record, complete the new required fields, and submit it as a distinct 2027 entry linked to the original.

# Technology Stack

The solution should favor speed, compatibility with Mercer’s operating environment, and low-friction administration so that the team can meet the deadline and set up future expansion.

Form application layer: A lightweight web-based form experience built to match the provided base structure and extended with the required workflow logic so that users can create, edit, and manage submissions efficiently.

Data layer: SharePoint list and/or library storage as the system of record so that submissions persist directly within the ePMO ecosystem and remain editable without separate tooling.

Notification and audit support: Native or integrated notification handling for submission, delegation, revocation, and pipeline removal events so that stakeholders are informed in real time and auditability is preserved.

Configurable metadata source: SharePoint-backed configuration or similar non-code admin source for dropdown values and controlled vocabularies so that business-owned updates do not require engineering changes.

Assumption (TBD): Exact SharePoint architecture, list structure, and permission model will be confirmed with Mercer/ePMO before build begins; Owner: Heena / Engineering; Decision by project kickoff.

Assumption (TBD): Final implementation approach for 2026 → 2027 carryover will be selected after confirming preferred workflow between preloaded continuation records and user-initiated duplication; Owner: Product + Mercer stakeholders; Decision by early discovery.


# Core Functionality

This product needs to support the full operational lifecycle of a business brief submission, not just initial form entry.

A user can create a new Business Brief / CapEx submission, complete required fields, and have the record stored in SharePoint for ePMO review and ongoing management.

A form owner can return to an existing submission in edit mode, update information, grant temporary edit access, revoke that access, and maintain control over who can work on that record.

A delegated user can access only the specific submission shared with them, make edits within that permission window, and leave a visible audit trail of their activity.

A user can flag a record as removed from the pipeline so that it leaves active dashboard views while still remaining recoverable for historical and governance purposes.

A user or administrator can retrieve an in-flight or historical initiative for continuation into the next planning year, preserving the original record and creating a properly linked new entry.

# Key Concept Validation

We should treat Phase 0 as successful if the team can prove that the solution works cleanly inside the current Mercer/ePMO operating model and can be delivered on the required timeline.

The form must be live and usable by April 10, with no critical defects in submission, SharePoint persistence, edit permissions, or removal workflows.

SharePoint must function as the source of truth, with all submitted records visible, editable, and aligned to existing ePMO process expectations so that no parallel record-keeping is introduced.

Delegated access must be demonstrably secure and scoped to individual records, with expiration and revocation behaviors working as expected and visible in the audit trail.

Removed pipeline records must disappear from active views without being deleted, and notification events must trigger consistently at the point of action.

If the MVP proves stable, compliant with workflow expectations, and easy for ePMO users to adopt, it should be considered a valid feeder into the larger follow-on initiative.

