# A/B tests

An A/B test ("split" in the API) is a campaign with two or more versions —
each its own subject, sender and content — sent to one audience. The
`split.php` script lists A/B tests and their statistics (`GET`) and creates
them (`POST`). It mirrors [`campaign.php`](campaigns.md) closely.

| Operation | Method | Endpoint |
|---|---|---|
| [List A/B tests](#list-ab-tests) | `GET` | `/api/split.php` |
| [A/B test statistics](#ab-test-statistics) | `GET` | `/api/split.php?id=...` |
| [Create an A/B test](#create-an-ab-test) | `POST` | `/api/split.php` |

> **Verified behaviour (2026-12-03)** — `split.php` exists, and A/B tests
> share their ids with regular campaigns and workflow sends, so it is where an
> action-log `campaign_id` that `campaign.php` and `workflows.php` do not know
> resolves.

> **There is no winner.** The audience is shuffled and divided **evenly**
> between the versions — with *N* versions, each goes to about 1/*N* of the
> recipients, at that version's own `due`. Nothing picks or sends a winner.
> The winner parameters below (`win_at`, `condition`, `size`) are **required
> and validated, then ignored**: nothing stores or reads them. The Smaily UI
> likewise offers no winner and shows "*N* contacts are in each split".

---

## List A/B tests

```
GET /api/split.php
```

Same filters and sorting as [List campaigns](campaigns.md#list-campaigns):
`status` (`DRAFT`, `PENDING`, `COMPLETED`, `CANCELLED`), `tags`, `sort_by`
(`created_at` or `completed_at`), `sort_order` (`ASC` default, or `DESC`).

| Parameter | Default | Description |
|---|---|---|
| `limit` | `10000` | Records per page; `0` = every A/B test; no upper cap. |
| `offset` | `1` | **Page number, 1-based** (`0` is read as `1`) — named `offset` here, unlike `campaign.php`'s `page`. A `page` parameter is ignored. |

### Response

A JSON array:

| Field | Description |
|---|---|
| `id` | A/B test identifier (same sequence as campaign ids). |
| `name` | Name (the first version's subject). |
| `sections` | One entry per version: `id`, `subject`, `template` (`{id, name, preview_url}` or `"DELETED"`). |
| `tags` | List of tags. |
| `created_at` | `YYYY-MM-DD HH:MM:SS`, Europe/Tallinn. |
| `completed_at` | `""` unless `COMPLETED`. |
| `status` | `DRAFT`, `PENDING`, `COMPLETED` or `CANCELLED`. |

---

## A/B test statistics

```
GET /api/split.php?id={id}
```

Answers a JSON **array, one entry per version**, each with the fields of
[campaign statistics](campaigns.md#campaign-statistics) — `name`, `from
{name, email}`, `reply_to`, `template`, the counts and rates — plus `winner`,
which is always `false`.

| Parameter | Default | Description |
|---|---|---|
| `id` | — | A/B test id. `215` invalid id; `216` not an A/B test. |
| `detailed` | `0` | `1` adds `addresses[]` per version (per-recipient opens, clicks, links). |
| `limit` / `offset` | none | Apply to `detailed` only. Without either, **every recipient** is returned; with one, `limit` is capped at 10,000 and `offset` is a 0-based page. |

---

## Create an A/B test

```
POST /api/split.php
```

Creates an A/B test and launches it, unless `save_as_draft` is `1`.

| Parameter | Required | Description |
|---|---|---|
| `list` | Yes | Segment id or array of ids (`208` if not found). |
| `splits` | Yes | Array of versions, at least one. Each: `subject`, `from` (verified domain, `211`), `from_name`, `reply_to`, `due` (`now` default, or `YYYY-MM-DD HH:MM:SS`), and one of `template_id`, `html_raw`, `html` — as in [Launch a campaign](campaigns.md#launch-a-campaign). |
| `win_at` | Yes | `YYYY-MM-DD HH:MM:SS` (`213` if malformed). Must be **later than every version's `due`** — with `due` omitted, later than now. **Ignored after validation.** |
| `size` | Yes | Non-zero number. **Ignored after validation.** A missing `size` answers code `0`. |
| `condition` | No | `openrate`, `clicks` (default), `views` or `unsubscribed` (`214` otherwise). **Ignored after validation.** |
| `save_as_draft` | No | `1` stores the A/B test as a **draft** and queues nothing; `win_at`, `size` and `condition` are still required. Default `0` launches. |

`split.php` takes no `tags`.

### Response

```json
{ "code": 101, "message": "OK", "id": 1 }
```

Other codes as for [Launch a campaign](campaigns.md#launch-a-campaign),
including `212` for a launch failure.

---

*Verified behaviour, 2026-12-03. Smaily's own pages describe a winner sent
at `win_at`; none is sent.*
