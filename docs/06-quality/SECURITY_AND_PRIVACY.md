# CrossRight Security and Privacy Plan

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose

This document defines initial security and privacy principles for CrossRight. The final controls must be reviewed against the actual technology, institutional ethics requirements and applicable Ghanaian law, including the Data Protection Act, 2012 (Act 843), where relevant. This document is not legal advice or a completed compliance assessment.

## 2. Data protection principles

- **Purpose limitation:** collect information only for a clearly stated product or approved research purpose.
- **Data minimisation:** avoid collecting identity, precise location, route history, images or device identifiers unless necessary and justified.
- **Transparency:** explain what is collected, why, who can access it and how long it is retained.
- **Accuracy:** maintain provenance and verification dates for safety-critical facility records.
- **Security:** protect information against unauthorised access, alteration, loss and disclosure.
- **Retention limitation:** define retention and deletion schedules before collection.
- **Accountability:** document access, changes, incidents and decisions.

## 3. Data categories and risks

| Data | Risk | Initial control |
|---|---|---|
| Facility locations and condition | Incorrect information may mislead users. | Verification workflow, source/date, re-check schedule. |
| User location | Reveals movement patterns and sensitive routines. | User-initiated access, minimum precision, no continuous tracking by default. |
| Account details | Identity exposure or account compromise. | Avoid accounts unless needed; secure authentication and access control. |
| Check-ins | May reveal routines and be misinterpreted as proof. | Optional, minimal, self-reported label, retention limit. |
| Infrastructure reports | May contain location or identifying images. | Minimise fields, moderate submissions, avoid mandatory photos. |
| Research responses | Re-identification or unauthorised disclosure. | Ethics approval, pseudonymisation, restricted access and approved retention. |
| Admin/audit records | Could expose reviewer details or sensitive changes. | Role-based access and secure audit storage. |

## 4. Location privacy

- Do not collect continuous background location for the initial pilot.
- Request location only when the user invokes a location-dependent feature.
- Explain the purpose before requesting permission.
- Offer manual location/area selection where feasible.
- Avoid retaining full route histories.
- Use coarse or temporary location processing where sufficient.
- Do not use GPS as proof of crossing or proof that a user is in a safe place.
- Do not publish exact locations of individual reports if doing so could expose a reporter or vulnerable person.

## 5. Identity and access control

If accounts are implemented:
- Use a reputable authentication mechanism and secure password handling.
- Require strong authentication for administrative access.
- Apply least privilege and role-based permissions.
- Separate public access, facility reviewers and research personnel.
- Review and revoke access when roles change.
- Avoid exposing participant identity to researchers unless the approved protocol requires it.

If accounts are not needed for the MVP, do not introduce them solely for analytics or gamification.

## 6. Application and infrastructure security

- Enforce HTTPS for deployed services.
- Validate and sanitise user input.
- Protect administrative endpoints.
- Store secrets outside source control.
- Keep dependencies updated and review known vulnerabilities.
- Use backups with restricted access and documented restoration tests.
- Avoid exposing internal error details or sensitive records.
- Maintain an incident response contact and escalation process before pilot deployment.

## 7. Research ethics and participant rights

- Obtain institutional ethics approval before formal research.
- Provide accessible participant information and informed consent.
- Explain voluntary participation and withdrawal arrangements.
- Collect only data authorised by the approved protocol.
- Separate consent for research from consent for optional product features where appropriate.
- Follow approved retention, access, sharing and deletion procedures.
- Do not capture identifiable images of pedestrians as routine observation data.
- Ensure field procedures do not expose participants or observers to traffic risk.

## 8. Data retention and deletion

Before deployment, create a schedule specifying each data type, purpose, owner, retention period, storage location, access roles and deletion method. Do not leave data indefinitely because no retention period was decided. Research retention must follow institutional and legal requirements.

## 9. Incident response

For a suspected security or privacy incident:
1. Restrict access or disable the affected feature where necessary.
2. Preserve relevant technical evidence without unnecessary copying of personal data.
3. Notify the designated project/security lead.
4. Assess data types, people affected and potential harm.
5. Follow institutional and legal notification requirements.
6. Remediate, test and document lessons learned.

## 10. Privacy review checklist

- [ ] Is each collected field necessary?
- [ ] Is the purpose explained to the user?
- [ ] Can the feature work with less precise or no location data?
- [ ] Is continuous tracking avoided?
- [ ] Are self-reports clearly distinguished from verified observations?
- [ ] Are reports moderated before publication?
- [ ] Are research records separated and access-controlled?
- [ ] Are retention and deletion rules defined?
- [ ] Have ethics and legal requirements been reviewed?
- [ ] Is there an incident response owner?

## 11. Related documents

- ../03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md
- ../04-architecture/SYSTEM_ARCHITECTURE.md
- ../04-architecture/DATABASE_DESIGN.md
- TESTING_AND_EVALUATION_PLAN.md
