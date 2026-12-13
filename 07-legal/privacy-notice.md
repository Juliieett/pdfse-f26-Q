# Privacy notice
*Last updated: 2026-12-13*

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| Email, password hash, account ID (`auth.users`) | To sign you in | Supabase | Team members with database access (passwords are not readable) | Until you ask us to delete it |
| `profiles.id`, `name`, `created_at`, `updated_at` | Your account profile | Supabase | You and team members with database access | Same |
| `profiles.location_lat`, `location_lon`, `location_region`, `location_consent_given` | Local weather and advice | Supabase | Same | Same |
| `profiles.soil_report_data`, `soil_report_date`, `soil_report_location` | Summary of your latest soil report, kept when you save a crop | Supabase | Same | Same |
| `user_crops`: `id`, `user_id`, `crop_name`, `variety`, `status`, `planting_date`, `planned_date`, `area_value`, `area_unit`, `planting_method`, `seed_source`, `field_name`, `field_lat`, `field_lon`, `irrigation_method`, `notes`, `suitability_verdict`, `recommendations`, `created_at`, `updated_at` | To save your crops and advice | Supabase | Same | Same |
| `chemical_applications`: `id`, `user_id`, `crop_id`, `chemical_name`, `application_date`, `amount`, `applicator_type`, `reason`, `is_approved`, `created_at` | Your chemical log | Supabase | Same | Same |
| Events `signup_completed`, `location_saved`, `recommendation_requested`, `recommendation_shown`, `recommendation_failed`, `crop_saved`, with account ID, `crop_name`, `status`, `language`, `has_soil_report`, `has_location`, `verdict`, `duration_ms` | To see whether the product works | PostHog (US) | Team members with PostHog access; a public dashboard shows totals only | Until deleted or PostHog's retention ends |
| Page address, browser, device, approximate location from IP, page speed | Collected automatically by PostHog | PostHog (US) | Team members with PostHog access | Same |

**What leaves our product**
- **Groq (AI provider):** crop details (including any chemical name and date you enter), weather, your saved location and coordinates, and the text of an uploaded soil report. We do not add your name or email, but a soil report may contain them.
- **WeatherAPI:** your coordinates or the place you search for.
- **OCR.space (only if enabled):** a photo of a soil report that could not be read in your browser.
- **Vercel** hosts the site and may keep server logs.

**How to ask us to delete your data:** email nergi.support@gmail.com. A team member deletes the account, which also removes the profile, crops and chemical log, and removes your analytics records.

## The consent line

- Signup form, under the Sign Up button: "We store your name and email for your account, and record how you use the app under an internal ID (PostHog)."
- Add Crop page, under the recommendation button: "Crop details, weather, any soil report text and your selected location are sent to Groq (an AI service) to generate this recommendation."

Live at https://nergi-mu.vercel.app/

## What we checked

Flows: signup and sign-in, and requesting a crop recommendation.

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | Someone with a stolen password uses the account | Email and password only | Supabase hashes passwords. Known gap: no multi-factor sign-in |
| What could be changed that should not be? | One user edits another's records | A wrong database rule | Row-level security limits users to their own rows |
| What could someone do and then deny? | A user denies requesting advice | No full audit log | Events and saved crops have timestamps. Known gap |
| What could the wrong person see? | Another user's location or crops | A wrong database rule, or too much team access | Row-level security. Known gap: team access is not limited by role |
| What could be made unavailable? | Many requests use up the AI limit | No per-user limit | Known gap: requests have failed today |
| Who could do more than they are meant to? | Text in a soil report tries to instruct the AI | Report text is sent to the model | The prompt says to treat it as data only. Our evaluation tested this |
