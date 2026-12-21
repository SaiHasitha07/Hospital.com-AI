# Hospital.com — Emergency Care Access

**Product case study · Healthcare · Hospital search and ranking**

[Explore the Bolt prototype](https://hospital-emergency-c-v44r.bolt.host/) · [Ranking logic](#how-the-ranking-works) · [Pilot plan](#what-to-test-before-a-pilot)

> [!WARNING]
> This demonstration uses fictional hospitals and simulated capacity, distance and travel data. Never use it to choose a hospital or navigate during a real emergency. Contact local emergency services.

## The product question

**What if the nearest hospital cannot provide the care someone needs?** A map can show distance. A hospital directory can list services. A caller may still need to check whether a facility has the right capability and an available bed.

I mapped a six-step manual search through secondary research and informal interviews, developed three user personas, and compared Google Search, hospital aggregators and emergency helplines. The prototype brings the comparison into three steps. The step count describes the design. Actual time savings still need measurement.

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

## Product strategy

| Decision | Rationale | Assumption to validate |
| --- | --- | --- |
| Start with hospital partnerships | Hospitals are the source of capability and capacity updates. | Partners can keep records current at a manageable cost. |
| Pilot in a limited area | A small network makes it easier to check stale records and missing coverage. | Coverage is sufficient to compare meaningful alternatives. |
| Phase in consumer access | Test comprehension and trust before wider adoption. | Users can distinguish verified information from estimates. |

The illustrative annual total addressable market is **₹15–30 crore** at full adoption. The bottom-up calculation multiplies the target hospital count by assumed annual spend per partner. Both inputs need validation through partner research. This estimate does not represent revenue or signed contracts.

## Proposed AI feature · Plain-language explanations

The current ranking is rule-based. A future experiment would compare fixed explanation templates with AI-generated summaries of the same structured results. The model would only explain supplied factors and data timestamps. It would have no authority to diagnose, triage or change the ranking.

For example, if the bed count is missing, the explanation must say availability is unknown. Reject unsupported claims and fall back to the template. Keep the simpler template if the AI version fails to improve comprehension.

## What to test before a pilot

| Question | Proposed measurement |
| --- | --- |
| Is comparison faster? | Median time to complete the same simulated task with each workflow |
| Do users understand the result? | Share who correctly explain the first match and identify missing information |
| Can the ranking exclude unsafe matches? | Count of top results missing a required capability in clinician-reviewed scenarios |
| Can partners maintain fresh data? | Share of updates within an agreed freshness window and frequency of stale records |

Next steps include clinician review, verified hospital feeds with timestamps, a routing API and supervised testing with fictional scenarios. These are proposed checks and integrations, with no clinical outcomes claimed.

## Project access

Built with **Bolt** using simulated data. This repository documents the product case study. Use the [hosted prototype](https://hospital-emergency-c-v44r.bolt.host/) to explore the workflow.

## Author

**Sai Hasitha Kummari** · B.Tech in Civil Engineering, IIT Madras  
[LinkedIn](https://www.linkedin.com/in/hasitha07/) · [GitHub](https://github.com/SaiHasitha07)
