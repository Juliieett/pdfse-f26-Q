# Privacy Notice
*Last updated: December 13, 2026*

## What we hold

| What we hold | Why | Where it lives | Who can see it | How long |
|---|---|---|---|---|
| `users.id` | Identify each account | PostgreSQL database | Backend administrators | Until account deletion |
| `users.email` | Account identification and communication | PostgreSQL database | Authorized team members | Until account deletion |
| `users.password_hash` | Authenticate users securely | PostgreSQL database | Backend authentication service; not visible to team members in plain text | Until account deletion |
| `guidance_requests.id` | Identify a crop-guidance request | PostgreSQL database | Backend service | Until account deletion |
| `guidance_requests.user_id` | Associate requests with their user | PostgreSQL database | Backend service, authorized administrators | Until account deletion |
| `guidance_requests.question_text` | Process and answer the user's crop question | PostgreSQL database | User, authorized team members, AI provider when processing | Until account deletion |
| `guidance_requests.crop` | Provide crop-specific context | PostgreSQL database | User, authorized team members | Until account deletion |
| `guidance_requests.location_text` | Provide optional local context when the user supplies it | PostgreSQL database | User, authorized team members, AI provider when processing | Until account deletion |
| `guidance_answers.answer_text` | Display generated guidance and retain the conversation | PostgreSQL database | User, authorized team members | Until account deletion |
| `guidance_answers.created_at` | Track when guidance was generated | PostgreSQL database | Backend service, authorized administrators | Until account deletion |
| `guidance_requested.user_id` | Measure which users request guidance | PostHog | Authorized analytics team members | 12 months |
| `guidance_requested.crop` | Understand which crops users ask about | PostHog | Authorized analytics team members | 12 months |
| `guidance_answered.user_id` | Measure AI-feature usage | PostHog | Authorized analytics team members | 12 months |
| `guidance_answered.success` | Measure whether an answer was generated successfully | PostHog | Authorized analytics team members | 12 months |
| `guidance_answered.latency_ms` | Measure response time | PostHog | Authorized analytics team members | 12 months |

### What our AI feature sends outside the product

When a user submits a crop-guidance question, the backend sends the question and the local crop context relevant to the request to the AI provider.

Before sending the information, we remove account email addresses and internal user identifiers. We send only the text necessary to generate or verify the requested guidance.

The provider processes the supplied text to generate a response. We do not intentionally send passwords or payment information.

### How to ask us to delete your data

Users can request deletion by emailing [**privacy@example.com**](mailto:privacy@example.com) with the subject line "Data Deletion Request".

The team will verify the request and delete the user's account, questions, answers, and associated analytics records where deletion is supported.

We aim to complete deletion requests within 30 days. Backups and third-party retention may require additional time.

## The consent line

The exact sentence on our page:

> "I agree to the processing of my crop questions and locally relevant information to provide AI-powered crop guidance. My data may be processed by third-party AI and analytics providers as described in our Privacy Notice."

Location: On the guidance submission page, directly below the send button and before a question is submitted.

Live page: [https://nergi-mu.vercel.app/](https://nergi-mu.vercel.app/)

Status: The live page link is recorded. A team member must verify on the deployed page that the exact consent sentence appears before submission and add a screenshot if required.

## What we checked

We reviewed the two busiest expected flows:

- **Flow 1:** User registration and login.
- **Flow 2:** Crop question submission and AI guidance generation.

| Question | What could happen | Why it is possible today | What we did, or "known gap" |
|---|---|---|---|
| Who could pretend to be someone else? | A person could access another user's account with stolen credentials. | Authentication depends on email and password. | Passwords are stored as hashes. Known gap: multi-factor authentication is not implemented. |
| What could be changed that should not be? | A user could try to alter another user's guidance request or answer. | Incorrect endpoint authorization could allow unauthorized changes. | Known gap: ownership checks must be verified for every request and answer operation. |
| What could someone do and then deny? | A user could deny submitting a question or receiving guidance. | Activity records may not provide a complete audit trail. | We plan to record timestamped PostHog events. Known gap: a complete audit log is not implemented. |
| What could the wrong person see? | A person could read another user's questions or generated answers. | Incorrect authorization or overly broad database access could expose them. | Known gap: access controls and least-privilege database roles require verification. |
| What could be made unavailable? | Excessive guidance requests or large provider payloads could overload the service. | AI requests consume provider capacity and processing time. | Known gap: rate limiting, payload limits, and abuse monitoring require implementation. |
| Who could do more than they are meant to? | A team member could access guidance data that is not required for their role. | Development accounts may have broader database access than required. | Known gap: role-based access and least-privilege permissions need review. |

### Our commitment

We collect information only for operating and improving Nergi. We aim to limit access to authorized team members, avoid unsupported crop claims, and communicate clearly about third-party processing.
