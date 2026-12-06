# CrossRight System Architecture

**Status:** Proposed logical architecture; implementation decisions pending  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose

This document describes a technology-neutral logical architecture for CrossRight. It deliberately avoids locking the project into a backend, database, mapping provider or hosting platform before requirements, cost, data availability and academic scope are confirmed.

## 2. Architectural drivers

1. Safety-critical interaction timing: no phone interaction while crossing.
2. Trustworthy facility information with source, verification and freshness metadata.
3. Mobile-first usability under variable connectivity.
4. Privacy and data minimisation, especially for location.
5. Accessibility and possible local-language support.
6. Maintainability of the pilot dataset.
7. Testability and clear separation between demo content and verified production data.

## 3. Logical components

### 3.1 Mobile/web client
Responsible for onboarding, safety education, crossing discovery, pre-journey route review, phone-away reminder, optional post-safe-place check-in and user feedback. It must not request interaction during the crossing state.

### 3.2 Facility information service
Provides facility records, status, verification date, source, accessibility attributes and known condition observations. The service must distinguish verified facility data from unverified reports.

### 3.3 Discovery and route guidance service
Finds relevant facilities and, if feasible, assembles route guidance from reliable pedestrian-network and crossing data. It must not label an incomplete or unverified route as safe. If routing data is inadequate, provide a directory or explain that guidance is unavailable rather than fabricate a route.

### 3.4 Content service
Manages safety lessons, reviewed guidance, translations and PSD content. Content should have a review owner and version/date.

### 3.5 Reporting and moderation service
Accepts optional infrastructure reports, stores them as unverified and exposes them to authorised reviewers. This component should be included only when a moderation and referral workflow exists.

### 3.6 Identity and access management
Optional for the first iteration. Public education and basic facility discovery may be possible without accounts. Administrative and research access must be controlled. Avoid creating accounts solely to collect personal data.

### 3.7 Research and analytics
Supports approved study records and aggregated evaluation outputs. Separate operational product telemetry from research data. Do not treat location pings or self-reported check-ins as proof of facility use.

## 4. Logical data flow

1. User reviews safety guidance and chooses a destination before the road approach.
2. Client requests facility information relevant to the pilot area.
3. Facility service returns records with source, verification status and last-reviewed date.
4. Discovery/routing component returns options only if the underlying data meets agreed quality criteria.
5. Client displays limitations and prompts the user to put the phone away before crossing.
6. No interaction is required during crossing.
7. After reaching a safe place, the user may voluntarily submit a self-reported reflection.
8. Reports, if enabled, enter an unverified queue for review.
9. Approved study data is analysed separately and reported in aggregated form.

## 5. Suggested deployment view

For an early pilot, a simple architecture is preferable:
- Mobile-first responsive client.
- Small application API only if shared data, moderation or accounts require it.
- Relational database with geospatial support if location queries justify it.
- Static/content delivery for safety lessons.
- Restricted administrative interface for facility verification.
- Managed hosting selected after security, cost and institutional constraints are assessed.

This is a logical recommendation, not a final technology decision. A static prototype plus a curated local dataset may be sufficient for early usability testing.

## 6. External dependencies

Potential dependencies include map tiles, geocoding, pedestrian routing data, device location services, official facility data and hosting. Each must be assessed for:
- Coverage and accuracy in Ghana.
- Licensing and attribution requirements.
- Cost and usage limits.
- Offline and low-bandwidth behaviour.
- Data retention and privacy implications.
- Ability to distinguish pedestrian routes from vehicle routes.

No provider or agency integration is assumed.

## 7. Cross-cutting quality attributes

- **Safety:** no in-crossing interaction; safe failure when information is missing.
- **Data integrity:** provenance and verification history for facilities.
- **Privacy:** minimise location and identity data; restrict research datasets.
- **Accessibility:** semantic controls, scalable text, contrast and screen-reader support.
- **Availability:** essential static guidance should remain available where practical.
- **Maintainability:** separate content and facility data from application code.
- **Observability:** log technical failures without collecting unnecessary precise movement histories.

## 8. Key architectural decisions still open

- Native Android, cross-platform or responsive web client.
- Backend framework and API style.
- Relational database and geospatial extension.
- Map provider and pedestrian routing engine.
- Authentication model.
- Hosting and deployment environment.
- Offline cache strategy.
- Research data separation and retention design.

## 9. Architecture decision process

For each technology decision, record the options, criteria, constraints, selected option, consequences and date in an Architecture Decision Record (ADR). Decisions should be reversible where possible until the pilot requirements are stable.

## 10. Related documents

- ../01-project/PROJECT_CHARTER.md
- ../03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md
- DATABASE_DESIGN.md
- ../06-quality/SECURITY_AND_PRIVACY.md
