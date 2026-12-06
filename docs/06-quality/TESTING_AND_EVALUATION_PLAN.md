# CrossRight Testing and Evaluation Plan

**Status:** Draft for review  
**Version:** 0.1  
**Last updated:** 6 December 2026

## 1. Purpose

This plan separates software verification, usability evaluation and behavioural research. Passing software tests does not demonstrate behaviour change; app engagement does not prove safer crossing.

## 2. Testing objectives

- Verify that implemented requirements behave as specified.
- Confirm that no core journey requires phone interaction while crossing.
- Check accuracy, provenance and status display for facility data.
- Assess accessibility, usability and low-bandwidth behaviour.
- Evaluate the intervention using a defensible research protocol.

## 3. Software test levels

### Unit tests
Test individual components and functions, including facility status logic, data validation, language selection, route eligibility rules and report status transitions.

### Integration tests
Test client/API interactions, facility retrieval, permissions, report moderation and approved analytics flows. Verify that unverified data cannot silently enter the verified directory.

### System tests
Test complete user journeys on agreed devices and browsers, including location denied, network unavailable, stale data and empty results.

### Regression tests
Re-run critical safety, privacy and data-integrity tests after relevant changes.

### Security tests
Review authentication/authorisation if accounts are implemented, input validation, access control, secure transport, dependency risks and exposure of location or research data.

## 4. Safety-critical test cases

| ID | Scenario | Expected result |
|---|---|---|
| SAFE-01 | User reviews a route before approaching the road. | Route can be inspected before crossing. |
| SAFE-02 | User reaches the pre-crossing reminder. | Clear phone-away instruction appears before crossing. |
| SAFE-03 | Crossing interaction state is active. | No quiz, check-in, required tap or reward prompt is presented. |
| SAFE-04 | User attempts to submit check-in before confirming safe-place context. | App does not require or encourage a roadside check-in. |
| SAFE-05 | GPS indicates movement/arrival. | App does not treat GPS alone as proof of safe crossing. |
| SAFE-06 | Facility record is unverified. | It is not displayed as a confirmed crossing recommendation. |
| SAFE-07 | Facility status is stale or unknown. | Uncertainty is visible; unsafe certainty is not inferred. |
| SAFE-08 | User sees progress totals. | Self-reported activity is clearly distinguished from verified outcomes. |
| SAFE-09 | Network fails during route lookup. | App displays an honest failure/limitation and does not invent a route. |
| SAFE-10 | Reward mechanism is enabled. | No reward depends on speed or crossing volume. |

All safety-critical tests must pass before a field pilot. Any safety defect blocks release until resolved and retested.

## 5. Data-quality tests

- Facility type is from an approved list.
- Coordinates are valid and checked against the physical site.
- Verified status requires source, date and authorised review.
- Unknown accessibility/lighting/signal status remains unknown.
- User reports remain separate from verified facility records.
- Changes to critical facility attributes are traceable.
- Stale records are flagged or excluded under the agreed policy.

## 6. Accessibility and compatibility tests

Assess text scaling, contrast, keyboard navigation, semantic labels, screen-reader output, touch target size, orientation/responsiveness and performance on representative lower-end devices. Include users with different accessibility needs in formative testing where feasible and ethically approved.

## 7. Usability evaluation

Ask representative participants to complete core tasks in a safe setting. Measure task completion, errors, time where meaningful, comprehension, perceived usefulness, trust and reported barriers. Do not conduct tasks while participants are crossing roads.

## 8. Behavioural evaluation

### Primary outcome
Proportion of eligible observed pedestrian crossing events using the designated crossing facility.

Designated crossing use (%) = (Observed eligible crossings using the designated facility / All observed eligible crossing events) × 100

### Design
A baseline/post-intervention design is proposed. A comparison site or group should be considered if feasible. Use the same operational definitions, site boundaries and comparable observation periods.

### Observation protocol
Define eligible crossing events, facility boundaries, use classification, group handling, ambiguous cases and observer positioning before data collection. Observers must remain in safe locations and must not interfere with traffic or pedestrians.

### Secondary outcomes
Knowledge, confidence, perceived usefulness, app usability, optional self-reported reflections and infrastructure issues. Keep these separate from the primary observed outcome.

### Interpretation
A simple before-and-after change does not establish causation. Account for site changes, weather, traffic conditions, events, enforcement and other external influences where possible. Report sample limitations and uncertainty.

## 9. Test data and environment

Use synthetic or de-identified data for development and automated tests. Do not use real participant records in development environments unless approved and protected. Separate prototype/demo locations from verified pilot records.

## 10. Defect severity

- **Critical:** could directly mislead a pedestrian about a crossing, encourage phone interaction while crossing, expose sensitive data or corrupt verified facility status. Blocks release.
- **High:** breaks a core journey or materially affects accessibility/data integrity. Blocks pilot unless formally risk-assessed and resolved.
- **Medium:** degraded non-critical function with workaround.
- **Low:** cosmetic or minor usability issue.

## 11. Release criteria

- All critical safety tests pass.
- No unresolved critical/high defect affecting safety or privacy.
- Facility dataset has documented verification and ownership.
- User-facing limitations and data status are accurate.
- Required ethics approval and site permissions are in place for research deployment.
- Test evidence, known limitations and rollback plan are documented.

## 12. Related documents

- ../03-requirements/SOFTWARE_REQUIREMENTS_SPECIFICATION.md
- ../05-design/UI_UX_DESIGN_SPECIFICATION.md
- ../02-research/RESEARCH_PROPOSAL.md
- SECURITY_AND_PRIVACY.md
