---
name: mailbeast
description: Use when working with the MailBeast cold-email API (https://api.mailbeast.ai/v1) or its MCP server (https://mcp.mailbeast.ai/mcp) - creating campaigns and sequences, adding leads, connecting sending mailboxes, reading and replying to emails, checking plan usage and campaign analytics.
license: Proprietary
---

# MailBeast API and MCP

MailBeast is a cold-email platform: sending mailboxes with warmup, multi-step
campaigns, a unified inbox for replies, analytics, and Lead Finder for prospect
discovery. Docs: https://developer.mailbeast.ai (full page list: `/llms.txt`).

## Access

- REST API: `https://api.mailbeast.ai/v1/...`, header `Authorization: Bearer mb_live_…`.
  The key decides the workspace - never put an organization id in the path.
- MCP server: `https://mcp.mailbeast.ai/mcp`. AI apps connect by signing in (OAuth -
  the user picks the workspace and read-only or read + write); scripts send the same
  API key as a Bearer header. Never put a key in the URL. It lists only the tools
  the connection's permissions allow.
- API access: the free trial, Pro+, The Beast, or an enterprise contract (`403` otherwise).
- Scopes are `resource:action` (`campaigns:read`, `leads:write`, `emails:send`, …)
  plus wildcards (`campaigns:all`, `all:read`, `all:all`). `apikeys:manage` is never
  covered by a wildcard.
- Rate limit: 120 requests per minute per workspace; `429` carries `Retry-After`.

## Rules that matter

- **Check limits before spending.** `GET /v1/usage` (MCP: `get_workspace`). Sending
  spends `monthly_emails`, and `active_contacts` for a lead emailed for the first time
  this period. A limit hit is `402` with `code: plan_limit_exceeded` and `details`
  naming the limit.
- **Campaigns send from all connected mailboxes** of the workspace by default. To
  send only from specific ones, pass `accounts` with `settings.useAllAccounts: false`.
- **Create, test, then start.** Create the campaign as a draft, read
  `sequence[].variants[].id` from `GET /v1/campaigns/{id}`, send a test with
  `POST /v1/campaigns/{id}/test-email` (12 per day per workspace), then
  `POST /v1/campaigns/{id}/start`. Starting needs at least one lead and a sequence.
- **A/B tests**: a sequence step is `subject` + `body` (one variant A) or `variants`
  (up to 5, lettered A-E in order, leads split evenly between the active ones) - not
  both. A step from `GET` shows variant A as `subject` + `body` too - send only its
  `variants` back. `settings.abTestingOptimization: true` later keeps the best-replying variant.
- **Settings** = the campaign's Settings page: `stopOnReply`, `stopOnBounce`,
  `stopCompanyOnReply` (+ `stopCompanyScope` `workspace` | `campaign` and
  `stopCompanyCategories`: the reply types that stop the company, default all except
  out of office and wrong person), `highBounceAutoProtection`, `skipInvalidEmails` /
  `skipUnknownEmails` / `skipRiskyEmails`, `trackOpens`, `trackClicks`,
  `sendAsTextOnly` / `sendFirstAsText` (exclusive; `sendAsTextOnly` turns tracking and
  `unsubscribeLinkBody` off), `emailProviderMatching`, `unsubscribeLinkHeader`, `unsubscribeLinkBody`,
  `autoBlacklistOnUnsubscribe`, `newLeadsRatio` (0-100), `abTestingOptimization`,
  `hubspotSyncEnabled`, `useAllAccounts`, `keepActiveWhenNoLeads`.
  `keepActiveWhenNoLeads: true` = the campaign stays active when it runs out of leads
  and schedules leads added later automatically (use it for a campaign fed over time);
  default `false` = it completes once every lead got every step. `schedule.endDate` still
  ends it. Set it before the leads run out: the API cannot restart a completed campaign
  (dashboard only) and the flag does not reopen it. `/start` needs at least one lead - an
  empty campaign cannot be started to wait for leads.
- **Campaign tags**: `tags` = campaign tag ids (take them from `tags[]` of any campaign;
  tags are created in the dashboard). Mailbox tag ids are a different set.
- **`PATCH /v1/campaigns/{id}`**: `sequence`, `accounts` and `tags`, when sent, REPLACE
  the existing ones (resend a step's `variants`, without its `subject`/`body`, to keep its
  A/B test). An active campaign's `sequence` can't be replaced - pause it first. `null` =
  field left out, except `schedule.endDate: null` (removes the end date).
- **Schedule**: one window for all `sendingDays` (`sendingMinutesStart`/`End`, minutes
  from midnight in `timezone`, 30-minute step, `1440` = midnight, start before end), or per-day windows via `schedule.intervals`
  (`[{ day: 1-7 (Mon-Sun), startMinutes, endMinutes }]`, 30-minute step, no overlaps
  within a day) - that switches the campaign to `mode: "advanced"` and REPLACES all
  windows; `mode: "simple"` switches back. Read the current one from
  `schedule.mode` / `schedule.intervals`.
  `endDate` = last sending day (until its end in the campaign timezone), then the
  campaign completes; it can't be before `startDate`; `endDate: null` on update removes it.
- **Leads**: 1-100 per `POST /v1/campaigns/{cid}/leads`; deduplicated by email per
  campaign; malformed addresses are counted as `invalid`, not rejected. Every lead
  carries `contactId`, its person in Contacts (`null` for a few minutes for a lead
  not linked yet).
- **Email verification by address** (`all:all` only): for addresses that are in no
  campaign. `POST /v1/email-verifications` with `{ "email" }` answers 200 with the
  verdict (`status`: `valid` / `invalid` / `risky` / `unknown`, plus `subStatus`), one
  credit per verdict, `unknown` free; `503 verification_unavailable` is not charged, retry after
  `Retry-After`. `POST /v1/email-verifications/bulk` with `{ "emails": [1-1000] }`
  answers 202 with `verification.id` (one malformed address rejects the whole request);
  poll `GET /v1/email-verifications/bulk/{id}` no sooner than `pollAfterSeconds`, read
  `results` (`notVerified > 0` = addresses without a verdict, not charged), then
  page `GET /v1/email-verifications/bulk/{id}/results`. Nothing is added to a campaign
  or to Contacts. For a campaign's own leads use the lead verification below.
- **Email verification** (`leads:verify` to start, `leads:read` to read): a campaign
  also emails leads that were never verified (`not_verified`). `POST
  /v1/campaigns/{cid}/leads/verify` with EXACTLY ONE of `ids` (1-1000) or `all: true`
  answers 202 with `queued` (unique addresses) and `verification.id`; then poll `GET
  /v1/campaigns/{cid}/leads/verification` no sooner than `pollAfterSeconds`. Read
  `results`, not only `status`: `completed` with `results.notVerified > 0` left those
  leads unverified. One run per campaign (`409 verification_already_running` with
  `details: [{ verificationId }]` when the run is known); it covers the leads that exist when it starts.
  Leads being verified (`pending`) are held from sending until the verdict; by default
  a campaign then skips `invalid` and `unknown` and still emails `risky`. One credit per
  `valid` / `invalid` / `risky` verdict (`email_validation` in `GET /v1/usage`);
  `all: true` verifies and charges every lead without a verdict. `402` = the balance
  does not cover the selection (nothing started), `503 verification_unavailable` =
  nothing started, retry after `Retry-After`. A verdict belongs to the person: a lead
  linked to its contact (`contactId`) shares it with every campaign with that email. `GET /v1/campaigns/{cid}/leads?verification=…`
  filters leads by verdict (repeat the key for several).
- **Contacts** (`contacts:read` / `contacts:write`): one person per email across all
  campaigns, the same profile everywhere. `POST /v1/contacts` upserts 1-1,000 by email
  without adding anyone to a campaign; `mode` `fill_empty` (default) / `overwrite` /
  `skip` decides what happens to existing people, an empty value never erases, and
  tags are always added to the person's (never removed; `PATCH` replaces them).
  The answer has `results[]` (`email`, `contactId`, `outcome`) and `invalidRows[]`
  (`index`, `reason`). `PATCH /v1/contacts/{id}` needs the `version` you read
  (`409 contact_version_conflict` if it changed); `DELETE` removes the person from
  every campaign (`409 contact_sending_now` + `Retry-After` while an email is going
  out; `409 contact_delete_conflict` may come after some campaigns were left, a retry
  finishes it). A body over 1 MB fails with `413 request_too_large` (split it).
- **Webhooks**: `POST /v1/webhooks` with `url` (https) and `events` (`lead_replied`,
  `lead_status_changed`, `email_sent`, `email_opened`, `email_clicked`, `email_bounced`,
  `unsubscribed`, `campaign_completed`, `lead_entered_subsequence`), optional `campaignId`,
  `leadStatuses`, `includeRepeatReplies`; `GET /v1/webhooks`, `GET|DELETE /v1/webhooks/{id}`.
  `GET /v1/webhooks/samples?event=…` shows the body on the workspace's own data. Answer `2xx`
  within 10 seconds; an event can repeat, dedupe by `id` + `event`; `410` deletes the webhook.
  A webhook is deleted together with the API key that created it. Up to 200 per workspace,
  10 in the free trial (`409` after that).
  Scopes `webhooks:read` / `webhooks:write`: both expose leads and the text of their replies.
- **Subsequences** (follow-up flows of a campaign that start on a lead status, reply,
  open, click or a finished sequence): `GET|POST /v1/campaigns/{id}/subsequences`,
  `GET|PATCH|DELETE /v1/subsequences/{id}`, `/enable` / `/pause` / `/resume`, and
  `POST /v1/subsequences/{id}/leads` (by `leadIds` or `emails` of the campaign). A new
  one is off. A lead is in one at a time, enters each once, leaves the main sequence
  when it enters, and gets the emails from the same mailbox; an empty step `subject`
  replies in the same thread. `settings` = `trigger` / `start` / `sending`, each
  REPLACED when sent. A subsequence id is not a campaign id (`/v1/campaigns/{id}` → 404);
  its emails (`/v1/emails`) carry the main campaign's `campaignId`, the
  lead's id in it and `subsequence: { id, name }`.
  Pro+ and above (`403 subsequences_plan_required`); `409 campaign_busy` → retry shortly.
- **Merge tags are snake_case**: `{{first_name}}`, `{{last_name}}`, `{{full_name}}`,
  `{{email}}`, `{{company_name}}`, `{{job_title}}`, `{{website}}`, `{{linkedin_profile}}`,
  `{{location}}`, custom fields as `{{custom_<field>}}` (lead `customFields.industry`
  → `{{custom_industry}}`), sender `{{senderFirstName}}` / `{{senderLastName}}` /
  `{{senderFullName}}`. Any other tag - including camelCase `{{firstName}}` or a tag
  with spaces inside the braces (`{{ first_name }}`) - renders as EMPTY text.
- **Lead statuses** you may set: `lead_replied_interested`,
  `lead_replied_meeting_request`, `lead_replied_out_of_office`,
  `lead_replied_wrong_person`, `lead_replied_not_interested`,
  `lead_replied_unsubscribed`, `lead_replied_uncategorized`, `lead_converted`,
  `lead_lost`, `blacklisted`. Delivery statuses (`email_sent`, `scheduled`, …) are
  set by the platform. `lead_replied_unsubscribed` stops this campaign for the person,
  `blacklisted` stops every campaign.
- **Mailboxes**: prefer OAuth for Google Workspace / Microsoft 365
  (`POST /v1/accounts/oauth/{google|microsoft}/init` returns a URL the user opens,
  then poll `.../status?state=`). SMTP/IMAP passwords are never returned.
  `failed` / `revoked` mailboxes do not send - `statusMessage` says why;
  `POST /v1/accounts/{id}/resume` re-tests a failed one.
- **Emails**: `GET /v1/emails` has no bodies; `GET /v1/emails/{id}` does. Replies and
  forwards go out from the mailbox that owns the conversation. An automatic reply
  should send `skipUnsubscribed: true`: a person who unsubscribed gets nothing
  (`409 recipient_unsubscribed`).
- **Pagination**: lists return `meta.nextCursor`; pass it back as `cursor`.
- **Retries**: send an `Idempotency-Key` header on writes. A retry with the same key
  and body within 24h returns the original response (`X-Idempotency-Replayed: true`)
  instead of repeating the action. Replies, forwards and test emails answer `503`
  (nothing sent, safe to retry) if duplicate protection is briefly unavailable.
- **Test emails**: `personalization: "lead"` with a `leadId` renders real data;
  `dummy` leaves lead tags empty. Replacing a campaign's `sequence` changes step and
  variant ids - re-read the campaign before `test-email`.

## Errors

Every error is `{ "error": { "type", "code", "message", "status", "requestId", "details"? } }`.
`400 validation_failed` (see `details`), `401 unauthenticated`,
`402 plan_limit_exceeded`, `403 permission_denied` (missing scope or plan),
`404 not_found`, `409 conflict`, `422 idempotency_key_reused`, `429 rate_limited`.
Campaign and subsequence writes may answer `409 campaign_busy` (retry after
`Retry-After`) or `409 campaign_state_changed` (re-read, then retry); subsequence routes
also `403 subsequences_plan_required` and `409 parent_completed` / `family_ended`.
