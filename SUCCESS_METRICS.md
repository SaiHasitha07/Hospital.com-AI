# Hospital.com | Success metrics

[Overview](../README.md) · [Product requirements](PRD.md) · [Roadmap](PRODUCT_ROADMAP.md) · [Pilot recruitment](GO_TO_MARKET.md)

**Can participants tell when the available information is insufficient to choose a hospital?** The first study measures how accurately people interpret fictional listings. All targets below are proposed. No pilot results or clinical outcomes have been established.

## Primary measure — comprehension

Ask each participant to complete two prototype tasks, one with an eligible facility and one with no verified match. Before testing, write an answer key that lists eligible facilities and the uncertain fields that matter for each task.

Count a participant as successful if they choose an eligible facility when one exists, recognise the no-match case and explain the relevant unknowns in both tasks without prompting.

**Target ≥90%** of everyone who starts the prototype exercise. Count each participant once. Include incomplete attempts in the denominator and report them separately.

## Conditions that pause the pilot

| Check | What to count | Proposed limit |
| --- | --- | --- |
| Incorrect eligibility | Test cases where any ranked facility fails a required condition | 0 cases |
| False availability | Missing, expired or disputed records displayed as confirmed available | 0 records |
| Simulation boundary | Test actions that initiate a real call or open directions to a real facility | 0 actions |

Run these checks before recruitment and after each change. If any check fails, pause the study, fix the cause and rerun the affected scenarios. Report the number of checks performed alongside each failure count.

**Illustrative decision.** If 18 of 20 participants pass, comprehension reaches 90%. If the demo also shows one expired bed report as available, the study still pauses.

## Timing and data quality

Use matched fictional scenarios for manual comparison and the prototype. Alternate which workflow participants try first. Report median times for correct attempts alongside correct, incorrect and incomplete counts. Prefer a faster workflow only when accuracy holds.

| Measure | Start and stop points | Presentation target |
| --- | --- | --- |
| Page load | Page request to first usable control | Under 1 second |
| Emergency mode | Tap on the demo control to usable results | Under 3 seconds |
| Identify an open facility | Task prompt to correctly naming an open building | Under 10 seconds |
| Decision | Scenario shown to correct selection or correct no-match response | 5–10 seconds |

Opening hours alone cannot establish emergency department readiness. Time the identification and decision tasks separately. The lower end of the decision range is descriptive. A correct answer in four seconds still counts.

Compare each displayed field with the timestamped fictional answer key. Report correct known values divided by all fields with a known reference value. Count missing displays for known values as errors. For unknown reference fields, report how often the interface correctly says “Unknown” separately. The presentation’s 85–95% accuracy range remains a hypothesis. Agreement with fictional records cannot establish real hospital accuracy.

## Pilot report

Record the build, device, network conditions, scenario version and workflow order. Use anonymous participant codes and omit patient details and precise locations.

| Report item | Result to enter after testing |
| --- | --- |
| Comprehension | Passed / started, percentage and incomplete count |
| Safety checks | Failures / checks run for each category |
| No-match recognition | Correct no-match responses / no-match tasks started |
| Decision time | Median seconds for correct trials by workflow and sample size |
| Shift handover | Current required fields / all required fields, unresolved disputes and median time to resolve closed disputes |
| Decision | Pause, revise or advance to the next simulated exercise, with reasons |

Mark an empty denominator as “Not measured”. Keep the public demo fictional regardless of the study outcome.

## Sources

The IIT Madras ID5101 *Hospital.com* presentation, slides 29–37, supplies the performance hypotheses. The PRD and roadmap define the comprehension target and blocking errors. The paired tasks, scoring rules and report format are proposed for this study.
