# Templates

The email templates of the account. `templates.php` only lists them; there is
no call to create, change or delete a template.

| Operation | Method | Endpoint |
|---|---|---|
| [List templates](#list-templates) | `GET` | `/api/templates.php` |

---

## List templates

```
GET /api/templates.php
```

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `sort_by` | `name` | `name`, `created_at` or `modified_at`. |
| `sort_order` | `asc` | `asc` or `desc` — **lowercase only**: `DESC` answers HTTP `422`. |
| `limit` | `1000` | Records per page, capped at 1,000; `0` returns all. |
| `page` | `0` | Page number, **0-based**. |

### Request

```bash
curl -X GET -u "${USERNAME}:${PASSWORD}" \
  "https://${SUBDOMAIN}.sendsmaily.net/api/templates.php?sort_by=modified_at&sort_order=desc&limit=20"
```

### Response

A JSON array:

| Field | Description |
|---|---|
| `id` | Template identifier — what `template_id` takes in [Launch a campaign](campaigns.md#launch-a-campaign). |
| `type` | The editor the template was made in. |
| `name` | Template name. |
| `created_at` / `modified_at` | RFC 3339 with offset, or `null` when unknown. |
| `preview_url` | `https://{subdomain}.sendsmaily.net/template/preview/id/{id}` |

A bad `sort_by`, `sort_order` or a negative page answers HTTP `422` with
`{"code":203,"message":"Invalid data submitted - …"}`; a method other than `GET`
answers HTTP `405`.

---

*Based on <https://smaily.com/help/api/>, with parameters and answers
verified 2026-12-03.*
