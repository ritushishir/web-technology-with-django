---
title: Assignment 14 · Push the Admin Past Its Limits
---

# Assignment 14 — Push the Admin Past Its Limits

**Due: before the first session of Unit 6.** · **Effort: about two hours.** ·
**Needs:** [Assignment 13](legacy-database-integration.md) finished.

---

## Why This Exists

Assignment 4 made the admin usable with `ModelAdmin` options. That covers most of what most projects
need. This assignment covers the rest — custom pages inside the admin, overriding the views it
generates, changing its templates — and then asks the harder question, which is **when to stop**.

The Django admin is an extraordinarily good internal CRUD tool and a mediocre foundation for
anything else. Teams lose months building dashboards and multi-step workflows inside it, fighting a
framework that was designed to edit database rows. Knowing where that line sits is worth more than
any of the techniques below.

!!! quote "The Zen of Admin, in one sentence"

    The admin is for trusted staff editing data. The moment your requirement contains the words
    *workflow*, *customer*, or *dashboard our users will love*, you are building an application, and
    you already know how to build applications.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A custom admin page with real data | `/admin/reports/` renders, staff-only |
| An overridden `changelist_view` | Totals shown above the song list |
| An overridden `change_view` | Extra context on a song's edit page |
| Branded admin templates | `base_site.html` override |
| The legacy models, safely registered | Read-only admin over `tbl_artistes` |
| A written boundary argument | `docs/admin-boundaries.md` |

**Submit:** the repository URL, screenshots of the report page and the changelist totals, and
`docs/admin-boundaries.md`.

---

## Part A — A Custom Admin Page

`ModelAdmin` covers pages *about a model*. A report that spans several models needs its own page —
and putting it inside the admin means it inherits the login, the permissions, and the styling.

```python title="songs/admin.py"
from django.contrib import admin
from django.db.models import Count, Q
from django.shortcuts import render
from django.urls import path

from .models import Song


class GeetshalaAdminSite(admin.AdminSite):
    site_header = "Geetshala administration"
    site_title = "Geetshala admin"
    index_title = "Catalogue"

    def get_urls(self):
        custom = [
            path('reports/', self.admin_view(self.reports_view), name='reports'),
        ]
        return custom + super().get_urls()

    def reports_view(self, request):
        by_genre = (Song.objects
                    .values('genre')
                    .annotate(total=Count('id'),
                              published=Count('id', filter=Q(is_published=True)))
                    .order_by('-total'))

        context = {
            **self.each_context(request),
            'title': 'Catalogue report',
            'by_genre': by_genre,
            'total_songs': Song.objects.count(),
            'unpublished': Song.objects.filter(is_published=False).count(),
        }
        return render(request, 'admin/reports.html', context)
```

Four details that are each a bug if you get them wrong:

**`self.admin_view(...)`** wraps the view so it requires a logged-in staff user and gets the admin's
CSRF and caching behaviour. Register the bare method instead and you have published an internal
report to the entire internet.

**`custom + super().get_urls()`**, in that order. The admin's own patterns include a catch-all that
will swallow `reports/` if it gets there first.

**`self.each_context(request)`** supplies the header, the app list, and the sidebar. Leave it out and
your page renders with no navigation, looking broken.

**`Count('id', filter=Q(...))`** does the whole report in one query. The obvious alternative — a loop
over genres calling `.count()` — is a query per genre, on a page whose entire purpose is to be a
summary.

### Swapping in the custom site

```python title="geetshala/urls.py"
from songs.admin import geetshala_admin

urlpatterns = [
    path('admin/', geetshala_admin.urls),
    ...
]
```

```python title="songs/admin.py"
geetshala_admin = GeetshalaAdminSite(name='geetshala_admin')

geetshala_admin.register(Song, SongAdmin)
```

!!! danger "A custom `AdminSite` starts empty"

    Everything registered with `admin.site.register` — `User`, `Group`, your
    flatpages and redirects — is registered on the **default** site, not yours. Swap the URLconf and
    they all vanish.

    Re-register what you need:

    ```python
    from django.contrib.auth.admin import UserAdmin, GroupAdmin
    from django.contrib.auth.models import User, Group
    from django.contrib.flatpages.admin import FlatPageAdmin
    from django.contrib.flatpages.models import FlatPage

    geetshala_admin.register(User, UserAdmin)
    geetshala_admin.register(Group, GroupAdmin)
    geetshala_admin.register(FlatPage, FlatPageAdmin)
    ```

    **Check every model you had before still appears.** This is the step people skip, and they
    discover it when an editor says the flatpages are gone.

??? tip "The lighter alternative"

    You can add a custom URL to the **default** admin site by overriding `get_urls` on a
    `ModelAdmin` instead of subclassing `AdminSite`. You get the URL at
    `/admin/songs/song/reports/` and keep every existing registration. Less power, far less
    disruption — and for a single report it is usually the better trade.

    Try both if you have time; say in your notes which you would choose for a real project.

### The template

```html title="templates/admin/reports.html"
{% extends "admin/base_site.html" %}

{% block content %}
  <h1>Catalogue report</h1>

  <ul class="object-tools">
    <li><a href="{% url 'admin:songs_song_changelist' %}">All songs</a></li>
  </ul>

  <p>{{ total_songs }} songs, {{ unpublished }} awaiting publication.</p>

  <table>
    <thead><tr><th>Genre</th><th>Total</th><th>Published</th></tr></thead>
    <tbody>
      {% for row in by_genre %}
        <tr>
          <td>{{ row.genre|default:"—" }}</td>
          <td>{{ row.total }}</td>
          <td>{{ row.published }}</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
{% endblock %}
```

Add a link to it from the `admin/index.html` you wrote in Assignment 4.

!!! warning "Named URLs inside a custom AdminSite"

    Your site's name is `geetshala_admin`, so its URLs reverse as
    `{% url 'geetshala_admin:reports' %}`, not `admin:reports`. Django's own admin templates use the
    `admin:` namespace, which still works because `AdminSite` registers both. When a `{% url %}` in
    an admin template raises `NoReverseMatch`, this is almost always why.

---

## Part B — Override the Generated Views

`ModelAdmin` builds `changelist_view`, `add_view`, `change_view`, and `delete_view`. You can wrap any
of them.

### Totals above the changelist

```python title="songs/admin.py"
class SongAdmin(admin.ModelAdmin):
    ...

    def changelist_view(self, request, extra_context=None):
        response = super().changelist_view(request, extra_context)

        try:
            qs = response.context_data['cl'].queryset
        except (AttributeError, KeyError):
            return response          # a redirect, or a bulk-action response

        response.context_data['summary'] = {
            'count': qs.count(),
            'published': qs.filter(is_published=True).count(),
        }
        return response
```

The `try` is not defensive padding. `changelist_view` returns a plain `HttpResponseRedirect` after a
bulk action, and that object has no `context_data` at all. Without the guard, your admin crashes
every time someone uses the publish action from Assignment 4.

**`response.context_data['cl'].queryset` is the filtered queryset** — what the user is currently
looking at, after their search and sidebar filters. Using `Song.objects.all()` instead would show
totals that contradict the list underneath them.

This works because the admin returns a `TemplateResponse`, which is rendered *later* — so you can
still change its context after `super()` has returned. That is the same mechanism
`process_template_response` middleware uses, from Assignment 12.

```html title="templates/admin/songs/song/change_list.html"
{% extends "admin/change_list.html" %}

{% block result_list %}
  {% if summary %}
    <p class="summary">
      Showing {{ summary.count }} song{{ summary.count|pluralize }},
      {{ summary.published }} published.
    </p>
  {% endif %}
  {{ block.super }}
{% endblock %}
```

The path `admin/songs/song/change_list.html` is how Django finds a template for **one specific
model**: `admin/<app>/<model>/<template>.html`. Drop the `songs/song/` and you have changed the
changelist for every model in your project.

### Extra context on the change form

```python title="songs/admin.py"
    def change_view(self, request, object_id, form_url='', extra_context=None):
        extra_context = extra_context or {}
        song = self.get_object(request, object_id)
        if song:
            extra_context['added_by'] = song.created_by or 'unknown'
            extra_context['viewer_note'] = (
                "Published — visible on the public site." if song.is_published
                else "Draft — not visible to visitors."
            )
        return super().change_view(request, object_id, form_url, extra_context=extra_context)
```

`self.get_object()` can return `None` — for a bad id, or for an object this user may not see. Skip
the check and the admin raises `AttributeError` on a URL anyone can type.

Render it in `templates/admin/songs/song/change_form.html`, extending `admin/change_form.html`.

---

## Part C — Brand It

Assignment 4 set `site_header`. This is the template-level version:

```html title="templates/admin/base_site.html"
{% extends "admin/base.html" %}

{% block title %}{{ title }} | Geetshala admin{% endblock %}

{% block branding %}
  <h1 id="site-name">
    <a href="{% url 'admin:index' %}">🎵 Geetshala</a>
  </h1>
{% endblock %}

{% block extrastyle %}
  {{ block.super }}
  <style>
    :root { --primary: #2b6e4f; --secondary: #2b6e4f; --header-bg: #1f4f39; }
  </style>
{% endblock %}
```

!!! warning "Extend `admin/base.html`, not `admin/base_site.html`"

    Your file **is** `admin/base_site.html`. Extending it finds your own file, forever. Same trap as
    the `index.html` override in Assignment 4 — and [the notes](advanced-django-admin.md#customizing-admin-templates)
    show it the recursive way, so do not copy that line.

Those CSS variables are Django's own admin theme variables, which is why three lines restyle the
whole interface including dark mode. Override the stylesheet wholesale and you own it forever.

---

## Part D — The Legacy Models, Safely

Your legacy tables from Assignment 13 would be useful in the admin. They are also read-only, in a
database you must not write to.

```python title="legacy/admin.py"
from django.contrib import admin

from songs.admin import geetshala_admin
from .models import Artiste, Recording


class RecordingInline(admin.TabularInline):
    model = Recording
    extra = 0
    fields = ('title', 'year', 'notes')
    readonly_fields = fields
    can_delete = False

    def has_add_permission(self, request, obj=None):
        return False


class ArtisteAdmin(admin.ModelAdmin):
    list_display = ('code', 'name', 'date_of_birth', 'is_active')
    search_fields = ('code', 'name')
    readonly_fields = ('code', 'name', 'date_of_birth', 'active_flag')
    inlines = (RecordingInline,)

    def has_add_permission(self, request):
        return False

    def has_change_permission(self, request, obj=None):
        return False

    def has_delete_permission(self, request, obj=None):
        return False

    @admin.display(boolean=True, description="Active")
    def is_active(self, obj):
        return obj.is_active


geetshala_admin.register(Artiste, ArtisteAdmin)
```

The three `has_*_permission` methods returning `False` give you a **view-only** admin: browsable,
searchable, with no save button anywhere. That is belt and braces on top of the router's write
block — and it is the right amount of caution for a database that is not yours.

`@admin.display(boolean=True)` renders the green tick / red cross icon for a property that is not a
real boolean field. This is the computed-column technique from Assignment 4, applied to the
`'Y'`/`'N'` flag you wrapped in Assignment 13.

!!! danger "Deleting a user could try to touch the legacy database"

    Django's delete collector walks relationships looking for cascades. Your router's
    `allow_relation` returning `False` is what stops it wandering across the connection — verify it
    by deleting a throwaway user in the admin and confirming nothing raises.

---

## Part E — Know When to Stop

The techniques above are real and occasionally necessary. They are also how teams end up maintaining
a bespoke application inside a framework that was not built for one.

Write `docs/admin-boundaries.md` covering:

**1. The features you built here, and their real cost.** Your custom `AdminSite` broke every existing
registration until you fixed it by hand. Your `changelist_view` override needed a `try` around an
undocumented context key. Your `change_list.html` extends a template whose blocks Django may rename
in a future release. Name that cost honestly.

**2. A decision table.** For each of these, say *admin* or *custom application*, in one line each:

| Requirement | Which, and why |
|---|---|
| Staff correct a typo in a song title | |
| Staff bulk-publish forty songs | |
| An editor sees a report of drafts by genre | |
| A contributor uploads a song and a reviewer approves it in two stages | |
| A member browses and edits their own playlists | |
| Someone exports last month's additions as CSV | |
| A label sees a dashboard of their artists' listen counts | |

**3. The four warning signs** that a team has pushed the admin too far. Yours may differ from mine;
mine are: you have overridden more than two generated views; you are writing JavaScript into admin
templates; you have a model that exists only to make an admin page work; a non-staff user has been
given `is_staff = True` so they can reach one page.

**4. One paragraph on `is_staff`.** Granting it to reach a single admin page gives that person the
whole admin, constrained only by per-model permissions. Say what you would build instead — and note
that you already built it in Assignment 9, because a permission-gated view on your own site is the
answer.

```bash
git add .
git commit -m "Unit 5: custom admin site, view overrides, branding, read-only legacy admin"
git push
```

---

## Submission Checklist

- [ ] `/admin/reports/` renders, requires staff, and uses `each_context`
- [ ] The report is **one** query, not one per genre
- [ ] Custom URLs come before `super().get_urls()`
- [ ] Every model registered before this assignment still appears in the admin
- [ ] The changelist shows totals for the **filtered** queryset
- [ ] The bulk publish action still works — the `try` guard is there and I tested it
- [ ] My `change_list.html` override is model-specific, not global
- [ ] `change_view` adds extra context and handles `get_object()` returning `None`
- [ ] `base_site.html` extends `admin/base.html` and the branding shows
- [ ] Legacy models are registered view-only; there is no save button anywhere
- [ ] Deleting a user does not touch the legacy database
- [ ] `docs/admin-boundaries.md` covers all four sections, including the filled-in table
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 25% | The custom admin page works, is secured with `admin_view`, and is query-efficient |
| 25% | View overrides are correct, including the failure cases the obvious version misses |
| 15% | Branding and model-specific templates are done the non-recursive, non-global way |
| 15% | The legacy admin is genuinely read-only at both layers |
| 20% | The boundary argument shows judgement — the decision table is the real assessment |

---

## Stretch Goals

Optional, unmarked, useful.

- **`django-unfold` or `django-jazzmin`** on a branch. Compare the effort with your three CSS
  variables and decide whether the dependency earns its place.
- **A custom `SimpleListFilter`** for "added this month / this year / older" in the sidebar.
- **`get_readonly_fields` by permission**, so editors see a read-only `is_published` while
  publishers get a checkbox. One method, two interfaces, no duplicate `ModelAdmin`.
- **`LogEntry`.** The admin records every change in `django.contrib.admin.models.LogEntry`. Query it
  and build a "recent activity" panel for your report page — free audit trail you already had.
- **Admin actions with an intermediate page.** A bulk action that asks a follow-up question before
  acting. This is the boundary in miniature: try it, and note where it starts feeling like fighting
  the framework.

---

## Where to Next

Unit 5 is delivered. Your application handles requests through a pipeline you wrote, talks to a
database you did not design, and gives staff a real internal tool.

It still speaks one language, runs with `DEBUG = True`, and has never left your laptop.

← [Assignment 13 — Inherit Someone Else's Database](legacy-database-integration.md)

- [Internationalization and Localization](../unit-6/internationalization-and-localization.md)
- [Unit 6 — Class Slides](../unit-6/slides.md)

→ **[Assignment 15 — Make It Speak Nepali](../unit-6/speaking-two-languages.md)**

---
