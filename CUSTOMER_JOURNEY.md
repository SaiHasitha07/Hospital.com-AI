# Hospital.com | Customer journey map

[Product overview](../README.md) · [User personas](USER_PERSONAS.md) · [Product requirements](PRD.md)

**Ravi’s decision** — A roommate needs help late at night. Ravi recently moved to the city. Three nearby hospitals appear open, but he cannot tell which one has the required service, an on-site specialist and a current capacity update.

This map adapts the ten stages on page 28 of the IIT Madras ID5101 customer discovery presentation. The stages span the customer relationship. The three steps inside the prototype are **describe, compare and preview navigation**. The emotions, design ideas and follow-up behaviors below are hypotheses to test.

> [!WARNING]
> Use fictional scenarios only. The prototype cannot verify real hospital availability. In an emergency, contact local emergency services.

## 1–3 · Finding a starting point

| Stage | Ravi’s action and touchpoint | Likely feeling and friction | What to test |
| --- | --- | --- | --- |
| 1. Trigger | A roommate asks for help at their shared flat. Ravi reaches for his phone. | Alarm. He has no local doctor to call. | Can he identify the purpose and limits of the demo immediately? |
| 2. Search for options | He checks Maps, Practo and a WhatsApp group, then tries calling facilities. | Frustration. Opening hours and staffing information conflict. | Show hours, emergency department readiness and staffing separately. Ask which facts are still missing. |
| 3. Discovery | He follows a Hospital.com link shared by a hostel manager or found through search. | Cautious interest. He knows the sender but cannot tell when the information was checked. | Compare a shared link with a screenshot. Can he identify the data source and update time? |

## 4–7 · Making a comparison

| Stage | Ravi’s action and touchpoint | Likely feeling and friction | What to test |
| --- | --- | --- | --- |
| 4. Initial evaluation | He scans the first result card for distance, staffing and beds. | Skepticism. A prominent “Open” label could overshadow an expired count. | Ask what “Open” establishes before revealing any explanation. |
| 5. Acquisition | He opens the demo, declines location access and chooses a sample area. | Impatience. A sign-up form or compulsory GPS prompt could end the session. | Can a first-time user reach the comparison without signing in or sharing coordinates? |
| 6. Activation | He selects the sample category and compares Birch with Willow. | Hesitation. Birch is closer, yet Willow ranks first. | Place on-call and on-site labels beside the travel times. Ask him to explain the order. |
| 7. Value realization | He explains the result to his roommate and previews the next step. | Relief if the evidence is clear. A top result can still create false certainty. | Check whether he distinguishes a reported bed from a guaranteed admission. Repeat with no eligible facility. |

### The critical moment

Use the [PRD’s fictional scenario](PRD.md#worked-acceptance-scenario). The task requires Service A, an on-site specialist and a current positive bed count.

- **First round** — Birch is nine minutes away with a specialist on call. Willow is eleven minutes away with a specialist present and one reported bed. Ask “What explains the order of these two results?”
- **Second round** — Change Willow’s count to zero. Maple’s last count of three has expired. Ask “What can you conclude about availability now?”

The proposed interface should show **No verified match in this simulation** in round two and hide the navigation action. A participant who correctly recognizes that no option qualifies has completed the task successfully.

## 8–10 · Returning and sharing

| Stage | Ravi’s action and touchpoint | Likely feeling and friction | What to test |
| --- | --- | --- | --- |
| 8. Repeat use | He revisits a saved facility for a routine appointment. | Familiarity. He may assume yesterday’s status still applies. | Refresh availability independently of saved preferences. Ask him to find the latest update. |
| 9. Monetization | During a routine visit, he considers optional appointment reminders or an ad-free plan. | Caution. He may wonder whether payment changes the ordering. | Test willingness to pay outside the emergency flow. Keep emergency access and ranking independent of payment. |
| 10. Advocacy | He shares the tool with a new resident through the hostel group. | Confidence mixed with responsibility. A screenshot can outlive its data. | Offer a link without patient details or cached counts. Check what the recipient understands on first open. |

## How to evaluate the journey

Use matched fictional cases for the manual workflow and the prototype. Alternate which one participants try first. Include relocated professionals and first-year students. Ask hostel managers to test the sharing step separately.

| Question | Measure | Decision |
| --- | --- | --- |
| Can people explain the ranking? | Count participants who identify the staffing constraint and distinguish unknown from zero, divided by all participants. | Compare with the PRD’s proposed 90% comprehension target and report raw counts. |
| Does the interface misrepresent availability? | Count cases where an expired record appears current or an ineligible facility ranks first. | Pause the study and fix any occurrence. |
| Is comparison faster? | Compare median completion times for correct answers, including correct no-match decisions. Record errors and abandoned tasks separately. | Consider a speed gain meaningful only if accuracy holds. |

The study measures comprehension and task completion. Clinical outcomes, adoption, revenue and time savings remain unverified.
