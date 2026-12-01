---
title: Assignment 15 · Make It Speak Nepali
---

# Assignment 15 — Make It Speak Nepali

**Due: before Assignment 16.** · **Effort: two to three hours.** ·
**Needs:** [Assignment 14](../unit-5/admin-as-an-internal-tool.md) finished.

---

## Why This Exists

Your site is a library of Nepali songs, with Nepali lyrics, and every word of its interface is in
English. "Add a song", "Search titles and lyrics", "This field is required" — a Nepali speaker
navigates your Nepali content through an English chrome.

Internationalisation (**i18n**) is making the application *capable* of other languages.
Localisation (**l10n**) is supplying a specific one. They are separate jobs, usually done by
separate people, and the split matters: you mark strings, a translator translates them, and neither
of you has to understand the other's work.

There is also a boundary worth being precise about. The **interface** is translatable — it is a
fixed set of strings you wrote. The **lyrics are not** — they are data, they are already in Nepali,
and no `gettext` call will ever touch them. Confusing the two is the most common mistake in this
whole topic.

!!! quote "The thing that makes it click"

    `_("Add a song")` does not translate anything. It looks up "Add a song" in a catalogue for
    whatever language is currently active and returns whatever it finds — or the original string if
    it finds nothing. The English text **is** the key.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| i18n settings and `LocaleMiddleware` | `LANGUAGES` lists English and Nepali |
| Every interface string marked | `makemessages` finds 40+ strings |
| A complete `ne` catalogue | `django.po` with no empty `msgstr` |
| Compiled translations | `django.mo` committed, or a build step that makes it |
| A working language switcher | Switching keeps you on the same page |
| Language-prefixed URLs | `/ne/songs/` and `/en/songs/` both work |
| Localised dates and numbers | A Nepali date format on the detail page |
| A written note on what you did **not** translate | `docs/i18n-notes.md` |

**Submit:** the repository URL, plus screenshots of the same page in both languages.

---

## Part A — Turn It On

```python title="geetshala/settings.py"
USE_I18N = True
USE_TZ = True

LANGUAGE_CODE = 'en'
TIME_ZONE = 'Asia/Kathmandu'

LANGUAGES = [
    ('en', 'English'),
    ('ne', 'नेपाली'),
]

LOCALE_PATHS = [BASE_DIR / 'locale']
```

```python title="geetshala/settings.py — MIDDLEWARE"
MIDDLEWARE = [
    'geetshala.middleware.TimingMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.locale.LocaleMiddleware',      # after Session, before Common
    'django.middleware.common.CommonMiddleware',
    ...
]
```

!!! warning "That position is a hard requirement"

    `LocaleMiddleware` reads the session to find a stored language preference, so it must come
    **after** `SessionMiddleware`. `CommonMiddleware` does `APPEND_SLASH` redirects, and it must
    redirect to a URL that already has the language prefix — so the locale middleware must come
    **before** it.

    You built a middleware stack in Assignment 12 and traced the ordering. This is the same rule,
    now with a concrete consequence.

Note `TIME_ZONE = 'Asia/Kathmandu'` with `USE_TZ = True`. Those two together mean: store every
datetime in UTC, display it in Kathmandu time. Your `added_on` timestamps have been UTC all along —
check one in the admin now and again after this change.

??? tip "`USE_L10N` is gone"

    [The notes](internationalization-localization-steps.md) set `USE_L10N = True`. That setting was
    deprecated in Django 4.0 and **removed in 5.0** — localised formatting is now always on. If you
    set it, modern Django ignores it or warns. Leave it out.

---

## Part B — Mark the Strings

### In templates

```html title="templates/base.html"
{% load i18n %}
<!DOCTYPE html>
{% get_current_language as LANGUAGE_CODE %}
<html lang="{{ LANGUAGE_CODE }}" data-theme="{{ theme }}">
<head>
  <title>{% block title %}{% translate "Geetshala" %}{% endblock %}</title>
</head>
<body>
  <nav>
    <a href="{% url 'songs:song_list' %}">{% translate "All songs" %}</a>
    {% if user.is_authenticated %}
      <a href="{% url 'songs:song_create' %}">{% translate "Add a song" %}</a>
    {% endif %}
  </nav>
```

`{% translate %}` is the modern spelling; `{% trans %}` is the old alias and still works. Pick one.

For anything with a variable in it, `{% blocktranslate %}`:

```html
{% blocktranslate with count=published_song_count %}
  {{ count }} songs in the catalogue
{% endblocktranslate %}
```

And for something that has to pluralise correctly:

```html
{% blocktranslate count counter=results|length %}
  Found {{ counter }} song.
{% plural %}
  Found {{ counter }} songs.
{% endblocktranslate %}
```

!!! danger "You cannot call a filter inside `blocktranslate`"

    `{% blocktranslate %}{{ song.title|upper }}{% endblocktranslate %}` is a syntax error, because
    the translator receives a template fragment and filters would make it unparseable. Compute the
    value first:

    ```html
    {% blocktranslate with title=song.title|upper %}Editing {{ title }}{% endblocktranslate %}
    ```

    The `{{ title }}` inside becomes a `%(title)s` placeholder in the `.po` file, which is what the
    translator sees and must keep intact.

### In Python

Two functions, and choosing wrongly is the classic i18n bug:

```python title="songs/views.py"
from django.utils.translation import gettext as _

def some_view(request):
    messages.success(request, _("Song added."))       # evaluated NOW, during a request
```

```python title="songs/models.py"
from django.utils.translation import gettext_lazy as _

class Song(models.Model):
    title = models.CharField(_("title"), max_length=100)

    class Meta:
        verbose_name = _("song")
        verbose_name_plural = _("songs")

    class Genre(models.TextChoices):
        FOLK = 'folk', _("Folk")
        POP = 'pop', _("Pop")
```

!!! danger "`gettext` in a model is a bug that hides for months"

    A model class body runs **once**, at import, before any request exists and before any language
    is active. `gettext` there resolves immediately to whatever language happened to be active at
    startup, and that string is then frozen for the entire life of the process — for every user, in
    every language.

    `gettext_lazy` returns a proxy that resolves when it is *rendered*, which is inside a request,
    with the right language active.

    **Rule:** module level — models, forms, `Meta`, choices, settings — use `gettext_lazy`. Inside a
    function that runs per request, use `gettext`.

Mark the strings in `forms.py` too — your labels and your `ValidationError` messages from
Assignment 5 are interface text:

```python title="songs/forms.py"
from django.utils.translation import gettext_lazy as _

labels = {'title': _("Title of the song")}

def clean_title(self):
    title = self.cleaned_data.get('title')
    if title and len(title) < 5:
        raise forms.ValidationError(_("Title must be at least 5 characters long."))
    return title
```

`gettext_lazy` here because `labels` is in a `Meta` class body. The `ValidationError` is inside a
method so plain `gettext` would work — but `_lazy` is harmless and using one import per module is
less error-prone.

### What you must NOT mark

- **Lyrics, titles, notes** — user data. They are in whatever language they were entered in.
- **Genre database values** — `'folk'` is a key. Its *label* `_("Folk")` is translatable; the value
  stored in the column is not, and translating it would corrupt every row.
- **URL patterns, template names, cache keys, log messages for you.**

**Write this list in `docs/i18n-notes.md`, with your project's specifics.** Getting this boundary
right is most of the assessment.

---

## Part C — Build the Catalogue

```bash
mkdir -p locale
python manage.py makemessages -l ne
```

??? tip "`makemessages` needs GNU gettext installed"

    `CommandError: Can't find msguniq` means the tools are missing:

    - macOS: `brew install gettext` then `brew link --force gettext`
    - Ubuntu/Debian: `sudo apt install gettext`
    - Windows: install from the gettext-iconv binaries, or use WSL

Open `locale/ne/LC_MESSAGES/django.po`. Every marked string is there with its source location:

```po
#: templates/base.html:12
msgid "All songs"
msgstr ""

#: songs/forms.py:24
msgid "Title must be at least 5 characters long."
msgstr ""
```

Fill in every `msgstr`:

```po
#: templates/base.html:12
msgid "All songs"
msgstr "सबै गीतहरू"

#: songs/models.py:18
msgid "song"
msgstr "गीत"
```

For placeholders, keep them **exactly** as they appear — the name matters, the position does not:

```po
msgid "%(count)s songs in the catalogue"
msgstr "सूचीमा %(count)s गीतहरू"
```

Then compile:

```bash
python manage.py compilemessages
```

This writes `django.mo`, the binary file Django actually reads. **Restart the server** — `.mo` files
are loaded at startup and the autoreloader does not watch them.

!!! warning "`fuzzy` markers are silently skipped"

    When you change an English string, `makemessages` guesses which old translation matches and
    marks it `#, fuzzy`. **Django ignores every fuzzy entry**, so the string renders in English and
    nothing tells you why. Review each one, fix the translation, and delete the `#, fuzzy` line.

    Search your `.po` for `fuzzy` before you call this done.

### Commit the `.po`; decide about the `.mo`

The `.po` is source and is always committed. The `.mo` is compiled output — like a `.pyc`. Two
defensible choices:

- **Commit it**, and deployment is one step simpler.
- **Gitignore it** and run `compilemessages` during deployment, keeping generated files out of the
  repository.

Pick one, do it, and **say which and why in your notes.** In Assignment 17 you will need to make
sure it exists on the server either way.

---

## Part D — Let People Switch

### URL prefixes

```python title="geetshala/urls.py"
from django.conf.urls.i18n import i18n_patterns

urlpatterns = [
    path('i18n/', include('django.conf.urls.i18n')),    # the set_language view
    path('admin/', geetshala_admin.urls),
    path('sitemap.xml', sitemap, {'sitemaps': sitemaps}, name='sitemap'),
    path('robots.txt', ...),
]

urlpatterns += i18n_patterns(
    path('', RedirectView.as_view(pattern_name='songs:song_list'), name='home'),
    path('songs/', include('songs.urls')),
    path('feedback/', include('feedback.urls')),
    path('accounts/', include('accounts.urls')),
    prefix_default_language=False,
)
```

`/songs/` serves English; `/ne/songs/` serves Nepali. `prefix_default_language=False` keeps your
existing English URLs working unprefixed — which matters, because Assignment 8 published them in a
sitemap and a feed.

!!! warning "Some URLs must stay outside `i18n_patterns`"

    `sitemap.xml`, `robots.txt`, and the `i18n/` endpoint itself do not belong in there. A
    `/ne/robots.txt` is meaningless, and a language-prefixed `set_language` endpoint is a circular
    problem. Machine-facing URLs stay outside; human-facing URLs go inside.

    Your `/admin/` can go either way — Django's admin is already translated into both languages, so
    leaving it outside simply means it follows the browser's preference.

### The switcher

```html title="templates/partials/language_switcher.html"
{% load i18n %}
{% get_current_language as LANGUAGE_CODE %}
{% get_available_languages as LANGUAGES %}

<form action="{% url 'set_language' %}" method="post" class="language-switcher">
  {% csrf_token %}
  <input name="next" type="hidden" value="{{ request.get_full_path }}">
  <label for="language-select">{% translate "Language" %}</label>
  <select name="language" id="language-select" onchange="this.form.submit()">
    {% for code, name in LANGUAGES %}
      <option value="{{ code }}" {% if code == LANGUAGE_CODE %}selected{% endif %}>{{ name }}</option>
    {% endfor %}
  </select>
  <noscript><button type="submit">{% translate "Go" %}</button></noscript>
</form>
```

Include it in `base.html`.

**It is a POST, with a CSRF token** — changing a preference changes server state, so it is not a GET.
Requests that change state are POSTs, and POSTs carry a token.

`{{ request.get_full_path }}` rather than `{{ request.path }}`: the full path keeps your query
string, so switching language on `/songs/?page=2` keeps you on page 2. Test exactly that.

The `<noscript>` button matters because `onchange="this.form.submit()"` is the only thing making the
select work. Without it, a visitor with JavaScript disabled cannot change language at all.

### How the language is actually chosen

`LocaleMiddleware` tries, in order:

1. The **URL prefix** — `/ne/songs/`
2. The `django_language` **session** entry (what `set_language` writes)
3. The `django_language` **cookie**
4. The browser's **`Accept-Language`** header
5. `LANGUAGE_CODE`

**Test every level.** Specifically test level 4, which people never do:

```bash
curl -s -H "Accept-Language: ne" http://127.0.0.1:8000/songs/ | grep -o '<html[^>]*>'
curl -s -H "Accept-Language: en" http://127.0.0.1:8000/songs/ | grep -o '<html[^>]*>'
```

A Nepali speaker whose browser is set to Nepali should get Nepali **without touching your switcher**.
Record the result of both commands in your notes.

---

## Part E — Localised Formats

Translation is words. Localisation is also dates, numbers, and times.

```html title="songs/templates/songs/song_detail.html"
{% load i18n l10n humanize %}

<p>{% translate "Released" %}: {{ song.release_date }}</p>
<p>{% translate "Added" %}: {{ song.added_on|naturaltime }}</p>
<p>{{ published_song_count|intcomma }} {% translate "songs" %}</p>
```

With `USE_I18N = True`, `{{ song.release_date }}` formats itself according to the active locale's
`DATE_FORMAT`. Switch languages and watch it change without any code change.

`{% localize off %}...{% endlocalize %}` turns it off for a block — which you want for anything
machine-readable, such as the `datetime` attribute of a `<time>` element or a value in your JSON
endpoint from Assignment 8.

Check your CSV export too: `humanize` and locale formatting in a CSV means a spreadsheet that
cannot parse its own numbers. Exports should be locale-**independent**.

??? tip "Nepali date formats are a real problem, not a Django one"

    Nepal uses the Bikram Sambat calendar, which Django does not know about. `{{ song.release_date }}`
    in Nepali gives you a Gregorian date with Nepali digits, not a BS date. Converting properly needs
    a library such as `nepali-datetime`.

    **Note this limitation in `docs/i18n-notes.md`.** Knowing the boundary of what a framework gives
    you is worth more than pretending it has no boundary.

---

## Part F — Translate the Admin Too

```python title="songs/admin.py"
from django.utils.translation import gettext_lazy as _


class GeetshalaAdminSite(admin.AdminSite):
    site_header = _("Geetshala administration")
    site_title = _("Geetshala admin")
    index_title = _("Catalogue")
```

`gettext_lazy`, because those are class attributes evaluated at import. Then re-run
`makemessages -l ne`, translate the three new entries, and `compilemessages`.

Django's own admin strings — "Add", "Save and continue editing", "Are you sure?" — are already
translated into Nepali and appear automatically. Visit `/ne/` with Nepali active and look at the
admin.

---

## Part G — Commit

```bash
git add .
git commit -m "Unit 6: internationalisation with Nepali translations and a language switcher"
git push
```

---

## Submission Checklist

- [ ] `LocaleMiddleware` sits after `SessionMiddleware` and before `CommonMiddleware`
- [ ] `USE_L10N` is **not** set; `TIME_ZONE` is `Asia/Kathmandu` with `USE_TZ = True`
- [ ] Every interface string in templates, views, forms, and models is marked
- [ ] Models, forms, `Meta`, and choices use `gettext_lazy`; per-request code uses `gettext`
- [ ] Lyrics, titles, and genre **values** are not marked — and my notes say why
- [ ] `locale/ne/LC_MESSAGES/django.po` has no empty `msgstr` and no `fuzzy` entries
- [ ] `compilemessages` runs clean and I restarted the server
- [ ] My notes state whether `.mo` is committed or built, and why
- [ ] `/songs/` is English and `/ne/songs/` is Nepali
- [ ] `sitemap.xml` and `robots.txt` are **outside** `i18n_patterns`
- [ ] The switcher POSTs with a CSRF token and returns me to the same page **with my query string**
- [ ] Both `Accept-Language` curl commands give the right language, with results recorded
- [ ] Dates and numbers reformat when the language changes
- [ ] The admin header is translated and Django's own admin strings appear in Nepali
- [ ] Screenshots of one page in both languages are attached
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 25% | Strings are marked correctly and completely, with `gettext` versus `gettext_lazy` right |
| 20% | **The boundary between interface and data is correct** — no translated user content |
| 20% | The catalogue is complete, compiled, with no fuzzy entries left behind |
| 20% | Switching works by URL, by switcher, and by browser header — all three tested |
| 15% | Localised formats work, and the BS calendar limitation is documented |

---

## Stretch Goals

Optional, unmarked, useful.

- **Translated URLs.** `gettext_lazy` works inside `path()`, so `/ne/गीतहरू/` is possible. Then
  work out what that does to the sitemap you published in Assignment 8.
- **A third language** with no translations at all. Confirm it falls back to English cleanly rather
  than breaking, then decide whether a half-translated language is better or worse than none.
- **Per-object translation.** Should a song be able to have an English *and* a Nepali title? Sketch
  the model change, and note that `django-modeltranslation` and `django-parler` exist because this
  is genuinely hard.
- **`makemessages --no-obsolete --no-wrap`.** Find out what each flag does to your diff, and why
  translators care about the second one.
- **Right-to-left.** Add a stub `ar` and use `{% get_current_language_bidi %}` to flip your layout.
  Your CSS almost certainly assumes left-to-right.

---

## Where to Next

Your site speaks two languages. It also still runs with `DEBUG = True`, has a `SECRET_KEY` from a
file you hope is gitignored, and has never been attacked by anyone.

← [Assignment 14 — Push the Admin Past Its Limits](../unit-5/admin-as-an-internal-tool.md)

→ **[Assignment 16 — Attack Your Own Site](security-audit.md)**

---
