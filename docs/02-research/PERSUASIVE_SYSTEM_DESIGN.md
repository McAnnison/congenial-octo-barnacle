# CrossRight Persuasive Systems Design Specification

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose and target behaviour

This document translates Persuasive Systems Design (PSD) into proposed CrossRight features, interaction rules and evaluation criteria. It is intended to prevent persuasive techniques from becoming manipulative, distracting or unsafe.

The target behaviour is **choosing and using an appropriate designated pedestrian crossing facility when one is available, accessible and practical for the journey**. Non-use must not automatically be treated as individual failure: accessibility, location, lighting, security, obstruction, maintenance and route continuity can affect whether a facility is usable.

## 2. Design principles

- Support preparation before the road approach.
- Make verified information understandable and actionable.
- Encourage the phone to be put away before crossing.
- Allow interaction only after the user has reached a safe place.
- Reinforce consistency, learning and responsible reporting—not speed or crossing volume.
- Distinguish verified information from user-submitted reports and self-reported activity.
- Avoid shame, coercion, false urgency and unsupported safety claims.

## 3. PSD categories and feature mapping

### 3.1 Primary Task Support

| PSD principle | Proposed implementation | Acceptance consideration |
|---|---|---|
| Reduction | Clear, short route-preparation flow. | Users understand the next preparation step without unnecessary choices. |
| Tunnelling | Guide destination selection, crossing discovery and pre-journey review. | Guidance ends before crossing; no in-crossing interaction. |
| Tailoring | Filter facility information by accessibility needs where reliable data exists. | Unknown attributes are labelled unknown. |
| Personalisation | Save preferences if accounts/storage are justified. | Preferences are optional and protected. |
| Self-monitoring | Show learning and optional post-journey reflections. | Self-reports are never presented as verified behaviour. |
| Simulation | Scenario-based lessons to practise safer decisions. | Learning occurs away from live traffic. |
| Rehearsal | Practise a crossing decision in a static learning environment. | No rehearsal task while crossing. |

### 3.2 Dialogue Support

| PSD principle | Proposed implementation | Safeguard |
|---|---|---|
| Praise | Acknowledge learning or preparation completion. | No praise for speed or crossing volume. |
| Rewards | Optional recognition for learning or verified community contribution. | No points for crossing while using the phone. |
| Reminders | Brief pre-journey/pre-crossing phone-away reminder. | No notification requiring response during crossing. |
| Suggestion | Offer a verified crossing option before the road approach. | Disclose uncertainty; suggest only when data supports it. |
| Similarity | Use familiar local terminology and reviewed examples. | Avoid stereotypes and unreviewed translations. |
| Liking | Clear, approachable visual design. | Appeal must not obscure safety information. |
| Social role | Present CrossRight as a supportive guide. | Do not imply official or professional authority without basis. |

### 3.3 System Credibility Support

| PSD principle | Proposed implementation | Safeguard |
|---|---|---|
| Trustworthiness | Show source, verification date and status for facility records. | Unverified data is never presented as confirmed. |
| Expertise | Obtain qualified review of safety content. | Identify review status; do not invent endorsements. |
| Surface credibility | Consistent layout, readable typography and clear error states. | Polished design must not imply data certainty. |
| Real-world feel | Provide genuine project contact and report process when available. | Do not fabricate response commitments. |
| Authority | Link to relevant official guidance. | Do not claim CrossRight is an authority. |
| Third-party endorsements | Display only genuine, permissioned endorsements. | No implied partnership or logo use without consent. |

### 3.4 Social Support

| PSD principle | Proposed implementation | Safeguard |
|---|---|---|
| Social learning | General educational examples and community safety tips. | No unsafe live demonstrations. |
| Social comparison | Compare aggregate learning participation, if useful. | No ranking of risky behaviour or individual crossing counts. |
| Normative influence | Evidence-based messages about safe pedestrian practices. | Do not invent claims about what everyone does. |
| Social facilitation | School or community safety campaigns. | Participation is voluntary. |
| Cooperation | Group learning or community infrastructure audits. | Field audits require safe procedures and permission. |
| Recognition | Recognise useful contributions after moderation. | No default public exposure of identity or location. |
| Competition | Prefer cooperative campaigns. | Never reward speed, risky route-taking or crossing volume. |

## 4. Interaction timing and safety states

1. **Planning:** user may search, read, select a destination and inspect route guidance.
2. **Approach/preparation:** app may issue a short reminder to identify the facility and put the phone away.
3. **Crossing:** no required interaction. Do not ask the user to look at the screen, answer a prompt, confirm arrival or collect a reward.
4. **Safe-place/post-crossing:** optional self-report or reflection may be offered after the user reaches a safe location.

The system must not infer that a person has reached a safe place solely from GPS. If the app cannot establish a safe interaction moment, it should defer the prompt until the user voluntarily opens the app later.

## 5. Incentive policy

**Permitted:** recognition for completing an educational module, reviewing a safety checklist before a journey, contributing a report that is subsequently verified, or participating in a community learning activity.

**Prohibited or discouraged:** points for roads crossed, rewards for speed, roadside interaction, leaderboards based on location traces or crossing counts, streaks that pressure unnecessary journeys, or public shaming of people who do not use a facility.

## 6. Measurement

Evaluate PSD features through comprehension, learning-task completion, perceived usefulness and trust, accessibility/usability findings, voluntary use of pre-journey preparation, and independently observed designated-crossing use where the study design supports it.

Engagement metrics alone do not establish behaviour change.

## 7. Design review checklist

- [ ] Does the feature support the target behaviour?
- [ ] Does it avoid blaming pedestrians for infrastructure barriers?
- [ ] Is facility information verified or clearly labelled uncertain?
- [ ] Can required interaction finish before reaching the road?
- [ ] Is there no required interaction while crossing?
- [ ] Does the feature avoid speed and crossing-volume incentives?
- [ ] Is the feature accessible and understandable?
- [ ] Is data collection proportionate and explained?
- [ ] Can the claimed outcome actually be measured?
- [ ] Has the feature been reviewed with representative users?

## 8. Reference

Oinas-Kukkonen, H., & Harjumaa, M. (2009). Persuasive Systems Design: Key issues, process model, and system features. *Communications of the Association for Information Systems, 24*. https://doi.org/10.17705/1CAIS.02428
