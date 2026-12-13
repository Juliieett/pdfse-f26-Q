# Event schema

North star event: `recommendation_shown` (a grower receives a crop recommendation).

| Event | When it fires | Properties | Live |
|---|---|---|---|
| `signup_completed` | A new account is created | none | yes |
| `location_saved` | The user saves a location | none | no |
| `recommendation_requested` | A valid form is submitted | `crop_name`, `status`, `language`, `has_soil_report` | yes |
| `recommendation_shown` | A recommendation appears | `crop_name`, `status`, `language`, `has_soil_report`, `verdict`, `has_location`, `duration_ms` | yes |
| `recommendation_failed` | The request fails | `crop_name`, `status`, `language`, `has_soil_report`, `duration_ms` | yes |
| `crop_saved` | The user saves the crop | `crop_name`, `verdict` | yes |

People are identified by their account ID only. No name, email, coordinates or soil report text is sent in these events. PostHog also collects standard details such as page address, browser and device.
