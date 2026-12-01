---
title: Assignment 4 · Run the Site from the Admin
---

# Assignment 4 — Run the Site from the Admin

**Due: before Assignment 5.** · **Effort: about two hours.** ·
**Needs:** [Assignment 3](songs-from-the-database.md) finished — a migrated `Song` model with real
rows in it.

---

## Why This Exists

Right now the only way to add a song is `python manage.py shell`. That is fine for you and
impossible for anyone else. Every content site has someone who owns the content and does not own a
terminal, and Django's answer to that is a complete administrative interface you get by writing
about fifteen lines.

This assignment has a second job. In Assignment 3 you migrated an **empty** table, which is the easy
case — nothing existed to be inconsistent with. Here you change a schema that already has rows in
it, which is the case you will face for the rest of your career, and the one Django stops and asks
you a question about.

!!! quote "The standard to aim for"

    Hand your laptop to someone who has never seen Django, ask them to add a song, and say nothing.
    If they can do it, the interface is finished. If you have to explain a column, it is not.

---

## What You Are Submitting

**Submit:** the repository URL, plus the screenshots above.

---

## Part A — Turn the Admin On

The admin is already installed; `django.contrib.admin` is in `INSTALLED_APPS` and
`path('admin/', admin.site.urls)` is in your project URLconf. What is missing is an account:

```bash
python manage.py createsuperuser
python manage.py runserver
```

Visit <http://127.0.0.1:8000/admin/> and log in. You will see **Groups** and **Users** and nothing of
yours, because registering a model is a thing you do, not a thing Django guesses.

```python title="songs/admin.py"
from django.contrib import admin

from .models import Song

admin.site.register(Song)
```

Reload. Working create, edit, delete, and list pages that nobody wrote — built by reading the
metadata already in your model.

---

## Part B — Make It Usable - Customization

The default admin is *functional*, not *usable*. A `lyrics` column showing 400 characters of
Devanagari across a list of fifty songs is technically a column. Shape it around the job:

```python title="songs/admin.py"
from django.contrib import admin

from .models import Song


@admin.register(Song)
class SongAdmin(admin.ModelAdmin):
    list_display = ('title', 'release_date', 'is_published')
    list_filter = ('is_published', 'release_date')
    search_fields = ('title', 'lyrics')
    ordering = ('-release_date',)
    list_editable = ('is_published',)
```

`@admin.register(Song)` is the decorator form of `admin.site.register(Song, SongAdmin)`. Both are
correct; pick one and be consistent.

| Option | What the content editor gets |
|---|---|
| `list_display` | Scannable columns instead of `Song object (1)` — this is where `__str__` stops being enough |
| `list_filter` | A sidebar: published/unpublished, one genre at a time, date ranges |
| `search_fields` | A search box over titles **and** lyrics — find the song you only remember a line of |
| `ordering` | Newest first, without anyone clicking a column header |
| `list_editable` | Publish and unpublish straight from the list, no round trip through the edit page |

---

## Part C — Commit

```bash
pip freeze > requirements.txt
git add .
git commit -m "Unit 2: genre and added_on fields, admin customisation, query measurement"
git push
```

---

## Where to Next

Staff can run the catalogue. Visitors still cannot contribute anything at all — and letting
strangers send you data is where security starts mattering.

← [Assignment 3 — Songs from the Database](songs-from-the-database.md)

→ **[Assignment 5 — Let Visitors Type Things In](forms-and-user-submissions.md)**

---
