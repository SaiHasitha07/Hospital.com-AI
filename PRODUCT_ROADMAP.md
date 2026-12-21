# Hospital.com | Product roadmap

[Overview](../README.md) · [Product requirements](PRD.md) · [Customer journey](CUSTOMER_JOURNEY.md) · [Competitor analysis](COMPETITOR_ANALYSIS.md)

**Next milestone — make the demo handle uncertainty correctly.** If the nearest hospital is open but its emergency department status has expired, the interface should explain what is unknown and exclude it from results that require that service.

The current prototype ranks fictional hospitals using proximity, emergency capability, bed availability, travel time and suitability. The phases below are proposed work. The demo cannot guide real care. In an emergency, contact local emergency services.

## 1. Check eligibility before ranking

**Deliverable** — A mobile comparison screen and a repeatable set of fictional test cases. Show each required field’s source and update time. Keep the simulation warning visible, use sample locations and prevent calls or directions from reaching real destinations.

| Test case | Expected behaviour |
| --- | --- |
| The building is open but emergency department status has expired | Show “Unknown” and exclude the facility when emergency service is required. |
| A specialist is on call and the scenario requires on-site coverage | Explain why the facility does not qualify. |
| A current report lists zero beds of the required type | Show “No beds reported” and distinguish this from missing data. |
| A coordinator receives a dispute about required capacity | Withhold the disputed value pending review and preserve the last verified timestamp. |
| The last eligible facility’s report expires | Show “No verified match in this simulation” and disable navigation. |

**Move forward when** all priority-zero checks in the [PRD](PRD.md) pass. Any ineligible facility appearing in the ranking or stale data shown as available blocks progression.

## 2. Test whether people understand the results

**Deliverable** — A supervised study report with raw counts, errors and timings. Recruit relocated students and professionals through one hostel, paying guest residence or employer. Use fictional scenarios and collect no patient information.

Give each participant a manual comparison and a prototype task of similar difficulty. Alternate which comes first. Include a case with no eligible facility. Ask participants to explain the result and identify what remains unknown.

**Move forward when** at least 90% of participants can explain the result and identify unknown information. Report how many succeeded out of everyone tested. Compare median time for correct answers only if accuracy holds. Investigate every false confirmation and repeat affected tasks after fixing the cause.

## 3. Rehearse a hospital shift change

**Deliverable** — A proposed update procedure and a record of a simulated handover. Invite hospital coordinators to practise updating fictional records, resolving a disputed bed count and responding to an interrupted feed.

Track the share of required fields still current after handover, time to correct disputed values and the number of expired values displayed as available. If reports routinely expire, investigate staffing and update frequency before adding facilities.

**Consider a partner pilot only after** clinical reviewers agree on required services, hospital staff assign responsibility for updates and outages, and a privacy review defines the minimum data needed. Keep the public demo fictional. Passing a usability study alone cannot establish clinical safety.

## Later experiments

| Question | Experiment | Decision |
| --- | --- | --- |
| Does location influence the ranking twice? | Compare the current 45% combined weight for distance and travel time with a travel-time-only variant on the same eligible facilities. | Review changed rankings and their causes before revising weights. |
| Can shorter explanations improve comprehension? | Compare fixed templates with generated summaries using identical structured fields. | Keep templates unless comprehension improves without unsupported claims. AI cannot change eligibility, ranking or navigation. |

Expansion to additional cities depends on reliable local updates. Paid placements must never influence emergency rankings.

## Basis for the plan

The IIT Madras ID5101 *Hospital.com* presentation describes the user journey, proposed capabilities and adoption channels on slides 26–37, 44 and 49–55. This roadmap proposes the sequence and draws its acceptance criteria from the PRD. No dates, partnerships or pilot results are confirmed.
