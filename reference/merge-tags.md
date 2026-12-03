# Merge tags

Smaily personalizes each email with **Jinja2** syntax — in the **subject**, the
**HTML** and the **text** version alike, for campaigns, A/B tests, automation
messages and [Send message](messages.md#send-message).

> **Verified behaviour (2026-12-03)**

```
Hello {{first_name|default("there")}}!
{% if city == "tartu" %}See you in Tartu.{% endif %}
<a href="{{subscription}}">Unsubscribe</a>
```

The older form `#name#` still works: it is read as `{{name}}`.

---

## Variables

| Variable | Value |
|---|---|
| any contact field | The contact's own and [custom fields](subscribers.md#custom-fields), e.g. `{{first_name}}`. In [Send message](messages.md#send-message), `context` values are added and override them. |
| `email` | The recipient's address. |
| `birthday` | The contact's birthday as `DD.MM.YYYY`. |
| **`subscription`** | **The unsubscribe link** — the recipient's subscription page. Use `{{subscription}}`; there is no `unsubscribe_url` or other alias. |
| `web` | The "view in browser" link. |
| `send_to_friend` | The "forward to a friend" link. |
| `sys.campaign.id` | The sending campaign's id. |
| `random()` | A random whole number. |

The open-tracking pixel and click tracking are added by Smaily; a template
does not write them.

> **Gotcha — a misspelled unsubscribe tag gives a dead link**
> `{{unsubscribe_url}}`, `{{unsubscribe}}` and the like are unknown, so they
> render empty — the email goes out with an unsubscribe link that leads
> nowhere. Always use `{{subscription}}`.

---

## Syntax

- **Output:** `{{variable}}`, `{{object.key}}`.
- **Conditions:** `{% if … %}`, `{% elif … %}`, `{% else %}`, `{% endif %}`,
  with `==`, `!=`, `<`, `>`, `and`, `or`, `not`.
- **Loops:** `{% for item in list %}…{% endfor %}`.
- **Assignment:** `{% set name = … %}`.
- **Filters — only these five:** `default`, `length`, `upper`, `urlencode`,
  `escape`. Any other filter (`lower`, `title`, `date`, `round`, …) is a
  syntax error.

Inside a link's query string or fragment, a variable is URL-encoded
automatically.

> **Note — values are not HTML-escaped**
> A variable's value is inserted as it is. Use `{{value|escape}}` for anything
> a visitor typed. See [Messages → context values](messages.md#send-message).

---

## What happens when a tag is wrong

- **An unknown variable renders as an empty string** — no error, no warning,
  also inside an `if` test.
- **A syntax error stops that message silently.** An unclosed tag, an unknown
  filter or a broken `{% … %}` block means the message is not sent; the API
  call that queued it has already answered `101`, and nothing reports the
  failure. See the [Send message gotcha](messages.md#send-message). Check a
  template with a test send before you use it.

---

## Images

Host images at a URL (the Smaily file manager or your own server) and link
them with `<img src="https://…">`. **Do not embed images** as `data:` URIs or
`cid:` references: Smaily does not attach inline parts to campaign emails, so a
`cid:` image has nothing to show, and many mail clients block `data:` images.

---

*Based on <https://smaily.com/help/api/>; behaviour verified 2026-12-03.*
