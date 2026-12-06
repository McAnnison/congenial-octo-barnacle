# CrossRight UI/UX Design Specification

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose

This document defines proposed UX principles, primary journeys and interface requirements for CrossRight. It is a design baseline, not a claim that all screens or behaviours have been implemented.

## 2. Design goals

- Help users prepare before approaching a road.
- Make verified crossing information understandable.
- Minimise cognitive load and data usage.
- Support varied literacy, language, age and accessibility needs.
- Clearly communicate uncertainty and limitations.
- Keep the phone out of the user's hands and attention while crossing.

## 3. Core interaction rule

**PHONE DOWN. EYES ON THE ROAD.**

All route inspection, facility review, learning and required choices must happen before crossing. The interface may show a brief pre-crossing reminder to put the phone away. There must be no required screen interaction while crossing. Optional check-in is available only after the user has reached a safe place and voluntarily opens the app.

Do not use GPS arrival detection as proof that the user is safe or has crossed correctly.

## 4. Information architecture

Proposed primary navigation:
- **Home:** clear start point, safety principle and access to core tasks.
- **Find a crossing:** browse verified facilities in the pilot area.
- **Learn:** safety lessons and scenario-based education.
- **My progress:** learning completion and clearly labelled self-reports.
- **Report an issue:** optional infrastructure reporting, only if moderation is available.
- **Settings:** language, accessibility and privacy controls.

Navigation may be simplified for the first pilot. Do not add tabs solely to make the product appear feature-rich.

## 5. Primary user journeys

### Journey A: Prepare for a trip
1. User opens CrossRight before the road approach.
2. User selects a destination or area.
3. App displays available verified crossing options and their status.
4. User reviews the route and limitations.
5. App gives a short reminder: identify the crossing, put the phone away and pay attention to traffic.
6. User does not interact with the app while crossing.

### Journey B: Learn a safer crossing routine
1. User opens Learn in a safe setting.
2. User reads or listens to reviewed educational content.
3. User completes a static scenario or knowledge check away from traffic.
4. App gives supportive feedback without claiming that a quiz guarantees safety.

### Journey C: Optional post-crossing reflection
1. User reaches a safe place.
2. User voluntarily opens CrossRight.
3. User may submit a brief self-report.
4. App labels the entry as self-reported and explains that it is not independently verified.

### Journey D: Report an infrastructure concern
1. User opens the report feature from a safe place.
2. User selects a category and optionally describes the issue.
3. App explains what information is collected and who may review it.
4. Submission is labelled unverified.
5. User can see status only if a real review workflow exists.

## 6. Screen requirements

### Home
- Clear product purpose and primary action.
- Prominent phone-down safety principle.
- No misleading claims about coverage or verified crossings.

### Crossing discovery
- Show only approved pilot data.
- Make facility type, verification status and last-checked date visible.
- Distinguish missing information from a positive condition.
- Provide accessible alternatives or caveats where known.
- Do not call a facility safe solely because it appears on a map.

### Route review
- Show route and crossing information before the user starts or reaches the road.
- State when route coverage is incomplete.
- Avoid turn-by-turn prompts that require attention during crossing.
- Provide a clear end point for phone interaction before the crossing.

### Learning
- Short sections, plain language and practical examples.
- Optional audio or language alternatives after testing.
- Quizzes only in a safe context.

### Progress
- Separate learning progress, self-reported check-ins and independently measured research outcomes.
- Avoid streaks or rewards that pressure unnecessary trips.
- Do not show a personal “safe crossing score” unless scientifically justified and validated.

### Reporting
- Explain that reports are unverified.
- Request only necessary data.
- Avoid requiring photos or personally identifying information.
- State expected response process only if one has been agreed.

## 7. Visual and content principles

- Mobile-first responsive layout.
- Readable typography and scalable text.
- Strong contrast and clear focus states.
- Large touch targets for use before/after journeys.
- Plain language, short instructions and consistent icons.
- Avoid colour alone to communicate verification or danger.
- Use respectful, non-blaming language.
- Keep critical warnings concise and consistent.
- Provide English initially; consider Twi, Ga and Ewe only after translation review and user testing.

## 8. Accessibility

Design and test for:
- Screen-reader labels and semantic structure.
- Text resizing and sufficient contrast.
- Keyboard navigation where applicable.
- Clear focus order and visible focus.
- Alternatives to colour-only indicators.
- Simple language and short task sequences.
- Users with mobility, vision, hearing or cognitive access needs.
- Low-end devices and intermittent connectivity.

Voice/audio must be optional and must not distract users from observing traffic.

## 9. Error and empty states

- No verified crossing found: explain that the dataset has no confirmed result; do not imply none exists in reality.
- Location unavailable: allow manual area search where feasible.
- Stale record: display a re-check warning or suppress route recommendation.
- Network failure: show cached content only with its age/status; otherwise explain the limitation.
- Report submission failure: do not imply that a report was received.
- Incomplete facility attributes: show unknown values clearly.

## 10. Usability evaluation

Test representative tasks:
- Find a verified facility in the pilot area.
- Interpret facility type and verification status.
- Understand route limitations.
- Explain when to put the phone away.
- Find safety education.
- Complete a post-safe-place self-report.
- Identify what a report status means.

Observe task completion, errors, comprehension, accessibility barriers and whether any screen encourages use while crossing.

## 11. Related documents

- ../03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md
- ../02-research/PERSUASIVE_SYSTEM_DESIGN.md
- ../06-quality/TESTING_AND_EVALUATION_PLAN.md
