# CrossRight: Ghana Context, Product Direction and Pilot Research Plan

**Document status:** Product and research planning document  
**Last updated:** 6 December 2026  
**Project:** CrossRight — *Cross at the Right Place. Arrive Safely.*

## 1. Purpose

This document records the Ghana-specific problem context, product principles, behaviour-change approach, proposed MVP, and a practical pilot-evaluation plan for CrossRight.

CrossRight is a proposed pedestrian road-safety and behaviour-change application. Its purpose is to help pedestrians identify and use suitable designated crossing facilities, build safer crossing habits, and report problems with pedestrian infrastructure.

CrossRight is **not** intended to replace road engineering, traffic enforcement, public education, or the responsibility of relevant authorities to provide safe and accessible pedestrian facilities. A mobile application cannot make an unsafe road safe.

## 2. The problem in the Ghanaian context

Pedestrian safety is a significant concern in Accra and other Ghanaian urban areas. The Accra Road Safety Report 2024, based on police crash records, reported that **pedestrians accounted for 56% of road traffic deaths in Accra in 2024**. It also reported that pedestrian fatalities increased by 25% compared with 2023. These figures describe Accra and should not be presented as national statistics.

Research on pedestrian behaviour at seven footbridges in Greater Accra and Kumasi modelled observations of **69,840 pedestrians**. It found that **30.7% did not use the footbridges**. The study also reported differences by age and gender, and noted that many pedestrians were carrying luggage or loads. This indicates that simply providing a crossing facility does not guarantee that people will use it.

Research on the Madina–Adenta highway footbridge identified several reported reasons for non-use: the height and length of the bridges, security concerns, poor illumination, and hawking around the facilities. The study also reported a decline in pedestrian injuries in the period after bridge construction. These findings suggest that behaviour is shaped by the design, location, condition and perceived usability of infrastructure—not only by awareness.

### 2.1 What this means for CrossRight

CrossRight must not assume that pedestrians ignore crossings because they are careless or uninformed. A person may avoid a footbridge or designated crossing because it is inaccessible, inconvenient, poorly lit, feels unsafe, is obstructed, or does not connect to the person's actual destination.

The product should therefore:

- Encourage safe crossing choices without blaming pedestrians.
- Recommend only facilities whose existence and status have been verified.
- Consider accessibility, lighting, security, obstruction and route practicality—not just distance.
- Make it possible to report damaged, blocked, missing or unsafe pedestrian facilities.
- Communicate uncertainty honestly where facility data is incomplete.
- Treat infrastructure improvements and institutional collaboration as part of the wider solution.

## 3. Product vision and objectives

**Vision:** Make safer pedestrian crossing choices easier to understand, find and repeat in Ghanaian communities.

### 3.1 Product objectives

1. Help pedestrians discover verified designated crossing facilities near relevant destinations.
2. Help users plan routes that prioritise safer, usable crossing options.
3. Teach practical road-crossing habits before users reach the road.
4. Encourage repeated safe choices through feedback, goals and positive reinforcement.
5. Gather structured reports about pedestrian infrastructure problems.
6. Generate evidence about usability and behaviour change during a controlled pilot.

### 3.2 Proposed research question

> To what extent can a Persuasive Systems Design-based mobile application improve pedestrians' use of designated crossing facilities in an urban Ghanaian environment?

This is a proposed research question. It should be refined with the project supervisor and aligned with the final study design and available pilot site.

## 4. Non-negotiable safety principle: phone down while crossing

**PHONE DOWN. EYES ON THE ROAD.**

CrossRight must never encourage pedestrians to look at, read, tap, film or otherwise interact with a phone while crossing a road.

The application should follow this interaction sequence:

1. **Before the journey or road approach:** The user may review safety information, select a destination and inspect a suggested route.
2. **Before reaching the crossing:** The app may provide a brief reminder to identify the crossing facility and prepare to put the phone away.
3. **At the crossing and while crossing:** The user must not be asked to interact with the phone. No quiz, button, map inspection, check-in, notification or reward action should be required.
4. **After reaching a safe place:** The user may optionally confirm that the crossing is complete and provide feedback.

A post-crossing check-in is self-reported. It is not proof that a person used a designated crossing. The interface must not imply otherwise.

The app should avoid features that create pressure to hurry, compete, collect points while crossing, or keep a screen active in the pedestrian's hand. Any future voice support must be carefully tested; voice prompts should not distract users from traffic or replace observation of their surroundings.

## 5. Persuasive Systems Design (PSD)

CrossRight uses the Persuasive Systems Design model as its behaviour-change framework. The four PSD support categories can be applied as follows.

| PSD category | CrossRight application |
|---|---|
| **Primary Task Support** | Help users identify designated crossings, plan safer routes, understand crossing steps and set achievable safety goals. |
| **Dialogue Support** | Provide pre-journey reminders, supportive feedback, progress summaries and encouragement after a completed journey. |
| **System Credibility Support** | Show the source and verification status of crossing information, explain limitations, keep safety guidance consistent and provide transparent reporting processes. |
| **Social Support** | Support community safety campaigns, school or university challenges, group learning and community reporting—without public shaming or unsafe competition. |

### 5.1 Behaviour-change principles

- Make the safer choice understandable and practical.
- Reinforce consistency rather than speed or volume.
- Reward learning, preparation, reporting and safe route choices—not the number of roads crossed.
- Avoid leaderboards that encourage rushing or risky behaviour.
- Use supportive, non-judgemental language.
- Give users useful feedback without overstating what the system knows.
- Treat self-reported activity separately from independently observed behaviour.

## 6. Ghana-specific product requirements

### 6.1 Crossing discovery and facility information

A future crossing directory should distinguish facility types, such as:

- Signal-controlled pedestrian crossings.
- Marked zebra crossings.
- Pedestrian footbridges.
- Other formally designated crossing facilities, where verified.

Each record should ideally contain:

- Facility type and mapped location.
- Verification source and date last checked.
- Operational status, where applicable (for example, whether a pedestrian signal is working).
- Accessibility information, including steps, ramps and barriers.
- Lighting and visibility observations.
- Known obstructions or maintenance concerns.
- A clear status such as **verified**, **needs re-check**, or **reported problem**.

Do not label a facility safe merely because it exists. A crossing's condition and surrounding road environment matter.

### 6.2 Safer route recommendations

Route recommendations should consider more than the shortest distance. Relevant factors include:

- Whether a verified designated crossing is available.
- Distance and additional walking time.
- Sidewalk or walkway continuity.
- Accessibility for people with mobility limitations, older adults, caregivers and people carrying loads.
- Lighting and visibility information, where reliable.
- Reported obstructions and facility condition.
- Data freshness and confidence.

If the app cannot verify a crossing or route segment, it must say so rather than inventing certainty. A route recommendation is guidance, not a guarantee of safety.

### 6.3 Local usability

The product should be designed for varied data access, devices and literacy levels:

- Keep the core experience lightweight and mobile-first.
- Provide essential safety information in a low-data format.
- Consider offline access to previously downloaded guidance and route information.
- Use clear language, icons and short instructions.
- Consider English, Twi, Ga and Ewe as initial language options, subject to translation review and user testing.
- Test with different age groups and people with disabilities.
- Ensure voice features, if introduced, are optional and do not create distraction at the roadside.

### 6.4 Community reporting

Users could report:

- Damaged or missing crossing markings.
- Broken pedestrian signals.
- Poorly lit or obstructed footbridges.
- Blocked or discontinuous walkways.
- Unsafe access ramps or steps.
- Other pedestrian infrastructure concerns.

Reports should include a location, category, optional description and optional image. Personal information should not be collected unnecessarily. Reports need moderation, verification and a clear status so that unverified reports are not presented as confirmed facts.

## 7. Proposed phased roadmap

### Phase 1 — Research-backed MVP

Prioritise a small set of functions that can be built and evaluated:

1. Basic onboarding and a short baseline behaviour questionnaire.
2. Safety education and a practical crossing routine.
3. A small directory of **field-verified** crossing facilities for the pilot area.
4. Basic safer-route guidance using only verified information.
5. A phone-away reminder before the crossing.
6. Optional post-crossing self-check-in after reaching a safe place.
7. A simple progress view that clearly labels self-reported data.
8. A basic facility-problem reporting workflow, if moderation and follow-up can be arranged.

The MVP should not depend on automated detection of a crossing event. GPS traces or a button press alone cannot establish that a person crossed safely or used a designated crossing.

### Phase 2 — Behaviour support

- Personalised safety goals.
- Context-appropriate pre-journey reminders.
- Learning scenarios based on common road situations.
- More detailed feedback and progress summaries.
- Improved language and accessibility support.
- Community or institutional campaigns with appropriate safeguards.

### Phase 3 — Expansion and evaluation

- Expanded, maintained crossing-facility dataset.
- Stronger partnerships with local authorities, schools, universities and community organisations.
- Moderated infrastructure reporting and issue tracking.
- Research dashboards using aggregated, privacy-conscious data.
- Further evaluation across different neighbourhoods and user groups.

## 8. Pilot research and evaluation plan

The pilot should test whether CrossRight can improve the target behaviour in a defined setting. It should not attempt to prove that an app alone reduces road deaths.

### 8.1 Select and audit a pilot site

Potential locations for initial assessment include:

- Madina–Adenta corridor.
- Kwame Nkrumah Circle.
- University of Ghana, Legon.

These are **candidate locations only**, not approved or confirmed study sites. Final selection should follow a site audit, permissions, feasibility assessment and consultation with relevant stakeholders.

A university environment may offer a manageable initial pilot. A high-traffic corridor may provide a more complex real-world test but would require stronger safety procedures and permissions.

### 8.2 Baseline assessment

Before introducing the intervention:

- Identify and document the available crossing facilities.
- Record their condition, accessibility, lighting and obstructions.
- Conduct structured observations at selected locations and time periods.
- Record the number of observed pedestrian crossing events and how many use the relevant designated facility.
- Conduct short interviews or questionnaires to understand why people use or avoid facilities.

The observation protocol must define what counts as an eligible crossing event and what counts as use of a designated facility. Observers must work from safe positions and must not interfere with pedestrians or traffic.

### 8.3 Intervention

Introduce CrossRight to the intervention group. Provide onboarding and demonstrate:

- How to identify a verified crossing.
- How to plan before reaching the road.
- Why the phone must be put away before crossing.
- How to use optional post-crossing check-ins.
- How to report facility problems.

### 8.4 Post-intervention assessment

Repeat observations using the same definitions, site boundaries and comparable time periods. Where feasible, compare the intervention site or group with a comparable site or group that did not receive the intervention during the same period.

### 8.5 Primary outcome

The primary outcome should be the **proportion of eligible observed pedestrian crossing events in which pedestrians use the designated crossing facility**.

Calculation:

Designated crossing use (%) = (Observed eligible crossings using the designated facility / All observed eligible crossing events) × 100

Secondary measures may include:

- User knowledge before and after the intervention.
- Reported confidence in identifying designated crossings.
- Self-reported use of route guidance and safety reminders.
- App usability and task-completion rates.
- Number and type of infrastructure issues reported.
- Retention of safer crossing intentions at follow-up.

Downloads, registrations and app sessions are product-usage measures; they are not evidence of safer pedestrian behaviour by themselves.

### 8.6 Research ethics and privacy

- Obtain the required institutional ethics approval and site permissions before collecting research data.
- Explain the study and obtain informed consent for surveys, interviews and app participation.
- For observations, follow the ethics committee's requirements for public-space observation and privacy.
- Avoid collecting names, phone numbers, identifiable images or precise movement histories unless essential, justified and approved.
- Prefer anonymous counts and aggregated results.
- Define retention, access control and deletion procedures for any collected data.
- Do not use location tracking as a substitute for informed consent.
- Do not expose participants to traffic risk for the sake of testing.
- Make it clear that participation is voluntary and does not guarantee personal safety.

## 9. Data quality and trust

CrossRight's usefulness depends on the quality of its crossing-facility data. A map populated with inaccurate or outdated facilities could create false confidence.

Recommended data rules:

1. Every crossing record should have a source and verification date.
2. Unverified user reports must remain visibly unverified until reviewed.
3. Records should have a review or expiry process.
4. Operational details such as signal status must not be inferred from facility presence.
5. The app should show when information is incomplete or stale.
6. A responsible organisation or project team must be identified for maintaining the dataset.
7. Safety-critical reports should be escalated through an agreed process; the app must not imply that a report has been resolved until confirmed.

## 10. Stakeholders and collaboration

Potential stakeholders include:

- Pedestrians and local community members.
- People with disabilities and accessibility advocates.
- Schools and universities.
- Metropolitan and municipal assemblies.
- National Road Safety Authority (NRSA).
- Department of Urban Roads and other relevant road authorities.
- Ghana Police Service and relevant traffic-safety stakeholders.
- Researchers and road-safety organisations.

CrossRight should seek expert review of safety guidance and establish a realistic process for verifying facility data and forwarding infrastructure reports. It should not imply formal endorsement or integration with any agency without an agreement.

## 11. Current prototype versus proposed capabilities

The current repository prototype is a front-end demonstration. It includes a landing page, crossing guidance, safety lessons, a demonstration check-in/progress interaction, placeholder reminders and a community challenge placeholder.

The following are **not yet implemented as production capabilities**:

- A verified, maintained crossing database.
- Live GPS or map-based discovery.
- Real route computation.
- User accounts or a backend.
- Persistent user progress and analytics.
- Push notifications.
- Verified report moderation and agency workflows.
- Independent proof that a pedestrian used a designated crossing.

The prototype's sample crossings and progress indicators must be described as illustrative. They must not be used to make real-world safety claims.

## 12. Key risks and mitigations

| Risk | Mitigation |
|---|---|
| Incorrect or outdated crossing data | Field verification, source attribution, review dates and visible uncertainty. |
| App distracts pedestrians | Enforce phone-away interaction; no required phone use while crossing. |
| Unsafe route recommendation | Use verified data, include limitations and avoid claiming a route is guaranteed safe. |
| Infrastructure is inaccessible or poorly maintained | Assess usability and accessibility; do not blame pedestrians for non-use. |
| Rewards encourage risky behaviour | Reward preparation, learning and responsible reporting—not speed or crossing volume. |
| Self-reports are mistaken for proof | Label self-reported data clearly and evaluate behaviour through an appropriate independent method. |
| Sensitive location or identity data is collected | Data minimisation, consent, access controls and retention limits. |
| Reports are not acted upon | Establish moderation and referral arrangements before promising follow-up. |

## 13. Immediate next steps

1. Review this direction with the project supervisor.
2. Confirm the research scope and refine the research question.
3. Select one feasible pilot area after a field assessment.
4. Identify the target users and conduct formative interviews.
5. Create a crossing-facility audit checklist and observation protocol.
6. Define the minimum data model for verified crossing facilities.
7. Update the prototype so every example location is clearly labelled as demonstration-only.
8. Build the MVP around verified local data and the phone-away principle.
9. Obtain permissions and ethics approval before formal research data collection.
10. Evaluate the primary behaviour outcome before expanding features.

## 14. References

1. Accra Metropolitan Assembly. (2025). *Accra Road Safety Report, 2024*. The report uses 2024 police data and provides Accra-specific road-crash and road-user findings.  
   https://www.ama.gov.gh/documents/Accra_Road_Safety_Report%2C_2024_Final.pdf

2. Ojo, T. K., Appiah, A. B., Obiri-Yeboah, A., et al. (2022). *Structural equation modeling of pedestrian behavior at footbridges in Ghana*. International Journal of Injury Control and Safety Promotion.  
   https://doi.org/10.1080/17457300.2022.2081984  
   University of Ghana repository record: https://ugspace.ug.edu.gh/items/9be88f3b-817f-4533-9527-15d203755055

3. Damsere-Derry, J., & Bofah, N. A. (2023). *Road safety benefits and challenges associated with pedestrian footbridge patronage along the Madina-Adenta highway*. Urban, Planning and Transport Research, 11(1).  
   https://doi.org/10.1080/21650020.2023.2193240  
   CSIR-BRRI publication page: https://www.brri.org/publications/2023-publications/refereed-journals/road-safety-benefits-and-challenges-associated-with-pedestrian-footbridge-patronage-along-the-madina-adenta-highway

---

**Document note:** This is a planning and research document, not an official road-safety standard or a substitute for professional traffic-engineering advice. Statistics are attributed to their specific studies and geographic scope. Proposed product capabilities and pilot sites remain subject to validation.
