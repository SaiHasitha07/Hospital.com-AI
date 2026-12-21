# Hospital.com | User personas

[Product overview](../README.md) · [Product requirements](PRD.md)

**Research question** — What does someone new to a city need to know before they can interpret a hospital listing, and who helps them discover the tool?

The initial audience is relocated professionals and students in Bengaluru, Hyderabad and Chennai. The first two profiles represent people comparing facilities. The third represents a community partner who may introduce the tool before anyone needs it.

These profiles draw on the IIT Madras ID5101 customer discovery presentation. Ravi is the named persona on page 26. The student and manager profiles expand the early adopter segments on pages 40–41. The scenarios and tests below are proposals for research using fictional data.

## 1. Ravi · Relocated professional

**Context** — Ravi, 24–34, moved from a smaller city for work. He shares a flat and has no established local doctor. One evening, he is helping a roommate. A map lists a facility as open, but the phone goes unanswered.

**Goal** — Understand which facility meets the scenario’s requirements and explain the choice to his roommate.

**Current behavior** — Ravi switches between maps, reviews, calls and WhatsApp recommendations. Each source answers a different question. A recent review tells him little about who is on duty tonight.

**Design decision** — Show opening hours, emergency department readiness and specialist presence separately. Put the reason for the ranking beside the travel estimate.

**Usability task** — In the [PRD scenario](PRD.md#worked-acceptance-scenario), Birch is nine minutes away and Willow is eleven. The fictional case requires an on-site specialist. Ask Ravi to explain why Willow appears first.

**Success signal** — He distinguishes on-call from on-site coverage without prompting and can explain why the shorter trip did not decide the result.

## 2. First-year hostel student · First-time user

**Context** — A student living away from home opens a link shared in a hostel group. They know their campus name but are unsure of the street address and prefer to keep location access off.

**Goal** — Compare nearby options without creating an account or sharing precise coordinates.

**Current behavior** — The student asks peers where to go. An older screenshot showing three available beds looks more reassuring than a current listing with no availability.

**Design decision** — Offer a manual location choice on the first screen. Pair each capacity label with a timestamp. Use distinct wording for an expired update and a current count of zero.

**Usability task** — Ask the student to decline location access and select a sample campus. Show Maple’s expired count of three and Willow’s current count of zero. Ask what they can conclude.

**Success signal** — The student completes the search unaided and explains that Maple’s capacity is unknown, Willow reports zero and neither qualifies as a verified match.

## 3. PG or hostel manager · Community partner

**Context** — A manager responsible for 50–200 residents receives repeated questions about nearby hospitals. They can reach the whole building through a messaging group, but a forwarded list may circulate long after it expires.

**Goal** — Give new residents a reliable way to check information while making clear who maintains it.

**Current behavior** — The manager recommends local resources and shares links during onboarding. Residents may mistake a familiar sender for the person who verified the information.

**Design decision** — Test an orientation link that opens the current comparison screen. Show who supplied each update and offer a way to flag discrepancies. Hospital coordinators retain responsibility for verification.

**Usability task** — A resident reports that a listing is inaccurate. Ask the manager to flag the disputed field and draft a short group update without including resident details.

**Success signal** — The manager finds the reporting option, avoids repeating an unverified bed count and identifies who must confirm the correction.

## What to test first

| Priority | Decision | Evidence to collect |
| --- | --- | --- |
| 1 | Can users distinguish missing, expired and zero capacity? | Record each interpretation before explaining the labels. |
| 2 | Can users explain why a farther facility ranks first? | Record whether they identify the required service or staffing constraint. |
| 3 | Can managers share the tool without spreading stale information? | Check whether participants share the link or copy the displayed count. |

Use only fictional facilities and preset locations. Pause testing if the prototype presents an ineligible facility as verified. Record errors separately from completion time so a quick incorrect choice never counts as success.
