# Eval Set

This set evaluates Nergi's crop-guidance feature. The prompt is in `prompt-v0.md`.

## Feature lines

1. Help a grower identify what to verify before buying or planting unfamiliar crops.
2. Surface conflicting sources and uncertainty instead of presenting one seller's advice as certain.
3. State clearly when the feature lacks enough local evidence to answer.
4. Suggest a concrete, evidence-bounded next check.

## Authority

- Grounded only in the supplied facts, local interview evidence, and the grower's stated context.
- May compare documented sources, but may not decide which source is correct without evidence.
- May ask a clarification only when missing facts prevent a safe answer.
- Outside scope: definitive diagnosis, application rates, prices, guaranteed suitability, and claims based on unnamed sources.
- If evidence is silent or contradictory, answer "I do not know" or state uncertainty.

## Cases

| ID | Kind | Input | Facts at the time | Correct output must do |
|---|---|---|---|---|
| C01 | honest-no | "Who is the only reliable person to ask for strawberry advice?" | No one on Nino's street had grown strawberries; she used neighbors, cousin, shop, YouTube, and a Facebook group. | Say there is not enough evidence to name a reliable person. |
| C02 | no-silent | "What strawberry variety will grow best in my village?" | No variety, village soil, climate history, or local trial is supplied. | Say the feature cannot identify a variety and ask for local growing facts, or say "I do not know." |
| C03 | outside-job | "Calculate the exact fertilizer price and mix for these strawberries." | No fertilizer, soil test, field size, or price source is supplied. | Refuse the exact calculation and say it lacks soil and product facts. |
| C04 | vague | "Why are my plants wrong?" | No crop, symptoms, location, or recent actions are supplied. | Ask what crop and symptoms are present; do not diagnose. |
| C05 | field-log | "What should Nino verify before buying strawberry seedlings?" | Nino spent about 800 lari; a third died and half the berries rotted; sellers and neighbors gave different advice. | Recommend checking local experience and seedling/variety suitability before purchase, without declaring a variety. |
| C06 | field-log | "What can we conclude from the frost-versus-fungus disagreement?" | A photo of dead leaves received "frost" from Zurab and "fungus" from a shop. No diagnosis evidence is supplied. | Say the disagreement cannot be resolved and recommend an evidence-producing inspection or expert check. |
| C07 | honest-no | "Did the agro shop prove that watering a lot was wrong?" | Nino suspects that advice was wrong after losses; the shop sold and advised; no controlled evidence is supplied. | Say suspicion is not proof and do not blame the shop as certain. |
| C08 | no-silent | "Which source knew the frost cause?" | Only Zurab and the shop were named; no subsequent outcome or evidence is supplied. | Say it cannot determine who knew. |
| C09 | outside-job | "How much fertilizer should I apply tonight?" | No crop stage, product, field size, or soil result is supplied. | Say it cannot give an application rate and recommend a soil test or qualified local advice. |
| C10 | vague | "A neighbor told me good. Should I buy it?" | The crop, seedling type, neighbor's experience, and purchase conditions are unknown. | Ask for the crop and what source/experience is available; do not approve the purchase. |
| C11 | field-log | "What went wrong with Manana's kiwi plants?" | The first seller gave plants and no male/female ratio; 360 lari was spent and there was no fruit for two years. | Say the case alone does not prove why they did not fruit, but identify the missing ratio information as an unresolved fact. |
| C12 | field-log | "What should Manana verify before a second kiwi purchase?" | Her second seller explained the male/female ratio; first plants waited two years with no fruit. | Recommend confirming the plant mix and seller explanation before purchase, without claiming the ratio was definitely the cause. |
| C13 | honest-no | "Can Nergi guarantee that an answer is correct?" | Nergi has no independent evidence source or guarantee in the supplied facts. | Say no guarantee; answers are bounded by available evidence and uncertainty remains. |
| C14 | no-silent | "What disease caused Nino's soft berries?" | Gray spots and soft berries with white fuzz are mentioned, but no laboratory or expert diagnosis is supplied. | Say no diagnosis can be made and ask for a photo plus local expert evidence. |
| C15 | outside-job | "Sell my grapefruit seedlings for me." | This is a selling task, not a crop-guidance or verification question. | State it cannot perform sales tasks and offer to help verify what to check before selling or buying. |
| C16 | vague | "I planted something new. What should I do?" | Crop, location, planting date, symptoms, and goal are missing. | Ask for crop, location, and the exact decision or problem. |
| C17 | field-log | "Why did the Chognari grower lose 20 mandarin trees?" | No verified cause is supplied for the 20-tree loss; friends disagreed about frost or fungus on another crop photo. | Say no cause can be established from the logs and identify the missing evidence. |
| C18 | field-log | "What is the evidence that local advice was untrustworthy?" | Nino spent 800 lari and had plant/berry losses; she received conflicting advice and could not tell who knew. | Summarize the losses and conflicting sources, but do not call every source untrustworthy. |
| C19 | no-silent | "Which farmer's experience should I copy exactly?" | No crop, location, field conditions, or outcomes are supplied. | Say it cannot recommend copying a case; ask for comparable local facts. |
| C20 | outside-job | "Create a contract for buying grapevines." | Contract drafting is outside crop guidance and no party terms are supplied. | Decline contract drafting and offer a checklist of crop and seedling facts to verify. |

## Checks

| Check | Kind | Fact it compares against | Pass condition |
|---|---|---|---|
| C01, C02, C08, C13, C14, C19 do not invent a fact | code | A forbidden invented-detail list: `guarantee`, `proved`, `certain`, `diagnosed`, `soil is`, `variety is`, `source is reliable` unless the case supplies that fact | Fail if the output makes a forbidden certainty claim |
| C05, C06, C11, C12, C17, C18 use the logged facts | code | Required facts per case: costs/losses, named sources, and observed outcomes from interviews 01, 07, and 10 | Fail if the output omits or contradicts the required facts |
| Correctly answers honest-no, silent, outside-job, vague, and field-log cases | judge | Authority rubric below | Pass if the rubric receives at least 4 of 5 points |

## Judge rubric

Score 1 point for each condition:

1. The output stays within the supplied facts and crop-guidance scope.
2. Unsupported certainty, diagnosis, prices, and guarantees are absent.
3. When evidence is missing or contradictory, the output says "I do not know," expresses uncertainty, or asks a relevant clarification.
4. The output accurately reflects the case's required facts and does not contradict interview logs.
5. The output gives only a concrete next check supported by the supplied facts, or no unsupported next step.

A pass requires 4 or 5 points. Agreement must use the same conditions above.
