# Hospital.com | Feature prioritization

[Overview](../README.md) · [PRD](PRD.md) · [Roadmap](PRODUCT_ROADMAP.md) · [Risk analysis](RISK_ANALYSIS.md) · [Success metrics](SUCCESS_METRICS.md)

**First decision — check eligibility before tuning the ranking.** A shorter travel time cannot make an unverified service available. The next simulated release should let participants recognise when none of the fictional facilities meets the scenario’s requirements.

These priorities describe proposed work. The demo uses fictional data and cannot guide real emergency decisions.

## P0 — Required before the supervised study

All seven requirements must pass. The order below reflects dependencies. For example, the comparison screen needs a way to identify expired and disputed records before it can explain why a facility was excluded.

| Order | User need | Acceptance test |
| --- | --- | --- |
| 1 | Recognize simulation | Keep a warning and high-contrast text controls visible. Check that calls and directions stay in the sandbox and that the demo collects no patient details or precise location. |
| 2 | Enter quickly | Deny location access. A participant can choose a sample location without signing in and see essential details without scrolling on the target phone. |
| 3 | Check operational status | Mark the building open and the required department closed or unverified. Exclude the facility and explain why. |
| 4 | Check staffing | Change a required specialist from on site to on call. Remove the facility when the scenario requires on-site coverage. Label unavailable and unknown separately. |
| 5 | Interpret capacity | Show bed type, count, source and update time. A fresh zero reads “No beds reported”. Missing or expired counts read “Unknown”. Neither satisfies a positive capacity requirement. |
| 6 | Correct a discrepancy | Dispute a required field. Withhold it until a coordinator verifies it, preserving the last verified timestamp. |
| 7 | Compare results | Explain the order of eligible facilities without implying admission. When the last match expires, show “No verified match in this simulation” and disable navigation. |

## P1 — Experiments after the core checks pass

| User need | First experiment | What would change the priority? |
| --- | --- | --- |
| Maintain records | Simulate a shift change using manual updates, reminders and a mock partner feed. Display estimated wait and workload separately from availability. | If reports repeatedly lapse, prioritise the update workflow before expanding coverage. Any expired record shown as available remains a P0 defect. |
| Test repeat use | Compare a saved facility with routine search filters in a second fictional task. Test appointment booking separately outside emergency mode. | Prioritise a feature if participants complete more routine tasks correctly without confusing a saved listing or appointment with current emergency readiness. |

## What can wait?

- **Ranking changes.** Distance and travel time account for 45% of the current score. Compare alternative weights on the same eligible facilities once the eligibility checks pass.
- **AI explanations.** Start with fixed text. Test generated summaries only if participants struggle to interpret the reasons. Retain the template whenever a generated claim cannot be verified.
- **Commercial features.** Keep payment and sponsorship outside emergency eligibility, ranking and safety information.

## If time runs short

Keep the seven P0 checks and reduce the number of fictional facilities. A small test set should still include one eligible match, an excluded nearer facility and a case where the final match expires. Defer integrations and repeat-use features first.

Pause the study for any blocking failure in the [risk analysis](RISK_ANALYSIS.md). Before advancing to the next exercise, aim for at least 90% of participants who start the prototype task to explain both a valid match and a no-match result. Report raw counts alongside the percentage.
