---
title: Assignment 11 · Stop Writing Code
---

# Assignment 11 — Stop Writing Code

**Due: before the first session of Unit 5.** · **Effort: about an hour and a half.** ·
**Needs:** [Assignment 10](sessions-and-state.md) finished.

---

## Why This Exists

This assignment is about doing less work, by using the **contrib apps**, the parts of Django you
are allowed to not write. A site needs an About page, a Privacy page, a way to keep old URLs working
when they change, and dates that read like a person wrote them. You could build all of that. Django
already did.

!!! quote "The rule that makes contrib apps safe"

    Code you did not write still runs on your site. Every app you switch on brings its own
    behaviour, its own permissions, and sometimes its own security trade-offs. Read what it does
    before you rely on it.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| `sites` configured with your real domain | `SITE_ID` set; the admin record is correct |
| Flatpages for About and Privacy | Editable in the admin, no code deploy |
| A working redirect for a changed URL | An old URL 301s to the new one |
| `humanize` in templates | "3 days ago" instead of a timestamp |

**Submit:** the repository URL and `docs/contrib-notes.md`.

---

## Part A — Four Apps Already in the Box

### `sites` — you have already met it

Assignment 8 made you install it for sitemaps. Now use it deliberately:

```python
from django.contrib.sites.shortcuts import get_current_site
get_current_site(request).domain
```

Confirm `SITE_ID = 1` and that the record in the admin has your real domain. In Unit 6 this is how
your emails and feeds know what to call your server.

### `flatpages` — About and Privacy, editable by non-programmers

```python title="geetshala/settings.py"
INSTALLED_APPS = [..., 'django.contrib.sites', 'django.contrib.flatpages']
MIDDLEWARE = [..., 'django.contrib.flatpages.middleware.FlatpageFallbackMiddleware']
```

```bash
python manage.py migrate
```

```html title="templates/flatpages/default.html"
{% extends "base.html" %}
{% block title %}{{ flatpage.title }}{% endblock %}
{% block content %}
  <h1>{{ flatpage.title }}</h1>
  {{ flatpage.content|safe }}
{% endblock %}
```

Create `/about/` and `/privacy/` in the admin (Flat Pages → Add), tick your site, and visit them.

**No view. No URL pattern. No deploy.** The middleware catches the 404 and checks the database before
giving up — which is worth pausing on, because it means flatpages cost you nothing until a URL has
already failed to match.

!!! danger "`{{ flatpage.content|safe }}` is a deliberate hole"

    `|safe` disables escaping so an editor can write HTML. That means **anyone who can edit a
    flatpage can inject JavaScript into your site.** That is an acceptable trade for a trusted
    staff member with a specific permission, and unacceptable for a general user.

    Write one sentence in `docs/contrib-notes.md` about who in your permission model should hold
    `flatpages.change_flatpage`, and make sure your **Editors** group from Assignment 9 does not.

### `redirects` — do not break old links

Assignment 6 changed `/songs/<id>/` from `song_id` to `pk`, and its stretch goal suggested slugs.
Every URL you change is a link somewhere that stops working.

```python
INSTALLED_APPS = [..., 'django.contrib.redirects']
MIDDLEWARE = [..., 'django.contrib.redirects.middleware.RedirectFallbackMiddleware']
```

```bash
python manage.py migrate
```

Add a redirect in the admin: old path `/songs/list/` → new path `/songs/`. Visit the old one.

Same mechanism as flatpages — a 404 fallback — which is why both middlewares sit near the end of the
stack. Check the status code:

```bash
curl -I http://127.0.0.1:8000/songs/list/
```

A `301` means permanent and browsers and search engines will cache it, sometimes for a very long
time. `RedirectFallbackMiddleware` can be subclassed to issue `302` instead. Know which you are
issuing before you issue it.

### `humanize` — small, and users notice

```python
INSTALLED_APPS = [..., 'django.contrib.humanize']
```

```html
{% load humanize %}

Added {{ song.added_on|naturaltime }}                 {# "3 days ago" #}
Released {{ song.release_date|naturalday }}           {# "yesterday", or a date #}
{{ published_song_count|intcomma }} songs             {# "1,234" #}
{{ some_big_number|intword }}                         {# "1.2 million" #}
{{ page_obj.number|ordinal }} page                    {# "2nd" #}
```

Use at least three of these in real templates. `added_on` with `naturaltime` is the obvious one — a
raw timestamp is data, "3 days ago" is information.

### Markup filters

The notes mention `{{ text|markdown }}`. That filter was **removed from Django in version 1.5** — the
contrib markup app no longer exists. If you want Markdown lyrics:

```bash
pip install markdown
```

```python title="songs/templatetags/song_extras.py"
import markdown as md
from django.utils.safestring import mark_safe


@register.filter
def markdown(text):
    return mark_safe(md.markdown(text, extensions=['nl2br']))
```

Note `mark_safe` — and note that this has exactly the same risk as `{{ flatpage.content|safe }}`.
Rendering user-submitted Markdown without sanitising the resulting HTML is an XSS hole, because
Markdown permits raw HTML by default. If you add this, add `bleach` or `nh3` to clean the output,
and say in your notes which you used.

The built-ins `{{ text|linebreaks }}` and `{{ text|linebreaksbr }}` are still there, still safe, and
handle the common case of "plain text with paragraph breaks" without any of this.

---

## Part B — Commit

```bash
pip freeze > requirements.txt
git add .
git commit -m "Unit 4: sites, flatpages, redirects, and humanize"
git push
```

---

## Submission Checklist

- [ ] `SITE_ID = 1` and the site record in the admin has my real domain
- [ ] `/about/` and `/privacy/` are flatpages, rendered through my `base.html`
- [ ] My notes name who should hold `flatpages.change_flatpage`, and the Editors group does not
- [ ] An old URL redirects to a new one, and I know whether it is a 301 or a 302
- [ ] At least three `humanize` filters are in real templates
- [ ] If I added Markdown, I sanitise the output and said how
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 10% | `sites` is configured with the real domain |
| 35% | Flatpages work, and the `|safe` risk is understood and restricted by permission |
| 30% | Redirects work, and the 301/302 choice is understood |
| 15% | `humanize` is used where it improves the page |
| 10% | Any Markdown rendering is sanitised, or the built-in filters are used instead |

---

## Stretch Goals

Optional, unmarked, useful.

- **A 302 redirect.** Subclass `RedirectFallbackMiddleware` so it issues a temporary redirect, and
  write down when you would want that instead of a 301.
- **Flatpages with your own template per page.** `flatpage.template_name` lets one page use different
  markup — useful the moment "About" needs a photo grid.

---

## Where to Next

Unit 4 is delivered. Your site has users, memory, and pages it never had to code.

Much of this unit — the flatpage 404 fallback, the redirect fallback, the session cookie, even
`request.user` from Assignment 9 — was **middleware**, and you have been
configuring a pipeline you have never actually looked inside.

← [Assignment 10 — Remember the Visitor](sessions-and-state.md)

- [Middleware Architecture](../unit-5/middleware-architecture.md)
- [Unit 5 — Class Slides](../unit-5/slides.md)

→ **[Assignment 12 — Write Your Own Middleware](../unit-5/writing-middleware.md)**

---
