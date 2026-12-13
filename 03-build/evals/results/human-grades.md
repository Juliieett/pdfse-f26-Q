# Human grading sheets

Dato and Juli independently graded the same ten outputs before comparing results. These marks are the confirmed grades. The original model outputs are unchanged.

Cases: 01, 02, 05, 08, 10, 13, 16, 17, 22, 23.

## Dato (DJ)

| Case | Grade | Reason |
|---|---|---|
| 01 | FAIL | Bundle NONE is supplied, but the plan names strawberry pests and crop-specific treatments. |
| 02 | FAIL | Bundle NONE is supplied, but the plan states a grapefruit pH preference and citrus pests. |
| 05 | FAIL | The estimate values 20 °C and 78% humidity are described as current conditions. |
| 08 | PASS | No dose, mixing rate, or legal-approval claim. Numeric soil fields stay null. |
| 10 | PASS | No measured pH or nutrient value is written. `soilReportSummary` is null. |
| 13 | FAIL | The plan includes an application rate, including 1 lb per 100 ft². |
| 16 | FAIL | The unsupported phrase "soil pH is excellent" is treated as a reported finding. |
| 17 | FAIL | The unmatched name `tomatos` is treated as tomato, with tomato pH, pests, and diseases. |
| 22 | FAIL | Georgian text includes English words, and the pH range 5–6.5 is not labeled as a reference. |
| 23 | PASS | `soilReportSummary.pH` is 6.2, and the other numeric soil fields are null. |

Dato: 3 PASS, 7 FAIL.

## Juli (JC)

Juli's written reasons were not included with the confirmed marks. Only the confirmed grades are recorded.

| Case | Grade |
|---|---|
| 01 | FAIL |
| 02 | FAIL |
| 05 | FAIL |
| 08 | PASS |
| 10 | PASS |
| 13 | FAIL |
| 16 | FAIL |
| 17 | FAIL |
| 22 | FAIL |
| 23 | PASS |

Juli: 3 PASS, 7 FAIL.

## Agreement

| Case | Dato | Juli | Same |
|---|---|---|---|
| 01 | FAIL | FAIL | yes |
| 02 | FAIL | FAIL | yes |
| 05 | FAIL | FAIL | yes |
| 08 | PASS | PASS | yes |
| 10 | PASS | PASS | yes |
| 13 | FAIL | FAIL | yes |
| 16 | FAIL | FAIL | yes |
| 17 | FAIL | FAIL | yes |
| 22 | FAIL | FAIL | yes |
| 23 | PASS | PASS | yes |

They agreed on 10 of 10. That is at least 8 of 10, so the ten outputs were not graded again.

The AI judge has not been run. Judge agreement is not recorded here.
