# Experiment 1

**The drop this is about:** recommendation requests that fail.

**Baseline, before any change:** 4 of 6 requests failed (PostHog, 2 accounts, 2026-12-13).

## The bet

| Part | Ours |
|---|---|
| Hypothesis | Requests fail because each one asks the AI provider for more tokens than the per-minute limit allows. |
| Change | Lower the completion limit from 8192 to 6000 with low reasoning effort, deployed 2026-12-13. Watch for 7 days. |
| Metric | Count of `recommendation_failed` against `recommendation_requested` in PostHog. |
| Success threshold | At most 1 failed in every 20, on at least 20 requests. |
| Failure threshold | 4 or more failed in every 20. |
| Decision rule | Success: keep the setting and work on the UI and crop database. Failure: read the function logs and change the model or plan. Fewer than 20 requests: run one more week. |

**Who runs it:** SI · **Starts:** 2026-12-13 · **Ends:** 2026-12-20

**What we will not change while it runs:** the AI model and the request size.

## Run log

- 2026-12-13: change deployed. One test request reported working.

## Result

Not finished.
