# Field-week readout

**Our state:** A: real people used it

## 1. Is it real?

| Source | Count of `recommendation_shown` | Window | How it was counted |
|---|---|---|---|
| PostHog | 9 | 2026-12-13 | Public dashboard trend. Team filter not confirmed |
| Database | 13 saved crops from 10 accounts | 2026-12-13 from 18:17 | `select count(*), count(distinct user_id) from public.user_crops where created_at >= '2026-12-13 14:17:00+00';` |

**Match:** No. Each saved crop needs a recommendation, so PostHog should not be lower. Likely cause, not confirmed: the live site did not have its PostHog key for part of the window. Counts include team accounts.

## 2. Prediction against reality

**Our prediction from `sprint-2.md`:** none was committed, so there is nothing to compare.

**Did "we are wrong if" fire?** Cannot say: no threshold was written in advance.

## 3. Where people stop

Outside people only, as reported by the team.

| Journey step | Count |
|---|---|
| `signup_completed` | 4 |
| `recommendation_shown` | 4 |
| `crop_saved` | 4 |

**Widest drop:** no one stopped between these steps. The problem seen was an error: 1 of 4 people got one.

## 4. Who is standing at the drop

**The actor:** the system

| Person or group | What reached them | What they did | What they did not do |
|---|---|---|---|
| Outside user A | The live link | Signed up and hit an error | Add a location |

The cause of the error is not confirmed.

**One count that sizes the problem:** in a PostHog sample of 6 requests from 2 accounts, 4 failed.

## 5. What the data refuses to say

| Question | Who we ask | Asked by, and by when |
|---|---|---|
| Why did you not add a location? | Outside user A | Sandro, 2026-12-16 |
| Did you do anything the advice told you to? | Outside users | Sandro, 2026-12-20 |
| Would you come back, and for what? | Outside users | Sandro, 2026-12-20 |

## 6. Claims

**Direction:** outside people can sign up and reach a recommendation. Failed requests are a real problem.
**Not yet:** that the advice is useful to growers. We must ask them first.

## 7. What changes

**Comes off the plan:** new features. Failed requests and weak grounding (6 of 25 passed) come first.
**Goes on:** better UI, better recommendations and a larger crop database.

## 8. Who is next

Numbers asked, delivered and opened were not recorded. Signed up 4, got a recommendation 4. The next person is not chosen and no message has been sent.
