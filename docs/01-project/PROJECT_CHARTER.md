# CrossRight Project Charter

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026  
**Project tagline:** Cross at the Right Place. Arrive Safely.

## 1. Project overview

CrossRight is a proposed mobile-first pedestrian road-safety and behaviour-change application for Ghana. It is intended to help pedestrians identify verified designated crossing facilities, prepare safer journeys, develop repeatable crossing habits, and report problems affecting pedestrian infrastructure.

CrossRight is a digital support tool. It does not replace safe road design, accessible infrastructure, traffic management, enforcement, public education or the responsibilities of road authorities. The application must never imply that a route or crossing is guaranteed safe.

## 2. Background and problem statement

Pedestrians face substantial road-safety risks in Ghanaian urban environments. The Accra Road Safety Report 2024 reported that pedestrians accounted for 56% of road traffic deaths in Accra during 2024. This is an Accra-specific statistic, not a national estimate.

Research at seven footbridges in Greater Accra and Kumasi found that 30.7% of observed/modelled pedestrians did not use the footbridges. Research on the Madina–Adenta highway identified factors such as bridge height and length, security concerns, poor lighting and hawking as potential barriers to use.

These findings indicate that pedestrian behaviour is influenced by both individual decisions and the usability of the built environment. A solution that only tells pedestrians to use a crossing, without considering accessibility, convenience, lighting, security, obstruction and facility condition, would be incomplete.

**Problem statement:** Pedestrians may lack accessible, trustworthy and practical support for identifying and choosing usable designated crossing facilities, while infrastructure problems and behavioural barriers may discourage their use. There is a need to investigate whether a locally grounded digital intervention can support safer crossing choices without creating additional distraction or risk.

## 3. Project purpose

Design, implement and evaluate a prototype of a Ghana-focused pedestrian safety application using Persuasive Systems Design (PSD), with particular attention to verified crossing information, practical route guidance, safe interaction timing and measurable behaviour outcomes.

## 4. Objectives

1. Research pedestrian crossing behaviour and barriers in a selected Ghanaian pilot context.
2. Define user-centred requirements for discovering and using designated crossing facilities.
3. Design a mobile-first experience that supports preparation and learning before the road approach.
4. Apply PSD principles ethically to support safer, repeatable habits.
5. Develop a prototype and, subject to data availability, an MVP using verified crossing-facility records.
6. Evaluate usability, knowledge and the proportion of eligible observed crossings using designated facilities.
7. Document limitations, privacy safeguards and opportunities for future collaboration.

## 5. Scope

### In scope

- Ghanaian pedestrian safety context and literature review.
- Formative research with pedestrians and relevant stakeholders.
- Crossing-facility data model and field-verification process.
- Safety education and pre-crossing preparation guidance.
- Discovery of verified crossing facilities for a limited pilot area.
- Route guidance based on reliable data, with uncertainty clearly communicated.
- A reminder to put the phone away before crossing.
- Optional self-reported check-in only after reaching a safe place.
- Privacy-conscious progress feedback.
- Infrastructure issue reporting, if verification and moderation can be supported.
- Usability, software quality and behavioural evaluation.

### Out of scope for the initial release

- Replacing or operating traffic signals or road infrastructure.
- Guaranteeing that any road, route or crossing is safe.
- Automated detection or proof that a pedestrian crossed correctly.
- Requiring interaction with a phone while crossing.
- Real-time traffic control or emergency dispatch.
- Public shaming, speed-based rewards or leaderboards that incentivise risky behaviour.
- Nationwide coverage at launch.
- Unverified crowdsourced facilities displayed as confirmed.
- Claims that the application alone will reduce road deaths.

## 6. Primary users and stakeholders

**Primary users:** pedestrians in the selected pilot area, including students, commuters, older adults, people with disabilities, caregivers and people carrying loads.

**Secondary stakeholders:** accessibility advocates, schools and universities, community organisations, road-safety researchers, metropolitan/municipal assemblies, the National Road Safety Authority, Department of Urban Roads, Ghana Police Service and other relevant authorities.

Stakeholder participation, endorsement, data sharing and operational responsibilities are not assumed. They require consultation and agreement.

## 7. Non-negotiable safety requirement

**PHONE DOWN. EYES ON THE ROAD.**

The app may support preparation before a road approach. Before a user reaches a crossing, it may issue a short prompt to put the phone away. While the user is crossing, it must not require or encourage screen interaction, reading, tapping, filming, map inspection, quizzes, check-ins or reward collection. Optional check-in is permitted only after the user reaches a safe place.

Any future audio or voice feature must be assessed for distraction and must not substitute for looking and listening to traffic.

## 8. Key deliverables

- Project charter and research proposal.
- Ghana context and pilot plan.
- PSD strategy and feature mapping.
- Software requirements specification.
- System architecture and database design.
- UI/UX specification and prototype.
- Implemented prototype/MVP, with limitations documented.
- Test plan, test evidence and evaluation report.
- Security and privacy plan.
- Final academic report and demonstration materials, as required by the institution.

## 9. Success criteria

Success will be assessed across separate dimensions:

**Research**
- Research questions, ethics requirements and study protocol reviewed by the supervisor/institution.
- A pilot site and target population justified by documented feasibility assessment.

**Product**
- Users can understand how to find and assess a verified crossing.
- Essential journeys can be completed on a supported mobile device.
- No required phone interaction occurs during crossing.
- Unverified or stale facility data is not presented as confirmed.
- Core limitations and uncertainty are communicated clearly.

**Behavioural evaluation**
- Primary outcome: proportion of eligible observed pedestrian crossing events using the designated facility.
- Baseline and post-intervention measurements use consistent definitions and comparable observation conditions.
- Self-reported check-ins are not treated as independent evidence of behaviour.

Numerical targets will be set after baseline measurement and supervisor review; no improvement percentage is assumed at charter stage.

## 10. Assumptions and constraints

- The first pilot will be limited to one feasible area, subject to site audit and permissions.
- Facility data must be collected or obtained from sources that can be verified.
- Research participation and data collection require appropriate institutional approval.
- Mobile data, device capability, language and accessibility needs vary.
- The project may have limited time, budget and access to official datasets or agency partners.
- The current repository contains a front-end demonstration, not a production service.

## 11. Major risks

| Risk | Initial response |
|---|---|
| Inaccurate crossing data | Field verification, source/date metadata and visible confidence status. |
| Unsafe or unsuitable route guidance | Restrict recommendations to sufficiently verified data; communicate limitations. |
| Phone distraction | Enforce phone-away design and test the full interaction sequence. |
| Inaccessible infrastructure | Capture accessibility barriers and avoid blaming pedestrians for non-use. |
| Insufficient pilot permissions | Start stakeholder engagement and ethics planning early. |
| Privacy or location exposure | Minimise collection, limit retention and use aggregated evaluation data. |
| No process for resolving reports | Do not promise resolution without an agreed owner and workflow. |

## 12. Governance and change control

The project owner/team is responsible for maintaining this charter, documenting decisions and reviewing scope changes with the project supervisor or relevant academic authority. Safety-critical changes require explicit review. Any proposed feature that increases interaction at the roadside must be rejected or redesigned.

## 13. Approval

This document is a draft for review. Project scope, research design, pilot location, technology choices and success thresholds remain subject to supervisor feedback and feasibility assessment.

## 14. References

- Accra Metropolitan Assembly. (2025). *Accra Road Safety Report, 2024*. https://www.ama.gov.gh/documents/Accra_Road_Safety_Report%2C_2024_Final.pdf
- Ojo, T. K., Appiah, A. B., Obiri-Yeboah, A., et al. (2022). *Structural equation modeling of pedestrian behavior at footbridges in Ghana*. https://doi.org/10.1080/17457300.2022.2081984
- Damsere-Derry, J., & Bofah, N. A. (2023). *Road safety benefits and challenges associated with pedestrian footbridge patronage along the Madina-Adenta highway*. https://doi.org/10.1080/21650020.2023.2193240
