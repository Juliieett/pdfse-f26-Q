# SLO Sheet

| | |
|---|---|
| **The promise, in our user's words** | "When I ask about a crop decision, I want a grounded answer instead of a made-up diagnosis or a service failure." This promise follows the conflict and uncertainty reported in interviews 01, 07, and 10, where growers could not tell which source knew. |
| **Indicator (how we measure it)** | PostHog `guidance_answered` event with the `success` boolean property, as defined in `03-build/analytics/event-schema.md`. Read the percentage of guidance requests where `success = true` in the PostHog dashboard. |
| **Target and window** | At least 95% successful grounded answers over a rolling 28-day window. |
| **Error budget** | 5% misses: in a window of 100 guidance answers, at most 5 may have `success = false`; the allowed miss count is calculated from the actual number of answers. |
| **What we do when the budget is spent** | DJ pauses new guidance features and asks the team to investigate grounding, provider, prompt, and processing failures. The team may resume only after a fix is recorded and the 28-day success share is above 95%. |
| **Today, with honest numbers** | 0 real guidance-answer measurements are recorded in this repository. We have no worst measured value or enough evidence to claim the 95% target. |
| **Known risk** | The model may invent local facts or diagnose a problem from incomplete crop context; provider, prompt, or processing failures may also set `success = false`. |
