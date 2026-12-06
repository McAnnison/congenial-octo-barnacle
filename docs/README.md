# CrossRight Documentation Index

This directory contains planning, research, requirements, design, architecture and quality documents for CrossRight. Unless explicitly stated otherwise, documents are **drafts for review** and do not represent supervisor approval, ethics approval, agency endorsement or production implementation.

## Project and planning

- [Project Charter](01-project/PROJECT_CHARTER.md) — purpose, objectives, scope, stakeholders, deliverables, constraints and success criteria.
- [Project Roadmap](01-project/PROJECT_ROADMAP.md) — phases, dependencies, milestones and exit gates.

## Research and behaviour change

- [Ghana Context and Pilot Plan](GHANA_CONTEXT_AND_PILOT_PLAN.md) — local evidence, product direction, pilot candidates and evaluation approach.
- [Research Proposal](02-research/RESEARCH_PROPOSAL.md) — proposed aim, questions, methodology, outcomes, ethics and limitations.
- [Persuasive Systems Design](02-research/PERSUASIVE_SYSTEM_DESIGN.md) — PSD principles mapped to CrossRight features and safeguards.

## Requirements

- [Software Requirements Specification](03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md) — functional/non-functional requirements, use cases and open decisions.

## Architecture and data

- [System Architecture](04-architecture/SYSTEM_ARCHITECTURE.md) — logical components, data flow, quality attributes and unresolved technology choices.
- [Database Design](04-architecture/DATABASE_DESIGN.md) — conceptual entities, relationships, data lifecycle and privacy considerations.

## UX and quality

- [UI/UX Design Specification](05-design/UI_UX_DESIGN_SPECIFICATION.md) — navigation, journeys, screen requirements and accessibility.
- [Testing and Evaluation Plan](06-quality/TESTING_AND_EVALUATION_PLAN.md) — software tests, safety checks, usability and behavioural evaluation.
- [Security and Privacy Plan](06-quality/SECURITY_AND_PRIVACY.md) — data minimisation, location privacy, access control, research ethics and incident response.

## Review status and important constraints

1. These documents describe a proposed direction. Validate the research question, scope, methodology, pilot site and deliverables with the project supervisor.
2. Obtain institutional ethics approval and site permissions before formal research or participant data collection.
3. Candidate pilot areas are not confirmed sites.
4. The current repository prototype is a front-end demonstration. Live GPS, verified crossing data, production routing, accounts, backend persistence and real notifications are not yet implemented.
5. **PHONE DOWN. EYES ON THE ROAD.** No feature may require or encourage phone interaction while a pedestrian is crossing.
6. Facility data must be verified and kept current. Unknown conditions must not be represented as safe.
7. Self-reported check-ins are not proof of crossing behaviour.

## Suggested review sequence

1. Project Charter and Ghana Context/Pilot Plan.
2. Research Proposal and Persuasive Systems Design.
3. Software Requirements Specification.
4. System Architecture and Database Design.
5. UI/UX Design Specification.
6. Security and Privacy Plan.
7. Testing and Evaluation Plan and Roadmap.

Please raise corrections as GitHub issues or propose changes through pull requests so that decisions remain traceable.
