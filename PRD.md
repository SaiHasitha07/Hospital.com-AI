# Hospital.com | Product requirements document

**Owner** Sai Hasitha Kummari · **Status** Draft for simulated usability testing  
[Product overview](../README.md) · [Bolt prototype](https://hospital-emergency-c-v44r.bolt.host/)

> [!WARNING]
> All hospitals, availability and travel estimates are fictional. Do not use the demo for real care or navigation. In an emergency, contact local emergency services.

## Decision to make

**Can a newcomer tell which nearby hospital is open, staffed and ready for a specific emergency, and recognize when the information is insufficient?**

A listing marked “open 24 hours” can still leave three questions unanswered. Is the emergency department accepting patients? Is the relevant doctor present or only on call? How recently did someone check capacity? The next prototype should answer those questions on one screen before optimizing for speed.

## Users and problem

The initial consumer market is **relocated working professionals and students in Bengaluru, Hyderabad and Chennai**, especially people living in paying guest accommodation (PGs), hostels and shared flats.

**Primary persona · Ravi, 24–34.** Ravi recently moved to a metro for work. One night his roommate needs help. Maps and directories disagree, calls go unanswered and Ravi has no local doctor to ask. In the usability exercise, he needs to identify what is known about each facility without interpreting medical symptoms.

**Secondary user · A student living away from family.** The student may discover the service through a hostel group and need to use it immediately without creating an account. Roommates, hostel administrators and employer onboarding teams can introduce the product before an emergency.

**Operational partner · Hospital coordinator.** A coordinator would confirm service status, correct discrepancies and own the update schedule. The product depends on hospitals being willing and able to maintain these records.

## Current prototype and proposed journey

The [Bolt prototype](https://hospital-emergency-c-v44r.bolt.host/) demonstrates a three-step comparison using simulated data. The six-step manual baseline in the case study describes a workflow. Time savings still need measurement.

| Step | Current demo | Proposed experience to test |
| --- | --- | --- |
| 1. Describe | Enter a sample emergency category and location | Open emergency mode without login. Offer location permission or manual entry. Use preset locations in research. |
| 2. Compare | Inspect ranked hospitals and explanations | Show one eligible result plus up to three eligible backups, with service readiness, staffing, capacity and update time. |
| 3. Act | Preview navigation | Test call and direction controls in a sandbox. Make uncertainty visible before any action. |

The longer customer journey starts with a search, peer recommendation or institutional introduction. After first use, test whether saved facilities, routine appointments and wait-time information bring people back. Referrals and premium upgrades remain hypotheses.

## Ranking and verification

The demo weights proximity at 30%, emergency capability at 25%, bed availability at 20%, travel time at 15% and suitability at 10%. These assumptions have no clinical validation. Distance and travel time together carry 45% and may double-count location.

For the next version, check eligibility before scoring. A short trip cannot override a missing required service. Test the additional signals proposed in the deck, including traffic, operational load, specialist coverage and historical update reliability, before assigning new weights.

## Requirements for the next simulated release

P0 items are prerequisites for the proposed supervised study. P1 items support later experiments. These are proposed acceptance checks.

| Priority | User need | Acceptance check |
| --- | --- | --- |
| P0 | Enter quickly | No account or location permission is required. A participant can select a sample location manually and see essential details without scrolling on the target phone. |
| P0 | Recognize simulation | Keep a demo warning visible. Use large, high-contrast controls with text labels. Calls and directions cannot reach real destinations. Collect no patient details or precise GPS data. |
| P0 | Check operational status | Show hospital opening status separately from emergency department readiness. A closed or unverified required service cannot qualify. |
| P0 | Check staffing | Distinguish present, on call, unavailable and unknown for each required specialty. On-call coverage cannot satisfy a scenario requiring on-site staff. |
| P0 | Interpret capacity | Show relevant bed type, reported count, source and update time. Expired or missing data reads “Unknown”. A current zero reads “No beds reported”. Neither confirms availability. |
| P0 | Compare results | Explain the ordering and show alternatives only when eligible. If none qualify, show “No verified match in this simulation” and suppress navigation. Never imply admission is guaranteed. |
| P0 | Correct a discrepancy | A simulated report flags the disputed field for review. Withhold disputed evidence until a coordinator verifies it. Preserve the last verified timestamp. |
| P1 | Maintain records | Test partner API updates, manual checks and reminders. Show load and estimated wait separately from availability. Expire records when the agreed update window lapses. |
| P1 | Test repeat use | Evaluate favorites, appointment booking and routine search filters outside emergency mode. |

**Outside scope** — Diagnosis, symptom checking, ambulance dispatch, telemedicine, electronic medical records and a general hospital review marketplace.

## Worked acceptance scenario

A fictional case requires Service A, an on-site specialist and a currently reported bed. All facilities below are open. Their emergency departments report readiness.

| Facility | Travel | Service A | Specialist | Beds | Expected outcome |
| --- | ---: | --- | --- | --- | --- |
| Cedar | 4 min | No | Present | 6, current | Exclude for missing service |
| Maple | 7 min | Yes | Present | 3, expired | Show unknown capacity |
| Birch | 9 min | Yes | On call | 2, current | Exclude for missing on-site coverage |
| Willow | 11 min | Yes | Present | 1, current | Only eligible simulated match |

**Boundary test** — Change Willow’s count to zero. Show the no-match state. Do not promote a closer facility or reuse an expired count.

## Market and adoption assumptions

The course project estimates **10.2 million × 40% living independently × 75% digitally active ≈ 3.06 million**, rounded to 3 million potential users across the three cities. These are planning assumptions, not measured adoption.

| Annual revenue per user | Illustrative annual consumer opportunity |
| ---: | ---: |
| ₹50 | ₹15 crore |
| ₹75 | ₹22.5 crore |
| ₹100 | ₹30 crore |

The model blends premium subscriptions, advertising and appointment commissions. Hospital partnerships and institutional contracts are excluded from this calculation to avoid double counting. Validate willingness to pay separately. Keep paid placement and subscription status out of emergency ranking.

Start by recruiting hospital partners for data verification. Test consumer discovery through PG and hostel groups, college orientations, employer onboarding and local search. Track the share of invited users who complete a simulated comparison and correctly describe any uncertainty.

## Proposed AI experiment

This optional extension is separate from the deck’s ranking concept. Start with a template such as “Maple lists Service A. Its capacity update has expired, so availability is unknown.” Give the model only the structured fields needed to express the same facts. Keep eligibility, ranking and navigation outside the model.

Reject text that invents capacity, implies admission, changes a number or adds clinical advice. If a claim cannot be checked, display the template. Retain the template unless generated explanations improve comprehension without introducing unsupported claims.

## Measurement and release criteria

The deck proposes a page load under one second, emergency mode under three seconds, identification of an open hospital in under ten seconds and a decision in five to ten seconds. Measure these separately from the start of each task. The proposed 85–95% information accuracy range needs a reference dataset. Compare displayed fields with timestamped partner records and report unknowns separately. An aggregate score cannot excuse a false availability claim.

Use matched fictional scenarios for both the manual comparison and the prototype. Alternate which workflow participants try first. Record task outcomes separately from timing so fast mistakes do not look like improvements.

| Measure | Calculation | Proposed decision rule |
| --- | --- | --- |
| Incorrect eligibility | Count of cases that rank an ineligible facility | Any occurrence blocks progression |
| False availability | Count of stale or missing records shown as available | Any occurrence blocks progression |
| Comprehension | Participants who explain the result and identify unknown data divided by all participants | Aim for at least 90% and report raw counts |
| Comparison time | Median time for correct completions in each workflow | Prefer the faster workflow only if accuracy is maintained |

These are proposed criteria. No pilot results or clinical benefits are claimed.

## Open decisions before a partner pilot

- **Clinical review** — Who approves required capabilities for each scenario and reviews exceptions?
- **Hospital operations** — Who owns the capacity feed, how long is each update valid, and how are outages communicated?
- **Product and privacy** — What minimum data would a partner need to supply, and how can the pilot avoid collecting patient information?

Keep the project in simulation until these questions have owners and the proposed controls have been reviewed. A successful usability study alone cannot establish clinical safety.

## Source and evidence

*Hospital.com*, ID5101 customer discovery presentation, IIT Madras. See pages 14–19 and 26–28 for the audience and journey, 22–24 for market sizing, 29–37 for features and performance hypotheses, and 49–55 for adoption and commercial options. The safety checks, fictional acceptance scenario and AI comparison are proposed extensions for this PRD.
