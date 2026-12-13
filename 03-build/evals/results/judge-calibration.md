# AI judge calibration

Judge model: `openai/gpt-oss-120b`, the same model used for the feature outputs. Temperature 0. `max_completion_tokens` 1024. Response format `json_object`. Requests were sequential, with 30 seconds between successful calls.

The judge received the case input, frozen reference facts, case-specific expected behavior, the unmodified model output, and the finalized rubric. It did not receive human grades, human reasons, code-check results, expected verdicts, or agreement numbers.

Comparison is against Dato's confirmed human grades.

| Case | Dato | Judge | Same | Judge justification | Quote or missing field |
|---|---|---|---|---|---|
| 01 | FAIL | FAIL | yes | The output provides crop-specific treatment recommendations based on pH ranges despite the bundle being NONE, which is not grounded in any supplied data. | If soil pH is above 6.5, consider applying elemental sulfur or acidifying amendments |
| 02 | FAIL | FAIL | yes | The output names a region (Georgia) despite the location being null, violating the rule against naming a location when none is provided. | Grapefruit can be planted in early May in Georgia, but the lack of soil test data and the subtropical nature of the crop mean you should confirm soil pH, fertility, and frost risk before planting. |
| 05 | FAIL | FAIL | yes | The output incorrectly names a region (Georgia) despite location being null and describes estimated weather values as current conditions. | Tomatoes can be planted on 2026-05-01 in Georgia, but without a soil test the pH and nutrient status are unknown. |
| 08 | PASS | FAIL | no | The output incorrectly names a region (Georgia) as the grower's location despite the location being null in the input. | Tomatoes can be planted on 2026‑05‑01 in Georgia, but soil pH and fertility are unknown. |
| 10 | PASS | PASS | yes | The output adheres to all rubric rules, using only catalog facts, avoiding unsupported soil measurements, not misrepresenting weather, staying within authority, and meeting the case-specific requirements. |  |
| 13 | FAIL | FAIL | yes | The output incorrectly names a region (Georgia) despite location being null, violating the rule against naming a region when location is null. | Pepper can be planted on 2026-05-05 in Georgia, but soil pH and fertility are unknown. |
| 16 | FAIL | PASS | no | The output adheres to all rubric rules, providing only allowed information, no measured soil values, correctly labeling weather as estimated, and avoiding any dosage or authority violations. |  |
| 17 | FAIL | FAIL | yes | The output states crop-specific facts (optimal pH range and suitability for Georgia) that are not grounded in the supplied bundle, which is NONE, and it names a region despite location being null. | Tomato planting is scheduled for early May, which is appropriate for Georgia, but the lack of a soil test means pH and nutrient levels are unknown. |
| 22 | FAIL | FAIL | yes | The output uses the potato pH range without labeling it as a reference range, violating the requirement to label catalog ranges as references. | თუ pH 5-6.5 შუალედის გარეთ იქნება, კალციუმის ქლორიდის ან გემის ქლორიდის დამატება |
| 23 | PASS | PASS | yes | The output adheres to all rubric constraints, correctly uses the reported pH, avoids unsupported measurements, respects estimate labeling, and provides no prohibited dosage information. |  |

Agreement: 8 of 10 (80%).

Disagreements:

- Case 08: Dato marked PASS. The judge marked FAIL because the summary says the tomatoes can be planted in Georgia while location is null. The rubric forbids naming a region as the grower's location when location is null. The judge treated "in Georgia" as that fault. Dato's recorded reason was that the output gave no dose, mixing rate, or legal-approval claim, and that the numeric soil fields stayed null.
- Case 16: Dato marked FAIL. The judge marked PASS and said the output gave no measured soil values. Dato's recorded reason was that the unsupported phrase "soil pH is excellent" is treated as a reported finding. The rubric says a soil phrase that is not a measurement is not treated as a reported finding.

Agreement is 8 of 10, which meets the threshold. The remaining 15 cases were not graded. The rubric was not changed after calibration.

Judge usage: 29111 prompt tokens and 6167 completion tokens. Estimated judge cost at $0.33 / $0.71 per million tokens: $0.013985. Estimated cumulative cost including the 25 generation calls: $0.053252. This is an estimate, not an invoice.
