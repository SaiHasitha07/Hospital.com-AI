# Hospital.com | Competitor analysis

[Overview](../README.md) · [Product requirements](PRD.md) · [Customer journey](CUSTOMER_JOURNEY.md) · [Market research](MARKET_RESEARCH.md)

## What does “open” tell Ravi?

Ravi recently moved to Bengaluru. While helping a roommate late at night, he finds a nearby hospital marked “Open 24 hours.” A friend recommends it, but Ravi still has a question. **When did the hospital last confirm that the specific service he needs was available?**

Hospital.com explores whether showing the source and time of each update helps people recognise what remains uncertain. The prototype uses fictional data. In a real emergency, contact local emergency services.

## How people look for answers

The project presentation identifies five types of competing services. Ravi’s journey adds two everyday alternatives. The table compares the tasks people use them for. Specific features may vary by provider and city.

| Alternative | Why Ravi might use it | What he still needs to establish |
| --- | --- | --- |
| Google Maps | Find nearby hospitals and compare travel times | Do the displayed hours apply to the emergency department? |
| Practo | Find a specialist or check appointment slots | Is the specialist physically present for unscheduled care? |
| Justdial | Find contact numbers for several facilities | Which number reaches the relevant department after hours? |
| Hospital apps | Check information directly from a provider | How recently did each facility update its information, and can Ravi compare across networks? |
| Telemedicine apps | Speak to a clinician remotely | If in-person care is needed, which facility has confirmed the required service? |
| WhatsApp groups and neighbours | Ask someone who knows the area | How recent is their experience, and did they use the same service? |
| Direct hospital calls | Ask staff about a specific requirement | Which details did staff confirm, and when? What remains unknown if nobody answers? |

## Where Hospital.com could help

**Prioritise the distinction between opening hours and service readiness.** A map already helps Ravi find a nearby facility. The proposed comparison screen should make it easy to see exactly what each hospital reported and when.

Consider a fictional exercise at 11 pm that requires an on-site specialist. Assume all other requirements are met.

| Facility | Simulated travel time | Staffing report | Expected display under the proposed rules |
| --- | ---: | --- | --- |
| A | 6 min | Building open, staffing update expired | Unknown · exclude from ranking |
| B | 9 min | Specialist confirmed on call only | On call · exclude from ranking |
| C | 14 min | Coordinator confirmed specialist on site at 10:55 pm, report still valid | Eligible · show source and timestamp |

If C’s report expires, the screen should say **“No verified match in this simulation”**. An eligible result never guarantees admission.

The main dependency is hospital participation. If staff cannot keep reports current across shifts, the comparison may frequently return no matches. Measure that rate before expanding coverage. Keep paid placement out of emergency rankings.

## How to test the idea

Use two fictional interfaces with the same underlying records. One shows a conventional list with opening hours and travel times. The other adds service status, update times and reasons for exclusion. Give participants matched scenarios in alternating order, including one where no facility qualifies.

| Measure | How to calculate it |
| --- | --- |
| False confirmation rate | Trials where a participant treats an unverified service as confirmed divided by all trials containing an unverified service |
| Correct no-match rate | Correctly identified no-match trials divided by all no-match trials |
| Decision time | Median time from displaying the scenario to a correct answer, reported alongside the error rate |

If the proposed screen speeds up decisions but increases false confirmations, revise the status labels and repeat the study. This exercise tests interface comprehension. It cannot establish clinical outcomes or superiority over a live competitor.

## Evidence and limits

The source is the IIT Madras ID5101 *Hospital.com* customer discovery presentation. Slides 3 and 26–28 describe current behaviour, slide 44 outlines the proposed verification process, and slides 45–47 cover competitive positioning. The fictional comparison and study design are proposed additions. Current competitor features and performance have not been independently audited.
