---
title: Assignment 7 · Teach the Template Engine New Words
---

# Assignment 7 — Teach the Template Engine New Words

**Due: before Assignment 8.** · **Effort: about two hours.** ·
**Needs:** [Assignment 6](rewrite-with-generic-views.md) finished — generic views and a namespaced
URLconf.

---

## Why This Exists

Unit 1 taught you the template language as a fixed vocabulary: these tags exist, these filters
exist, use them. That was a useful lie. The vocabulary is **extensible**, and the moment you find
yourself copying the same three lines of markup into four templates, or passing `site_name` into
every single view's context, you have hit the limit of what the built-ins were meant to cover.

This assignment is about the machinery underneath: how Django finds a template, how variables get
into one without any view putting them there, and how to add your own tags and filters when the
shipped set runs out.

!!! quote "The line you are learning to draw"

    A filter transforms a value. A tag does work and produces output. Neither is allowed to fetch
    data, and the reason is the one from Unit 2 — a template that queries is an N+1 you cannot see.
    Extending the template language is not permission to move your logic back into it.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A context processor providing site-wide variables | `{{ site_name }}` works in a template no view touched |
| A custom filter | Used in a real template, not a demo page |
| A `simple_tag` | Used in a real template |
| An `inclusion_tag` replacing duplicated markup | The duplicated block is deleted |
| A written answer on template resolution order | `docs/template-loading.md` |
| `admindocs` enabled | Screenshot of `/admin/doc/` listing your tags |

**Submit:** the repository URL and the screenshot.

---

## Part A — Where Templates Actually Come From

Before you add anything, find out how Django finds what you already have.

`TEMPLATES` in `settings.py` has two settings that matter:

| Setting | Meaning |
|---|---|
| `DIRS` | A list of directories, searched **first**, in the order you list them |
| `APP_DIRS` | If `True`, then each installed app's `templates/` subdirectory is searched **after** `DIRS`, in `INSTALLED_APPS` order |

### Prove the order, do not take my word for it

Your project has `templates/base.html` and `songs/templates/songs/song_list.html`. Run this
experiment and write down what happens at each step:

1. Create `songs/templates/songs/shadow_test.html` containing the single word `APP`.
2. Create `templates/songs/shadow_test.html` containing the single word `DIRS`.
3. Render it from a throwaway URL. Which word appears?
4. Now use the shell to ask Django directly:

```python
from django.template.loader import get_template
t = get_template('songs/shadow_test.html')
print(t.origin.name)      # the absolute path of the file that won
```

5. Set `APP_DIRS: False` and reload. What breaks, and why does `admin/` break too?

**Write your answers in `docs/template-loading.md`**, including the full path printed in step 4 and
a one-sentence explanation of step 5. Then delete both `shadow_test.html` files and restore
`APP_DIRS`.

!!! warning "This is why app templates get a redundant-looking folder"

    `songs/templates/songs/song_list.html` looks like it says "songs" twice for no reason. It does
    not: the loader searches *template directories*, and every app's directory is on the same
    search path. Without the inner `songs/` folder, two apps that both have a `list.html` would
    shadow each other, and which one won would depend on `INSTALLED_APPS` ordering.

---

## Part B — A Context Processor

Your `base.html` almost certainly hardcodes the site name. That is fine until it is in six places.

A **context processor** is a function taking a request and returning a dictionary, whose keys become
available in *every* template rendered with `render()` — because `render()` builds a
`RequestContext`, and a `RequestContext` runs every processor in your settings.

```python title="songs/context_processors.py"
from .models import Song


def site_settings(request):
    return {
        'site_name': 'Geetshala',
        'site_tagline': 'Nepali songs and lyrics',
    }


def catalogue_stats(request):
    return {
        'published_song_count': Song.objects.filter(is_published=True).count(),
    }
```

```python title="geetshala/settings.py"
TEMPLATES = [{
    ...
    'OPTIONS': {
        'context_processors': [
            'django.template.context_processors.debug',
            'django.template.context_processors.request',
            'django.contrib.auth.context_processors.auth',
            'django.contrib.messages.context_processors.messages',
            'songs.context_processors.site_settings',
            'songs.context_processors.catalogue_stats',
        ],
    },
}]
```

```html title="templates/base.html"
<title>{% block title %}{{ site_name }}{% endblock %}</title>
...
<footer>{{ site_name }} — {{ site_tagline }} — {{ published_song_count }} songs</footer>
```

Now open a page rendered by a view you have not touched — `/feedback/`, say. The footer is there.
No view passed it.

!!! danger "`catalogue_stats` runs on every single request"

    Every page load — including `/admin/`, including your 404 page — now issues a `COUNT(*)`. One
    query, on every request, forever, whether or not the rendered page uses the variable.

    That is the cost of a context processor, and it is the reason the list should stay short. Keep
    `catalogue_stats` for now, and **note the cost in your README**. Putting a cache in front of it
    is how you would make that query disappear.

??? tip "The four processors that were already there"

    Do not delete them. `request` is what puts `{{ request }}` in your templates, `auth` is what
    makes `{{ user }}` work (Assignment 9 depends on it), and `messages` is what makes the
    `{% if messages %}` block from Assignment 6 display anything.

---

## Part C — Custom Filters and Tags

Django looks for these in a `templatetags` package inside an installed app. The name is not
negotiable and the `__init__.py` is not optional:

```plaintext
songs/
├── templatetags/
│   ├── __init__.py          ← without this, {% load %} silently finds nothing
│   └── song_extras.py
```

```python title="songs/templatetags/song_extras.py"
from django import template

register = template.Library()
```

Every module needs exactly that `register` — it is what the decorators below attach to.

### 1. A filter

A filter takes a value, returns a value, and does nothing else. Yours should solve a real problem in
your templates: the list page prints a lyrics snippet, and lyrics have line breaks that HTML
collapses into one run-on paragraph.

```python title="songs/templatetags/song_extras.py"
@register.filter
def first_lines(text, count=2):
    """The first `count` non-empty lines of a block of lyrics."""
    lines = [line.strip() for line in text.splitlines() if line.strip()]
    return '\n'.join(lines[:count])
```

```html
{% load song_extras %}
<p>{{ song.lyrics|first_lines:2|linebreaksbr }}</p>
```

!!! danger "Never build HTML in a filter with string concatenation"

    [The notes](deep-dive-django-templates.md#custom-template-filters) show a `bullet_points` filter
    that returns `"<ul>" + ... + "</ul>"`. Django will escape that and display the angle brackets as
    text — which is Django protecting you. Marking it safe with `mark_safe` makes it render *and*
    makes it an XSS hole the moment any of those items came from a user.

    Return a plain value and let the template do the markup, as above, or use an inclusion tag.
    Unit 6 covers what goes wrong when you do not.

### 2. A `simple_tag`

A `simple_tag` does work and returns a value. Use it where a filter cannot reach — for example,
building a query string that preserves existing GET parameters while changing one of them, which
your Assignment 6 pagination links currently get wrong the moment a filter is in the URL:

```python title="songs/templatetags/song_extras.py"
@register.simple_tag(takes_context=True)
def query_replace(context, **kwargs):
    """Current query string with the given parameters replaced."""
    params = context['request'].GET.copy()
    for key, value in kwargs.items():
        params[key] = value
    return params.urlencode()
```

```html
<a href="?{% query_replace page=page_obj.next_page_number %}">Next</a>
```

`takes_context=True` is what gives the tag access to `request`, and that only works because the
`request` context processor is in your settings. Everything connects.

### 3. An `inclusion_tag`

An `inclusion_tag` renders a template fragment with data you give it. This is the one that earns its
keep: find markup you have duplicated — the song "card" that appears on your list page and your
archive page is the obvious candidate — and extract it.

```html title="songs/templates/songs/_song_card.html"
<article class="song-card">
  <h2><a href="{{ song.get_absolute_url }}">{{ song.title }}</a></h2>
  {% if song.genre %}<span class="genre">{{ song.get_genre_display }}</span>{% endif %}
  <p>{{ song.lyrics|first_lines:2|linebreaksbr }}</p>
</article>
```

```python title="songs/templatetags/song_extras.py"
@register.inclusion_tag('songs/_song_card.html')
def song_card(song):
    return {'song': song}
```

```html title="songs/templates/songs/song_list.html"
{% load song_extras %}
{% for song in songs %}
  {% song_card song %}
{% endfor %}
```

**Then delete the duplicated markup** from `song_archive.html` and use `{% song_card song %}` there
too. If the block still exists in two places, the tag has not done its job.

Note `{{ song.get_absolute_url }}` — the method you added in Assignment 6, called from a template
with no arguments and no parentheses. And `{{ song.get_genre_display }}` is Django's free
`get_<field>_display()` for any field with `choices`, returning `Folk` rather than `folk`.

??? tip "`{% load %}` is per-template and does not inherit"

    A `{% load song_extras %}` in `base.html` does **not** make the tags available in templates that
    extend it. Every template that uses your tags loads them itself. The error when you forget is
    `Invalid block tag ... Did you forget to register or load this tag?`

??? tip "The server does not pick up new template tag modules"

    `runserver`'s autoreloader misses newly created `templatetags` modules often enough to waste
    your afternoon. If `{% load %}` insists your module does not exist, stop the server and start it
    again before you debug anything else.

---

## Part D — Self-Documentation

Django ships documentation for its own template system, generated from your project — including the
tags and filters you just wrote.

```python title="geetshala/settings.py"
INSTALLED_APPS = [
    ...
    'django.contrib.admindocs',
]
```

```python title="geetshala/urls.py"
path('admin/doc/', include('django.contrib.admindocs.urls')),   # before admin/
```

```bash
pip install docutils      # admindocs renders docstrings as reStructuredText
```

Visit `/admin/doc/tags/` and `/admin/doc/filters/` as a superuser. Your `first_lines`, `song_card`,
and `query_replace` are listed, with the docstrings you wrote as their descriptions — which is a
reason to have written docstrings.

Also look at `/admin/doc/models/songs.song/` and `/admin/doc/views/`. Everything on those pages was
derived from code you already had.

!!! warning "`admin/doc/` must come before `admin/`"

    `admin.site.urls` matches broadly. Put the admindocs line after it and you get the admin's own
    404 instead of the documentation.

---

## Part E — The Template Engine Without Django

The template engine is a library, not a web feature. You can use it in a script that has no requests,
no database, and no project — for generating an email, a report, or a config file.

Write `scripts/render_report.py` and run it with plain `python`, **not** `manage.py`:

```python title="scripts/render_report.py"
import django
from django.conf import settings
from django.template import Context, Engine

settings.configure(
    TEMPLATES=[{
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': ['scripts/templates'],
        'APP_DIRS': False,
    }],
)
django.setup()

engine = Engine.get_default()
template = engine.get_template('report.txt')
print(template.render(Context({
    'title': 'Geetshala weekly report',
    'songs': ['Sayaun Thunga Phulka', 'Phoolko Aankhama'],
})))
```

```plaintext title="scripts/templates/report.txt"
{{ title }}
{% for song in songs %}  - {{ song }}
{% endfor %}
Total: {{ songs|length }}
```

```bash
python scripts/render_report.py
```

Note `'APP_DIRS': False` — there are no apps. And note that you used `Context`, not
`RequestContext`: with no request there are no context processors, so `{{ site_name }}` would be
empty here. That contrast is the clearest statement of what a `RequestContext` actually is.

---

## Part F — Commit

```bash
pip freeze > requirements.txt
git add .
git commit -m "Unit 3: context processors, custom tags and filters, admindocs"
git push
```

---

## Submission Checklist

- [ ] `docs/template-loading.md` answers all five questions, including the path from `t.origin.name`
- [ ] Both `shadow_test.html` files are deleted and `APP_DIRS` is back to `True`
- [ ] `{{ site_name }}` renders on a page whose view passes no context
- [ ] The per-request cost of `catalogue_stats` is noted in my README
- [ ] `songs/templatetags/__init__.py` exists
- [ ] My filter is used in a real template and returns a plain value, not HTML
- [ ] My `simple_tag` works, and pagination links keep other GET parameters
- [ ] My `inclusion_tag` is used in **two** templates and the duplicated markup is gone
- [ ] Every template using my tags has its own `{% load %}`
- [ ] `/admin/doc/tags/` and `/admin/doc/filters/` list my three additions with descriptions
- [ ] `python scripts/render_report.py` runs outside `manage.py` and prints rendered text
- [ ] Every page still renders; no `Invalid block tag` anywhere
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 20% | Template resolution order is understood and demonstrated, not recited |
| 20% | The context processor works site-wide and its cost is acknowledged |
| 35% | All three extensions are correct, registered properly, and used in real templates |
| 10% | The inclusion tag actually removed duplication |
| 15% | `admindocs` and standalone rendering both work |

---

## Stretch Goals

Optional, unmarked, useful.

- **`{% include %}` versus an inclusion tag.** Rewrite `song_card` as a plain
  `{% include "songs/_song_card.html" with song=song %}`. It works. Write two sentences on when the
  tag is worth the extra file — the answer involves computation, not markup.
- **Write a custom template loader.** Subclass `django.template.loaders.base.Loader` to serve
  templates from a dictionary in memory, and add it to `TEMPLATES['OPTIONS']['loaders']`. Note that
  setting `loaders` explicitly disables `APP_DIRS`, so you must add the app loader back by hand.
- **`mark_safe` and `format_html`.** Write a filter that must emit HTML, do it with `format_html`,
  and then try to break it by putting `<script>` in a song title. Understand why `format_html`
  survives and naive concatenation does not.
- **A filter with `stringfilter`.** `@register.filter` plus
  `@django.template.defaultfilters.stringfilter` coerces the input to a string first. Work out what
  `first_lines` does today when given `None`.

---

## Where to Next

Your templates can say things the built-ins could not. Next: everything your site should be able to
produce that is not a web page at all.

← [Assignment 6 — Delete Half Your Views](rewrite-with-generic-views.md)

→ **[Assignment 8 — Everything That Is Not a Web Page](non-html-output-and-discovery.md)**

---
