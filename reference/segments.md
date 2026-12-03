# Segments

Segments (called "lists" in the API) are saved, rule-based audiences. The
`list.php` endpoint lists and creates/updates them; subscriber listing lives on
`contact.php`.

| Operation | Method | Endpoint |
|---|---|---|
| [List segments](#list-segments) | `GET` | `/api/list.php` |
| [Get a segment's rules](#get-a-segments-rules) | `GET` | `/api/list.php?id=...` |
| [Create / update a segment](#create--update-a-segment) | `POST` | `/api/list.php` |
| [List subscribers of a segment](#list-subscribers-of-a-segment) | `GET` | `/api/contact.php?list=...` |

> **Note**
> "List" and "segment" are the same thing in this API. The numeric `id` you get
> here is what you pass as `list` when [launching a campaign](campaigns.md#launch-a-campaign)
> or [listing a segment's subscribers](subscribers.md#list-subscribers-of-a-segment).

---

## List segments

```
GET /api/list.php
```

Returns all segments in one answer — no paging. **System segments come first**
(such as *All subscribers* and *Unsubscribed*), then the rest by `name`. Only the
system segment *unreachable* is left out. No parameters.

### Request

```bash
curl -X GET -u "${USERNAME}:${PASSWORD}" \
  "https://${SUBDOMAIN}.sendsmaily.net/api/list.php"
```

### Response

```json
[
  { "id": 4, "name": "Women", "subscribers_count": 250 },
  { "id": 5, "name": "Men 40+", "subscribers_count": 48 }
]
```

| Field | Description |
|---|---|
| `id` | Segment identifier. |
| `name` | Segment name. |
| `subscribers_count` | Number of subscribers currently in the segment. |

---

## Get a segment's rules

```
GET /api/list.php?id={segment_id}
```

Returns one segment with its rules:

```json
{ "id": 4, "name": "Women", "subscribers_count": 250,
  "filter_type": "ALL", "filter_data": [["gender", ["Equal", "women"]]] }
```

An unknown id (or *unreachable*) answers **HTTP 404** with
`{"error":"invalid_segment","description":"Could not find segment with ID - …"}`
— not the usual HTTP 200 with a `code`.

> **Note**
> A rule's value is whatever was typed into the rule — it can hold an email
> address or a name. Treat `filter_data` as possibly personal data.

---

## Create / update a segment

```
POST /api/list.php
```

Creates a segment, or updates one if you pass an existing `id`.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | int | No | Segment ID. Include to **update** an existing segment; omit to **create**. System segments cannot be updated (`219`). |
| `name` | string | Yes | Segment name. |
| `filter_type` | `ALL` \| `ANY` | Yes | Combine rules with AND (`ALL`) or OR (`ANY`). |
| `filter_data` | array | Yes | Array of rules — see [rule structure](#rule-structure). |

### Rule structure

Each rule is `[field, [operator, value]]`:

```json
["email", ["EndsWith", "@domain.tld"]]
```

`filter_data` is an array of these rules. `field` is one of the built-in
fields below, `birthday`, or any [custom field](subscribers.md#custom-fields)
(such as `gender` in the examples).

### Built-in fields

> **Verified behaviour (2026-12-03)**

| Field | Kind | Holds |
|---|---|---|
| `email` | text | The address. A rule on it holds personal data. |
| `is_unsubscribed` | `0` / `1` | Whether the contact is unsubscribed. |
| `last_ip` | text | IP address of the contact's last update. |
| `last_method` | text | How the contact was last updated. |
| `last_response_code` | number | Delivery code of the last email (see [delivery codes](../errors.md#delivery--smtp-response-codes-last_response_code)). |
| `last_response_at` | date-time | When the last delivery response came. |
| `created_at` | date-time | When the contact was added. |
| `modified_at` | date-time | When the contact's data last changed. |
| `subscribed_at` | date-time | When the subscription became active. |
| `unsubscribed_at` | date-time | When the contact unsubscribed. |
| `deleted_at` | date-time | When the contact was deleted. |
| `last_open_at` | date-time | When the contact last opened an email. |
| `last_click_at` | date-time | When the contact last clicked a link. |
| `total_opens` | number | Lifetime opens. |
| `total_clicks` | number | Lifetime clicks. |

`birthday` is always available too, stored like a custom field. There is no
built-in language field — an account that segments by language does it with a
custom field.

### Rule values

- A value is always a **string** (another type answers `203`).
- **Dates are absolute**: `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. There is no
  relative form such as "90 days ago" — compute the date when you write the
  rule, and rewrite the rule to move it.
- Text compares **case-insensitively**; a numeric value compares as a number.
- **`LessThan`, `LessThanEqual`, `NotEqual` and `DoesNotContain` also match a
  contact whose field is empty.** `["last_open_at", ["LessThan", "2026-09-04"]]`
  takes contacts who last opened before 4 September 2026 **and those who never
  opened**. `Equal` with `""` matches empty fields.

> **Verified (2026-12-03, live account)** — a segment with the rule
> `["last_open_at", ["GreaterThanEqual", "2026-09-04"]]` (opened on or after
> 4 September 2026) was accepted and stored with its rule.

### Filter operators

| Operator | Meaning |
|---|---|
| `Equal` | Exact match. |
| `NotEqual` | Not equal. |
| `BeginsWith` | Starts with value. |
| `Contains` | Contains value. |
| `DoesNotContain` | Does not contain value. |
| `EndsWith` | Ends with value. |
| `LessThan` | `<` value. |
| `LessThanEqual` | `≤` value. |
| `GreaterThanEqual` | `≥` value. |
| `GreaterThan` | `>` value. |

Every operator works on every field, text, number or date alike.

> **Gotcha**
> Using a field that doesn't exist returns code `217` ("Unknown column in filter
> data"); using an unsupported operator returns `218`; `filter_type` other than
> `ALL`/`ANY`, or a rule value that is not a string, returns `203`; a missing
> `name`, `filter_type` or `filter_data` returns `207`. Create the custom field
> (by writing it to at least one contact) before segmenting on it.

### Request (create)

```bash
curl -X POST -u "${USERNAME}:${PASSWORD}" \
  -H "Content-Type: application/json" \
  -d '{"name": "Women", "filter_type": "ALL", "filter_data": [["gender", ["Equal", "women"]]]}' \
  "https://${SUBDOMAIN}.sendsmaily.net/api/list.php"
```

### Response

```json
{ "code": 101, "message": "OK", "id": 1 }
```

| Field | Description |
|---|---|
| `code` | Status code (`101` = OK). |
| `message` | Human-readable status. |
| `id` | The created/updated segment's ID. |

### Update example

Pass the existing `id` to modify a segment in place:

```bash
curl -X POST -u "${USERNAME}:${PASSWORD}" \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Women (EU)", "filter_type": "ALL",
       "filter_data": [["gender", ["Equal", "women"]], ["country", ["Equal", "EE"]]]}' \
  "https://${SUBDOMAIN}.sendsmaily.net/api/list.php"
```

---

## List subscribers of a segment

```
GET /api/contact.php?list={segment_id}
```

This lives on the subscribers endpoint. Full parameters (`offset`, `limit`,
`fields`), pagination notes, and response shape are documented under
[Subscribers → List subscribers of a segment](subscribers.md#list-subscribers-of-a-segment).

Quick version:

```bash
curl -X GET -u "${USERNAME}:${PASSWORD}" \
  "https://${SUBDOMAIN}.sendsmaily.net/api/contact.php?list=3"
```

Returns a JSON array of subscriber objects, alphabetically by email, paginated in
25,000-record pages via `offset`.

---

## The JSON segment API (`segments.php`, undocumented)

> **Verified behaviour (2026-12-03)** — absent from Smaily's own pages.

A newer script for the same segments, with real HTTP statuses. Every request
— a `GET` too — must send `Content-Type: application/json`, else HTTP `415`.
Failures answer `{"error": "…", "description": "…"}` instead of a `code`; the
plan block answers HTTP `403` with `{"error":"paid_package_required",…}`, not
code `227`.

| Operation | Method | Endpoint | Notes |
|---|---|---|---|
| List segments | `GET` | `/api/segments.php` | `limit` (default and max 100; `0` returns all), `offset` = **row** offset. Ordered by `created_at`. Each item: `id`, `name`, `subscribers_count`, `filter_type`, `filter_data`, `created_at` (RFC 3339). |
| Create / update | `POST` | `/api/segments.php` | Body as [`list.php`](#create--update-a-segment); answers HTTP `200` `{"id": …}`; validation failures HTTP `422`. |
| **Delete** | `DELETE` | `/api/segments.php?id={id}` | Deletes a segment. System segments: HTTP `403`; unknown: `404`; no id: `400`. |

---

*Source: based on <https://smaily.com/help/api/segments/list-segments/>, <https://smaily.com/help/api/segments/create-or-update-a-segment/>, <https://smaily.com/help/api/segments/list-subscribers-of-a-segment/>, and <https://smaily.com/help/api/segments/list-segment-rules/>.*
