# Hospital.com | Risk analysis

[Overview](../README.md) · [Product requirements](PRD.md) · [Success metrics](SUCCESS_METRICS.md) · [Roadmap](PRODUCT_ROADMAP.md)

**The main risk is false confidence.** A hospital may appear open while the required service remains unconfirmed. The proposed pilot tests whether the interface makes that distinction clear, especially when the last available report expires during a search.

Hospital.com uses fictional facilities and simulated data. Never use the demo to choose a hospital or navigate during an emergency. Contact local emergency services.

## Risks that pause the study

The roles below are proposed responsibilities. Run these checks before recruiting participants and after each change. A single failure pauses the study until the team fixes and retests it.

| Risk | Test with fictional data | Expected behaviour | Proposed owner |
| --- | --- | --- | --- |
| Stale capacity looks current | Expire a positive bed count while the results screen stays open. Repeat with a missing count and a fresh zero. | Expired and missing counts read “Unknown”. A fresh zero reads “No beds reported”. None qualifies when a bed is required. | Data engineer |
| Proximity overrides required care | Give the closest facility a 24-hour listing but an unverified emergency department. Repeat with an on-call specialist when on-site coverage is required. | Exclude the facility before scoring in both cases. | Ranking engineer |
| A disputed record still affects results | Flag the only qualifying facility’s staffing report for review. | Withhold the disputed field, preserve its last verified timestamp and show “No verified match in this simulation”. Disable navigation. | Operations coordinator |
| Demo controls trigger real actions | Inspect call and direction targets in a sandbox, including after a refresh. | The warning stays visible. No control can place a real call or open a real destination. | Test lead |
| The study collects sensitive data | Deny location access and inspect forms, network requests and logs with synthetic inputs. | Sample locations work without an account. No patient details or precise GPS coordinates are collected. | Privacy reviewer |

## Risks to resolve before expanding

| Risk | Evidence to collect | Decision |
| --- | --- | --- |
| Participants interpret a listing as guaranteed admission | Ask each participant to explain one eligible result and one no-match result without prompting. | Review every misunderstanding. If fewer than 90% of starters pass both tasks, revise the labels and repeat the exercise. |
| Reports lapse during shift changes | Rehearse a feed outage. Count expired fields, unresolved disputes and minutes spent correcting records. | Assign a backup coordinator and agree on expiry rules for each field before adding facilities. |
| Distance receives too much weight | Compare the current 45% combined weight for distance and travel time with a travel-time-only variant. Keep eligible facilities fixed. | Review changed rankings before adjusting weights. Keep eligibility independent of the score. |
| Payments influence emergency results | Change only a facility’s sponsorship status and compare its eligibility, position and explanation. | Reject any commercial change that alters these outputs or restricts access to safety information. |
| A generated explanation invents availability | If AI summaries are tested, compare every claim with the underlying fields, including unknown values. | Use the fixed template whenever a claim cannot be verified. Keep the model outside eligibility and ranking decisions. |

## Example incident rehearsal

A fictional facility reports two beds at 10:00 pm. The test record expires at 10:15 pm while the comparison screen remains open. At 10:16 pm it still shows two available beds.

1. **Pause the session.** Tell the participant the result is incorrect and withdraw the affected listing.
2. **Record the failure.** Save the build, scenario ID, simulated time, expected label and observed label. Omit participant details.
3. **Check where the old value persists.** Repeat the test on the results list, detail screen and restored session after a simulated outage.
4. **Verify the fix.** Confirm that all views switch to “Unknown” at expiry, remove the facility from eligible results and restore it only after a qualifying update.
5. **Decide whether to resume.** Record the reviewer, test counts and outcome. Resume only after all blocking checks pass.

The 15-minute interval is a test fixture. Hospital operations and clinical reviewers would need to define appropriate validity periods for each field before any partner pilot.

## Limits of the evidence

A successful exercise shows how participants interpreted the tested scenarios. It cannot establish real hospital availability, clinical safety or improved outcomes. Keep the public demo fictional and review unresolved risks before each [roadmap milestone](PRODUCT_ROADMAP.md).
