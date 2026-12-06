# CrossRight Database Design

**Status:** Conceptual draft; not an implemented schema  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose and design constraints

This document proposes a conceptual data model for the CrossRight pilot. It is not a claim that a database currently exists. The final schema depends on the approved requirements, privacy assessment, selected pilot site and technology stack.

Design priorities:
- Preserve provenance and verification status for safety-relevant facility data.
- Separate verified public information from unverified user reports.
- Minimise personal and precise location data.
- Separate research records from operational data.
- Retain enough history to audit changes without keeping unnecessary personal data.

## 2. Conceptual entities

### 2.1 CrossingFacility
Represents a designated pedestrian crossing facility.

| Attribute | Description |
|---|---|
| facility_id | Unique internal identifier |
| name_or_label | Optional human-readable label |
| facility_type | Marked crossing, signal-controlled crossing, footbridge, or other approved type |
| latitude, longitude | Coordinates, subject to data-quality and privacy controls |
| location_description | Optional textual location |
| verification_status | Draft, verified, needs_recheck, reported_problem, archived |
| verified_at | Date/time of last verification |
| verified_by | Reviewer identifier, restricted |
| source_id | Reference to the source record |
| last_reviewed_at | Most recent review |
| next_review_due | Optional review date |

### 2.2 FacilityAttributeObservation
Stores condition and usability observations without assuming that unknown means good.

Possible attributes:
- accessibility: ramp, steps, tactile paving, barrier, unknown;
- lighting/visibility: observed state and timestamp;
- obstruction: none observed, obstruction observed, unknown;
- condition: observed condition and notes;
- pedestrian signal: operational state only if actually checked;
- observation method, source and reviewer.

Use timestamped observations rather than silently overwriting historic conditions.

### 2.3 DataSource
Stores source provenance.

Fields: source_id, source_name, source_type, source_reference, collected_at, licence/permission notes, reliability notes.

### 2.4 FacilityVerification
Records each verification event.

Fields: verification_id, facility_id, reviewer_id, verification_date, method, result, notes, evidence_reference. Restrict evidence that could identify members of the public.

### 2.5 InfrastructureReport
Stores a submitted issue as unverified until reviewed.

Fields: report_id, category, description, approximate location or facility_id, submitted_at, status, reviewer_id, reviewed_at, resolution_note. Avoid storing submitter identity unless essential and justified.

### 2.6 SafetyContent
Stores reviewed educational material.

Fields: content_id, title, body, language, content_type, review_status, reviewer, version, published_at, review_due_at, source_reference.

### 2.7 UserPreference (optional)
Stores only preferences needed to deliver the service.

Fields: preference_id, optional_user_id, language, accessibility_preferences, notification_preferences. Avoid collecting sensitive disability or health details unless essential, voluntary and appropriately protected.

### 2.8 UserAccount (optional)
Only required if approved features genuinely need persistent identity.

Fields: user_id, authentication_reference, created_at, account_status. Keep authentication secrets with a suitable identity provider; never store plaintext passwords.

### 2.9 SelfReportedCheckIn (optional)
Stores a user's voluntary post-safe-place reflection.

Fields: checkin_id, optional_user_id or pseudonymous study token, submitted_at, self_reported_facility_id (optional), response fields approved by study protocol. Do not treat this record as proof of crossing or use of a designated facility.

### 2.10 ResearchObservation
Stores structured observation records according to the approved protocol.

Prefer anonymous aggregate counts by site, observation period and classification. If event-level records are necessary, avoid direct identifiers and precise tracking. The protocol must define retention and access.

### 2.11 AuditEvent
Records sensitive administrative changes.

Fields: audit_id, actor_id, action, entity_type, entity_id, timestamp, change_summary. Avoid placing unnecessary personal information in audit payloads.

## 3. Relationships

- One DataSource may support many CrossingFacility records.
- One CrossingFacility may have many FacilityAttributeObservation records.
- One CrossingFacility may have many FacilityVerification records over time.
- One CrossingFacility may be associated with many InfrastructureReport records.
- One user may have optional preferences and optional self-reported check-ins.
- SafetyContent has versioned review history.
- ResearchObservation is logically separate from user accounts and operational check-ins.
- AuditEvent references administrative actions across managed entities.

## 4. Data classification

| Class | Examples | Handling |
|---|---|---|
| Public safety information | Verified facility type/location and published content | Publish only approved fields; show verification date/status. |
| Operational restricted | Reviewer identity, moderation notes, audit history | Role-restricted access. |
| Potentially personal | Account details, preferences, check-ins | Collect only if necessary; minimise and protect. |
| Research data | Observation counts, survey responses, interview data | Follow ethics approval, pseudonymisation and retention plan. |
| Unverified submissions | Infrastructure reports | Clearly label unverified; restrict reviewer details. |

## 5. Data lifecycle

1. Collect facility information from a documented source or field audit.
2. Create a draft facility record.
3. Review existence, type, location and relevant attributes.
4. Approve the record as verified only when the verification criteria are met.
5. Publish approved fields with source and verification date.
6. Re-check records on a defined schedule or after a credible report.
7. Archive facilities that no longer exist or cannot be validated.
8. Retain or delete personal/research data according to approved retention rules.

## 6. Data integrity rules

- A facility cannot be marked verified without a source, verification date and authorised reviewer/process.
- Unknown attributes must remain unknown.
- User reports must not directly overwrite verified facility data.
- A report is not resolved until a reviewer confirms the outcome.
- Changes to safety-critical attributes should be auditable.
- Facility coordinates and routing geometry must be checked for accuracy before publication.
- Historical observations should remain traceable where retention is justified.

## 7. Privacy and security considerations

- Avoid continuous background location collection.
- Prefer user-initiated, coarse or one-time location queries where possible.
- Do not retain route histories by default.
- Separate account identity from research responses where feasible.
- Use role-based access and secure transport/storage.
- Establish retention and deletion rules before collecting data.
- Do not collect identifiable images of pedestrians as routine evidence.
- Conduct a privacy review before enabling location, account or reporting features.

## 8. Open decisions

- Whether accounts are needed at all.
- Whether the pilot requires a geospatial database.
- Exact coordinate precision and retention.
- Whether observation data is aggregate or event-level.
- Data retention periods and legal/institutional obligations.
- Reviewer roles and facility verification workflow.
- Whether reports are included in the first MVP.

## 9. Related documents

- ../03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md
- SYSTEM_ARCHITECTURE.md
- ../06-quality/SECURITY_AND_PRIVACY.md
- ../06-quality/TESTING_AND_EVALUATION_PLAN.md
