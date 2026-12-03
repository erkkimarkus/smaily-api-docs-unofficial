# Campaigns

Bulk email sends to one or more segments. The `campaign.php` script lists
campaigns and their statistics (`GET`) and launches new ones (`POST`);
unsubscribes have their own endpoint.

| Operation | Method | Endpoint |
|---|---|---|
| [List campaigns](#list-campaigns) | `GET` | `/api/campaign.php` |
| [Launch a campaign](#launch-a-campaign) | `POST` | `/api/campaign.php` |
| [Campaign statistics](#campaign-statistics) | `GET` | `/api/campaign.php?id=...` |
| [Unsubscribe a recipient](#unsubscribe-a-recipient) | `POST` | `/api/unsubscribe.php` |

---

## List campaigns

```
GET /api/campaign.php
```

Returns campaigns (without `id`, this is the *list*; with `?id=N`, it's
[statistics](#campaign-statistics)).

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `status` | — | Filter by `DRAFT`, `PENDING`, `COMPLETED`, `CANCELLED`. Multiple via `status[]=`. |
| `tags` | — | Filter by tags. Multiple via `tags[]=`. |
| `sort_by` | `created_at` | `created_at` or `completed_at`. Any other value falls back to `created_at` silently. |
| `sort_order` | `ASC` | `ASC` or `DESC` (any case). Default `ASC` = **oldest first**. |
| `limit` | `0` | Records per page. `0` (or less) = **every campaign**; no upper cap. |
| `page` | `1` | Page number, **1-based**: `0` and `1` both return the first page; page *n* holds records `limit×(n−1)+1` … `limit×n`. Used only when `limit` > 0. The list reads no `offset`. |

`status` and `tags` take one value or several (`status[]=…`); an unknown
`status` value is dropped silently. There is no secondary sort key, so campaigns
created in the same second may swap places between pages.

For the newest *N* campaigns:
`?limit=N&page=1&sort_order=DESC`.

### Request

```bash
curl -X GET -u "${USERNAME}:${PASSWORD}" \
  "https://${SUBDOMAIN}.sendsmaily.net/api/campaign.php?status[]=COMPLETED&sort_order=DESC"
```

### Response

A JSON array of campaign objects:

| Field | Description |
|---|---|
| `id` | Campaign identifier. |
| `name` | Campaign name / subject. |
| `template` | `{id, name, preview_url}`. Returns `"DELETED"` if the template was removed. |
| `tags` | Array of tag names (a non-array answers `203`). Tags that do not exist are created. |
| `created_at` | `YYYY-MM-DD HH:MM:SS`, Europe/Tallinn. |
| `completed_at` | An **empty string `""`** unless `status` is `COMPLETED` (not `null`). |
| `status` | `DRAFT`, `PENDING`, `COMPLETED`, or `CANCELLED`. |

### What the list does not contain

> **Verified (2026-08-06, live accounts)**
> `campaign.php` covers **regular campaigns only**. Two kinds of send are missing
> from *both* the list (`limit=0`, no status filter) and the
> [by-id lookup](#campaign-statistics), even though they draw their ids from the
> **same numeric sequence** as regular campaigns:
>
> - **Workflow / autoresponder sends** — resolvable instead via
>   [`workflows.php`](automations.md#list-workflows-undocumented).
> - **A/B split-test campaigns** — listed and read by [`split.php`](ab-tests.md)
>   instead (verified behaviour, 2026-12-03).

Practical consequence: a `campaign_id` you see in the
[action log](action-log.md) is **not** guaranteed to be findable here. Treat
`216 Could not find campaign matching provided ID` as "not a regular campaign",
not as "does not exist", and fall through to `workflows.php` and
[`split.php`](ab-tests.md) before giving up. A/B sends can also be *detected*
in the log — see
[Action log → detecting an A/B send](action-log.md#detecting-an-ab-send).

---

## Launch a campaign

```
POST /api/campaign.php
```

Creates and (unless saved as draft) launches a campaign to one or more segments.

### Required parameters

| Parameter | Description |
|---|---|
| `subject` | Campaign name **and** message subject. |
| `from` | From email address (its domain must be verified — else code `211`). |
| `list` | Segment ID, or array of segment IDs, to send to. |

**Content source** — provide one. If you send several, the first present in
the order `template_id`, `html_raw`, `html` is used and the others are ignored
silently:

| Parameter | Description |
|---|---|
| `template_id` | ID of an existing template. |
| `html` | URL to HTML content (**must be publicly accessible** — else code `209`). |
| `html_raw` | Raw HTML content inline. |

### Optional parameters

| Parameter | Description |
|---|---|
| `from_name` | From name. |
| `reply_to` | Reply-To email address. |
| `due` | Schedule time, `YYYY-MM-DD HH:MM:SS` (Europe/Tallinn). If omitted, sends immediately with a **5-minute grace period**. |
| `tags` | List of tags. |
| `save_as_draft` | `1` stores the campaign as a **draft** and queues nothing, whatever `due` says; a person launches it later in Smaily. Default `0`. |

### Request

```bash
curl -X POST -u "${USERNAME}:${PASSWORD}" \
  -H "Content-Type: application/json" \
  -d '{
        "subject": "Offers of the week",
        "from": "offers@domain.tld",
        "html": "https://domain.tld/path/to/content.html",
        "list": [10, 11],
        "tags": ["offers"]
      }' \
  "https://${SUBDOMAIN}.sendsmaily.net/api/campaign.php"
```

### Response

```json
{ "code": 101, "message": "OK", "id": 1 }
```

The `id` is the new campaign — keep it to pull [statistics](#campaign-statistics).

> **Gotcha**
> Omitting `due` does **not** send instantly — there's a built-in **5-minute grace
> period** before delivery starts. Set `due` explicitly if you need precise timing.

> **Gotcha**
> `html` must be a **publicly reachable URL** at launch time (Smaily fetches it).
> A URL behind auth, on localhost, or returning non-200 fails with code `209`. Use
> `html_raw` or `template_id` if you can't host public HTML.

### Common codes

`101` OK · `204` invalid `from` or `reply_to` · `207` missing parameter ·
`208` segment not found (also for the system segments *unsubscribed* and
*unreachable*) · `209` `html` is not a valid URL · `210` invalid `due` (must be
exactly `YYYY-MM-DD HH:MM:SS`) · `211` unverified From domain · `212` launch
failed. See [Errors](../errors.md).

> **Gotcha — a remote `html` that fails answers `212`, not `209`**
> `209` is only for a value that is not a URL at all. A URL that answers
> anything but `200` fails inside the launch as `212` "Launch failed with error
> - Failed to fetch remote content with HTTP status code …".

---

## Campaign statistics

```
GET /api/campaign.php?id={campaign_id}
```

Returns aggregate (and optionally per-recipient) stats for one campaign.

### Parameters

| Parameter | Required | Default | Description |
|---|---|---|---|
| `id` | Yes | — | Campaign ID. |
| `detailed` | No | `0` | `1` includes per-recipient open/click data in `addresses`. |
| `offset` | No | `0` | Page index (for `detailed`), 0-based; a page is `limit` rows. Negative → code `203`. |
| `limit` | No | `10000` | Rows per page, capped at 10,000 — but **`limit=0` returns every recipient** in one answer. |

### Request

```bash
curl -X GET -u "${USERNAME}:${PASSWORD}" \
  "https://${SUBDOMAIN}.sendsmaily.net/api/campaign.php?id=1&detailed=1"
```

### Response (selected fields)

| Group | Fields |
|---|---|
| Metadata | `name` (the subject), `status`, `created_at`, `completed_at` (`""` unless `COMPLETED`). **No `id`** — keep the one you asked with. |
| Tracking | `google_analytics_tracking`: `{enabled, utm_campaign}` (`utm_campaign` is `null` when unset) |
| Sender | `from`, `reply_to`, template details |
| Delivery | `total_count`, `delivered_count`, `bounce_count` |
| Engagement | `opened_count`, `opened_percent`, `click_count`, `unique_click_count`, `click_percent` |
| Image opens | `view_count`, `unique_view_count`, `view_percent` |
| Actions | `unsubscribe_count`, `complaint_count`, `forward_count` |
| Detailed (`detailed=1`) | `addresses[]`, ordered by email: `email`, `sent_at`, `bounced_at`, `bounce_status`, `opens`, `clicks`, `links[] {href, visit_at, count}` |

> **Note**
> "Opens" here are **image/pixel opens** (`view_*`), distinct from `opened_*`.
> Apple Mail Privacy Protection inflates these — weight clicks higher for real
> engagement.

> **Verified (2026-08-06, live accounts)** — an unknown `id` answers
> **HTTP 200** with an error body:
>
> ```json
> { "code": 216, "message": "Could not find campaign matching provided ID" }
> ```
>
> Same shape for a syntactically fine id that simply isn't a regular campaign
> (a workflow send, an A/B campaign — see
> [what the list does not contain](#what-the-list-does-not-contain)). Branch on
> the body `code`, not on the HTTP status.

### Common codes

`215` invalid campaign ID · `216` campaign not found · `203` negative `offset`.

---

## Unsubscribe a recipient

```
POST /api/unsubscribe.php
```

Unsubscribes a single recipient, attributed to a specific campaign.

### Parameters

| Parameter | Required | Description |
|---|---|---|
| `email` | Yes | Recipient's email address. |
| `campaign_id` | Yes | The campaign ID (returned by [launch](#launch-a-campaign)). The recipient must have been sent this campaign. |

### Request

```bash
curl -X POST -u "${USERNAME}:${PASSWORD}" \
  -H "Content-Type: application/json" \
  -d '{"email": "recipient@domain.tld", "campaign_id": 5}' \
  "https://${SUBDOMAIN}.sendsmaily.net/api/unsubscribe.php"
```

### Response

```json
{ "code": 101, "message": "OK" }
```

Codes: `204` invalid email · `220` the address has no statistics entry for
this campaign, or is not a contact · `201` not a `POST`. A successful call
fires the account's *subscriber opted out* automations.

> **Note**
> To stop mailing someone **without** campaign attribution, set
> `is_unsubscribed: 1` via [create/update](subscribers.md#create--update) instead.

---

*Source: based on <https://smaily.com/help/api/campaigns-3/list-campaigns/>, <https://smaily.com/help/api/campaigns-3/launch-a-campaign/>, <https://smaily.com/help/api/campaigns-3/api-campaign-statistics/>, and <https://smaily.com/help/api/campaigns-3/unsubscribe-a-recipient/>.*
