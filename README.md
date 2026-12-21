# Hospital.com — Emergency Care Access

**Product case study · Healthcare · Hospital search and ranking**

[Explore the Bolt prototype](https://hospital-emergency-c-v44r.bolt.host/) · [Ranking logic](#how-the-ranking-works) · [Pilot plan](#pilot-plan) · [All 11 documents](#case-study-guide)

> [!WARNING]
> This demonstration uses fictional hospitals and simulated capacity, distance and travel data. Never use it to choose a hospital or navigate during a real emergency. Contact local emergency services.

## The product question

A student who has just moved to Bengaluru is helping a roommate late at night. The nearest hospital is listed as open 24 hours. **Does that mean the service they need is available right now?**

Hospital.com explores how students and working professionals living away from family could compare hospitals in an unfamiliar city. This case study builds on the ID5101 customer discovery project at IIT Madras. The Bolt prototype demonstrates a three-step search using fictional records.

## Walk through the prototype

| Step | User action | Product decision |
| --- | --- | --- |
| 1 · Describe | Select a sample emergency type and location. | Start with the context needed to compare facilities. |
| 2 · Compare | Review ranked hospitals and the reason for each match. | Make the trade-offs visible before selection. |
| 3 · Navigate | Select a fictional facility and inspect the navigation step. | Connect the comparison to a clear next action. |

**Try a comparison.** Keep the sample location fixed and change the emergency type. Look at the first two results. Can you tell which factor explains their order?

## How the ranking works

The prototype uses a weighted scoring rule. The weights reflect product assumptions and have not been clinically validated.

| Factor | Weight | Question behind the factor |
| --- | ---: | --- |
| Proximity | 30% | How close is the facility? |
| Emergency capability | 25% | Does it offer the relevant service? |
| Bed availability | 20% | What capacity does the simulation report? |
| Travel time | 15% | How long might the trip take? |
| Suitability | 10% | How well does the facility otherwise fit the scenario? |

**The key trade-off** is that proximity and travel time together carry 45% of the weight. They may count the same advantage twice. A nearby facility could also score well despite lacking an essential service. Before a pilot, I would work with emergency-care professionals to define mandatory capabilities, exclude ineligible facilities before ranking and show unknown availability explicitly.

## What I would change first

**Check eligibility before scoring.** Consider a fictional exercise that requires a specialist on site. The proposed rules would produce the following results.

| Facility | Simulated travel time | Staffing report | Proposed result |
| --- | ---: | --- | --- |
| A | 6 min | Last update expired | Exclude because staffing is unknown |
| B | 9 min | Specialist on call | Exclude because the exercise requires on-site coverage |
| C | 14 min | Specialist confirmed on site | Include if all other requirements pass |

If C’s report expires, the screen should display **“No verified match in this simulation”** and disable navigation. An eligible result cannot guarantee admission.

## Pilot plan

Start with a supervised exercise at one residence in Bengaluru. Give each participant two fictional scenarios, one with an eligible match and one without. Compare the prototype with a manual search and alternate which workflow participants try first.

| Decision | Proposed measure |
| --- | --- |
| Do participants understand the results? | Aim for at least 90% of starters to explain both outcomes and identify what remains unknown. |
| When should testing pause? | Stop if an ineligible facility appears in the ranking, stale or missing data appears confirmed, or a demo control triggers a real call or route. |
| Does the design save time? | Compare median times for correct answers alongside error rates and incomplete attempts. |
| Can staff maintain the listings? | Simulate a shift change and measure expired records and the time needed to resolve disputes. |

These are proposed tests. The project has no measured time savings or clinical outcomes to report.

## Case study guide

| Area | Document | Question it answers |
| --- | --- | --- |
| Discovery | [User personas](docs/USER_PERSONAS.md) | Who needs help comparing facilities? |
| Discovery | [Customer journey](docs/CUSTOMER_JOURNEY.md) | Where does uncertainty enter the search? |
| Discovery | [Competitor analysis](docs/COMPETITOR_ANALYSIS.md) | What can maps, directories and phone calls establish? |
| Product | [Product requirements](docs/PRD.md) | How should the demo handle incomplete information? |
| Product | [Feature prioritization](docs/FEATURE_PRIORITIZATION.md) | Which features must work before testing begins? |
| Product | [Product roadmap](docs/PRODUCT_ROADMAP.md) | What evidence would justify the next phase? |
| Evaluation | [Success metrics](docs/SUCCESS_METRICS.md) | How will the study measure accuracy and comprehension? |
| Evaluation | [Risk analysis](docs/RISK_ANALYSIS.md) | What could go wrong and how should the team respond? |
| Strategy | [Market research](docs/MARKET_RESEARCH.md) | How was the potential audience estimated? |
| Strategy | [Go-to-market strategy](docs/GO_TO_MARKET.md) | How could a local community host the first exercise? |
| Strategy | [Business model](docs/BUSINESS_MODEL.md) | Could hospital reporting tools fund the cost of verification? |

## Market assumptions

The project estimates roughly 3 million potential users across Bengaluru, Hyderabad and Chennai. At ₹75 per user per year, full adoption would imply a consumer market of ₹22.5 crore annually. This scenario assumes every potential user participates. Actual reach and willingness to pay remain untested.

## Proposed AI feature · Plain-language explanations

The current ranking is rule-based. A future experiment would compare fixed explanation templates with AI-generated summaries of the same structured results. The model would only explain supplied factors and data timestamps. It would have no authority to diagnose, triage or change the ranking.

For example, if the bed count is missing, the explanation must say availability is unknown. Reject unsupported claims and fall back to the template. Keep the simpler template if the AI version fails to improve comprehension.

## Author

**Sai Hasitha Kummari** · B.Tech in Civil Engineering, IIT Madras  
[LinkedIn](https://www.linkedin.com/in/hasitha07/) · [GitHub](https://github.com/SaiHasitha07) · [Email](mailto:hasithasweetu@gmail.com)
