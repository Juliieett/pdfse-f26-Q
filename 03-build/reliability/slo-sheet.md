# SLO Sheet

| | |
|---|---|
| **The promise, in our user's words** | "When I ask about my crop, I get advice while I'm still there." This is our wording, not a quote. It follows log 01, where the grower could not tell which advice to trust and asked for nothing complicated. |
| **Indicator (how we measure it)** | Share of `recommendation_requested` events followed by `recommendation_shown` with `duration_ms` of 15000 or less. Read in PostHog. |
| **Target and window** | 95% of requests show a recommendation within 15 seconds, over any 28 days. |
| **Error budget** | 5%: at most 1 slow or failed request in every 20. |
| **What we do when the budget is spent** | We stop new features and fix speed or failures first. Sandro decides. |
| **Today, with honest numbers** | On 2026-12-13 PostHog recorded about 20 requests, including team tests. The slowest recommendation shown took 4606 ms. Failures are frequent: in a sample of 6 requests from 2 accounts, 4 failed. We are not meeting the target. |
| **Known risk** | The AI provider's rate limit. In our evaluation run, one request was rejected for exceeding the tokens-per-minute limit. |
