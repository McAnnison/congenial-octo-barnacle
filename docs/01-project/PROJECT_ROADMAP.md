# CrossRight Project Roadmap

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Roadmap principles

The roadmap is organised around evidence and risk reduction, not feature count. Work should proceed from understanding the pedestrian problem to validating data, designing safe interactions, implementing a bounded MVP and evaluating outcomes.

The project must preserve the principle **PHONE DOWN. EYES ON THE ROAD.** at every phase. Dates and effort estimates are intentionally not fixed; they should be agreed after supervisor review, team capacity assessment and pilot-site selection.

## 2. Workstreams

1. Research and stakeholder engagement.
2. Product requirements, UX and accessibility.
3. Crossing-facility data collection, verification and maintenance.
4. Engineering, deployment and software quality.
5. Behavioural and usability evaluation.
6. Governance, privacy and safety review.

## 3. Phases and exit gates

### Phase 0 — Project alignment
**Activities:** review the charter with the supervisor; confirm academic deliverables; identify target users and stakeholders; create a decision log; review the current prototype and label all demonstration data.

**Deliverables:** revised charter, agreed scope and initial risk register.

**Exit gate:** supervisor agrees that the problem, scope and research direction are sufficiently defined.

### Phase 1 — Discovery and research design
**Activities:** review pedestrian safety and PSD literature; conduct formative research subject to approval; assess candidate pilot areas; consult accessibility stakeholders and potential data owners; draft research instruments, observation protocol and ethics submission; define facility-verification criteria.

**Deliverables:** research proposal, pilot feasibility report, research instruments and crossing audit template.

**Exit gate:** required permissions and ethics approvals are in place before formal data collection.

### Phase 2 — Requirements and design
**Activities:** specify functional and non-functional requirements; map user journeys; define PSD techniques and safeguards; create mobile-first wireframes; define data model and architecture; conduct usability reviews with representative users.

**Deliverables:** SRS, PSD specification, UI/UX specification, architecture and database design.

**Exit gate:** critical requirements are testable and safety, privacy and accessibility constraints are represented in the design.

### Phase 3 — Data preparation and MVP implementation
**Activities:** select a bounded pilot geography; collect crossing records from reliable sources and field verification; record source, verification date, condition and accessibility; implement the minimum agreed journeys; add route guidance only where data supports it; implement optional post-safe-place check-in if retained; enable reporting only if moderation and follow-up ownership are defined.

**Deliverables:** verified pilot dataset, working MVP, test evidence, known-issues register and data maintenance procedure.

**Exit gate:** critical safety and data-quality tests pass; no unresolved critical defect could mislead or endanger a user.

### Phase 4 — Pilot and evaluation
**Activities:** complete permissions and consent materials; measure baseline crossing behaviour; deploy the intervention in the approved setting; monitor usability and safety issues; repeat observations under comparable conditions; analyse outcomes.

**Deliverables:** baseline and post-intervention datasets, usability findings and evaluation report.

**Exit gate:** results and limitations are reviewed and safety findings are addressed.

### Phase 5 — Refinement and future expansion
**Activities:** prioritise improvements; improve accessibility, language and low-data performance; expand coverage only when data stewardship is sustainable; explore partnerships without implying endorsement before agreement.

**Deliverables:** refined backlog, updated architecture/data governance and expansion proposal.

**Exit gate:** expansion is supported by evidence, resources, reliable data and a responsible maintenance model.

## 4. Candidate pilot areas

Madina–Adenta corridor, Kwame Nkrumah Circle and University of Ghana, Legon are candidate areas for assessment only. None is confirmed or approved. Select one after considering facility availability, observation safety, permissions, accessibility, target-user relevance and ability to verify and maintain data.

## 5. MVP boundary

The initial MVP should prioritise:
- Safety onboarding and educational guidance.
- A field-verified crossing directory for one pilot area.
- Basic discovery and route guidance only where data supports it.
- A pre-crossing phone-away reminder.
- Optional self-reported check-in after reaching a safe place.
- A progress view that clearly identifies self-reported data.

Reporting is conditional on a moderation/referral process. Live routing, accounts, push notifications and persistent analytics should be implemented only where justified by the research scope and available resources.

## 6. Prioritisation

1. Pedestrian safety and avoidance of distraction.
2. Accuracy and freshness of crossing data.
3. Accessibility and practical usability.
4. Core discovery and preparation journeys.
5. Evaluation validity and privacy.
6. Behaviour-support enhancements.
7. Cosmetic features and non-essential gamification.

## 7. Dependencies

Supervisor and institutional approval; ethics approval and site permissions; access to representative users; reliable facility information; field verification capacity; a dataset maintenance owner; hosting, device and connectivity resources if deployment is required.

## 8. Change control

Every scope change should record the need addressed, safety/privacy implications, external dependencies, implementation/testing impact and whether it changes the approved research question or evaluation protocol. Changes affecting participants or data collection must be reviewed under the institutional ethics process before implementation.
