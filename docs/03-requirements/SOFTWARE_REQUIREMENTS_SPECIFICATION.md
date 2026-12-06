# CrossRight Software Requirements Specification

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Introduction

### 1.1 Purpose

This document defines proposed functional and non-functional requirements for CrossRight. It provides a baseline for design, implementation and testing. Requirements remain subject to supervisor review, pilot feasibility and validation with target users.

### 1.2 Product scope

CrossRight is a mobile-first pedestrian safety and behaviour-change application. It supports preparation, discovery of verified designated crossing facilities, safety education and optional post-safe-place reflection. It does not guarantee safety or replace infrastructure and traffic-management measures.

### 1.3 Definitions

- **Designated crossing facility:** formally designated or recognised pedestrian crossing facility, such as a marked crossing, signal-controlled crossing or footbridge, verified for the pilot.
- **Verified facility:** facility whose existence and required attributes have been checked through an approved project process and whose source/date are recorded.
- **Unverified report:** user-submitted observation not yet reviewed.
- **Post-crossing check-in:** optional self-report after reaching a safe place; not independent proof of crossing behaviour.
- **Pilot area:** geographic area approved for the study.

## 2. User classes

- **Guest/pedestrian:** accesses public safety education and crossing information without necessarily creating an account.
- **Registered participant (optional):** uses features requiring saved preferences or study participation, if accounts are approved.
- **Data reviewer/administrator:** reviews facility records and user-submitted reports.
- **Researcher:** accesses approved, privacy-conscious study data and aggregated evaluation outputs.

Roles and account requirements must be confirmed. The current prototype does not provide production authentication.

## 3. Assumptions and dependencies

- A pilot area and target users will be approved.
- Facility data can be collected and verified.
- Safety guidance will receive appropriate review.
- Ethics approval and permissions will be obtained before formal research.
- Supported device/browser baseline will be agreed.
- Mapping/geospatial services, if used, will be selected after reviewing cost, coverage, licensing, offline capability and data quality.

## 4. Functional requirements

Priorities are provisional: **Must** = required for bounded MVP; **Should** = desirable if feasible; **Could** = later enhancement.

### 4.1 Safety education

- **FR-EDU-01 (Must):** System shall present clear pedestrian safety guidance before the user begins a road-crossing journey.
- **FR-EDU-02 (Must):** System shall explain the phone-away rule and display “PHONE DOWN. EYES ON THE ROAD.”
- **FR-EDU-03 (Should):** System should provide short scenario-based learning content.
- **FR-EDU-04 (Should):** Educational content should be reviewed for local relevance and accessibility before release.

### 4.2 Crossing facility directory

- **FR-FAC-01 (Must):** System shall display crossing facilities within the approved pilot dataset.
- **FR-FAC-02 (Must):** Each facility record shall include facility type, location, verification status, verification date and source.
- **FR-FAC-03 (Must):** System shall distinguish verified records from unverified reports.
- **FR-FAC-04 (Must):** Unknown or unavailable attributes shall be displayed as unknown rather than inferred.
- **FR-FAC-05 (Should):** Facility records should include accessibility, lighting, obstruction and condition observations where collected.
- **FR-FAC-06 (Should):** System should indicate when a record is due for re-verification or is stale.

### 4.3 Discovery and route guidance

- **FR-ROUTE-01 (Must):** System shall allow discovery of available verified crossing facilities in the pilot area.
- **FR-ROUTE-02 (Must):** Route guidance shall use only facility and route data meeting documented confidence criteria.
- **FR-ROUTE-03 (Must):** System shall communicate that route guidance is not a guarantee of safety.
- **FR-ROUTE-04 (Should):** Route guidance should consider accessibility and walkway continuity when reliable data is available.
- **FR-ROUTE-05 (Could):** System may support saved/offline access to previously retrieved pilot information.

### 4.4 Safe interaction timing

- **FR-SAFE-01 (Must):** System shall provide route-preparation interaction before the user reaches the crossing.
- **FR-SAFE-02 (Must):** System shall not require reading, tapping, typing, filming, quiz responses or check-in while crossing.
- **FR-SAFE-03 (Must):** System shall display a clear reminder to put the phone away before crossing.
- **FR-SAFE-04 (Must):** Any check-in shall be optional and available only after the user has reached a safe place.
- **FR-SAFE-05 (Must):** Check-in data shall be labelled self-reported and shall not be represented as verified behaviour.
- **FR-SAFE-06 (Must):** System shall not reward crossing speed or crossing volume.
- **FR-SAFE-07 (Should):** If the system cannot determine a safe time for a prompt, it should defer the prompt until the user voluntarily opens the app later.

### 4.5 Progress and preferences

- **FR-PROG-01 (Should):** System should display learning progress and optional self-reported reflections separately.
- **FR-PROG-02 (Must):** System shall not present engagement or check-in totals as proof of safer behaviour.
- **FR-PROG-03 (Could):** System may support saved accessibility or language preferences, subject to privacy review.

### 4.6 Infrastructure reporting

- **FR-REP-01 (Could):** System may allow users to submit a pedestrian infrastructure issue report.
- **FR-REP-02 (Must if reporting is enabled):** Reports shall remain labelled unverified until reviewed.
- **FR-REP-03 (Must if reporting is enabled):** A defined moderation status and report-handling owner shall exist.
- **FR-REP-04 (Must if reporting is enabled):** System shall not claim an authority received or resolved a report unless confirmed.
- **FR-REP-05 (Should):** System should support categories such as damaged markings, broken signals, obstruction, poor lighting and inaccessible ramps/steps.

### 4.7 Administration and data management

- **FR-ADM-01 (Must for managed pilot data):** Authorised reviewer shall be able to create, edit, verify, archive and re-check facility records through a controlled process.
- **FR-ADM-02 (Must):** System shall retain source and verification metadata for facility records.
- **FR-ADM-03 (Should):** Administrative changes should be auditable.
- **FR-ADM-04 (Must):** Access to research data shall be limited to authorised project personnel.

## 5. Non-functional requirements

- **NFR-SAF-01 (Must):** No core user journey shall require screen interaction while the pedestrian is crossing.
- **NFR-ACC-01 (Must):** Core information shall use readable text, clear contrast, scalable layout and accessible labels.
- **NFR-ACC-02 (Should):** Interface should support screen readers and keyboard navigation where applicable.
- **NFR-LOC-01 (Must):** Location permission shall be requested only when a location-dependent feature is used, with an explanation.
- **NFR-PRIV-01 (Must):** System shall minimise personal and location data collection.
- **NFR-SEC-01 (Must):** Administrative functions and sensitive data shall require appropriate access controls.
- **NFR-DATA-01 (Must):** System shall show verification status and data freshness for safety-relevant facility records.
- **NFR-RES-01 (Should):** Essential educational content should remain usable under low-bandwidth conditions.
- **NFR-REL-01 (Must):** If data or location services fail, system shall show a clear error/limitation rather than fabricate results.
- **NFR-PERF-01 (Should):** Core screens should load promptly on agreed target devices and network conditions; numeric thresholds will be set after profiling.
- **NFR-MAINT-01 (Should):** Facility data and educational content should be maintainable without a full application release.
- **NFR-LANG-01 (Should):** Architecture should permit reviewed local-language content; initial candidates are English, Twi, Ga and Ewe.

## 6. Data requirements

Facility records should include, where applicable: unique identifier; facility type and location; verification status; source and date; last/next review date; accessibility attributes and unknown states; lighting, visibility, condition and obstruction observations; notes and change history.

Reports and research records should be separated from public facility data. Every field must have a documented purpose.

## 7. Use cases

### UC-01: Prepare for a journey
1. User opens CrossRight before approaching the road.
2. User enters/selects a destination if route guidance is available.
3. System displays relevant verified crossing options and limitations.
4. User reviews the route before departure or before the road approach.
5. System reminds the user to put the phone away before crossing.
6. User proceeds without interacting with the phone while crossing.

### UC-02: Review crossing information
1. User opens the crossing directory.
2. System displays facilities in the pilot dataset.
3. User selects a facility.
4. System shows type, verification date, source and known attributes.
5. Unknown or stale information is clearly identified.

### UC-03: Submit post-crossing reflection
1. User reaches a safe place.
2. User voluntarily opens the app.
3. System offers an optional check-in.
4. User submits a self-report.
5. System labels the entry as self-reported.

### UC-04: Report a facility issue
1. User selects a report category.
2. User provides a description and location if appropriate.
3. System records the report as unverified.
4. Authorised reviewer assesses it.
5. Status is updated only after review.

## 8. Acceptance and traceability

Each requirement should link to a user need/research objective, design component and test case, with status recorded as proposed, approved, implemented, tested or deferred. Safety-critical requirements FR-SAFE-01 through FR-SAFE-07 and NFR-SAF-01 must be tested before any field pilot.

## 9. Open decisions

- Final pilot site and geographic boundary.
- Guest access versus account requirement.
- Whether live route calculation is feasible and justified.
- Mapping provider and licensing.
- Backend and hosting architecture.
- Report moderation owner.
- Final language set and translation reviewers.
- Supported device/browser matrix.
- Numeric performance and availability targets.

## 10. Related documents

- ../01-project/PROJECT_CHARTER.md
- ../02-research/GHANA_CONTEXT_AND_PILOT_PLAN.md (currently located at docs/GHANA_CONTEXT_AND_PILOT_PLAN.md)
- ../02-research/PERSUASIVE_SYSTEM_DESIGN.md
- ../04-architecture/SYSTEM_ARCHITECTURE.md
- ../06-quality/TESTING_AND_EVALUATION_PLAN.md
