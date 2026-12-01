---
title: Assignment 2 · Make the Front Door Work
---

# Assignment 2 — Make the Front Door Work

**Due: before the first session of Unit 2.** · **Needs:** [Assignment 1](project-on-github.md) finished —
this work gets committed to that repository.

---

## Why This Exists

Visit `http://127.0.0.1:8000/` right now. You get Django's rocket, or a 404 listing your patterns.
Neither is a website. Nobody types `/songs/` to reach a site's home page — they type the domain and
expect something.

This is also the last thing standing between you and Unit 2. The second half of this assignment is
the handful of checks that make sure Unit 2 starts with a working database session instead of a
troubleshooting session.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| `/` serves the list of songs | A screenshot, or a live demo in class |
| A reasoned choice, written down | One sentence in your README |
| A project ready for a real database | Database server confirmed running |

---

## Part A — Make `/` Work

There are two reasonable ways to do it, and they differ in a way worth understanding.

=== "Option A — Redirect (recommended)"

    Keep `/songs/` as the one true address for the song list, and make `/` send visitors there.

    ```python title="geetshala/urls.py"
    from django.contrib import admin
    from django.urls import path, include
    from django.views.generic import RedirectView

    urlpatterns = [
        path('admin/', admin.site.urls),
        path('', RedirectView.as_view(pattern_name='song_list'), name='home'),
        path('songs/', include('songs.urls')),
    ]
    ```

    `RedirectView` is a **class-based view** — Django ships a small library of them and Unit 3
    covers the family properly. `pattern_name='song_list'` means *look up the URL named
    `song_list` and send the browser there*, so it survives you renaming `/songs/` later.

    **Trade-off:** the browser makes two requests, and the address bar changes to `/songs/`.
    In exchange the song list has exactly one canonical URL, which keeps `{% url %}`, and
    Unit 3's sitemaps, unambiguous.

=== "Option B — Serve the app at the root"

    Mount the `songs` app at `/` instead of `/songs/`.

    ```python title="geetshala/urls.py"
    from django.contrib import admin
    from django.urls import path, include

    urlpatterns = [
        path('admin/', admin.site.urls),
        path('', include('songs.urls')),
    ]
    ```

    Now `/` is the song list and `/1/` is a song's detail page — one request, no redirect.

    **Trade-off:** `/songs/1/` stops existing, detail URLs become bare numbers, and the root
    namespace is now spoken for. When Unit 4 adds `users` and later units add more apps, every
    new app has to work around `songs` owning `/`.

**Pick one, and write one sentence in your README saying which and why.** There is no wrong answer
here; there is a wrong *reason*, which is "it was the first thing that worked."

### Update the nav

The `base.html` you built in Session 4 links its title and nav to `song_list`. If you took Option A
you now have a `home` pattern, so point the site title at it:

```html title="templates/base.html"
<header>
  <h1><a href="{% url 'home' %}">Geetshala</a></h1>
</header>

<nav>
  <a href="{% url 'home' %}">Home</a> ·
  <a href="{% url 'song_list' %}">All songs</a>
</nav>
```

One edit, both pages — which is exactly what
[template inheritance](django-template-system.md#template-inheritance) bought you.

!!! warning "If the header is still pasted into each template"

    Then this is two edits, not one, and you will miss the second. Fix that first: the header, nav,
    and footer belong in `base.html` and nowhere else, and every child template starts with
    `{% extends "base.html" %}`.

!!! tip "Prove it, do not assume it"

    Restart the server and check by hand:

    | URL | Expected |
    |---|---|
    | `/` | The song list (via a redirect, or directly) |
    | `/songs/` | The song list — Option A only |
    | `/songs/1/` | One song's detail page — Option A only |

    Then click every nav link on every page. A `NoReverseMatch` means a `{% url %}` name in a
    template does not match any `name=` in your `urls.py`.

---

## Part B — Leave It Ready for Unit 2

Three checks. None take long, and all of them are miserable to discover during a live session.

### Confirm your database server runs

Unit 2 connects Django to MySQL or PostgreSQL. Confirm the server is alive **now**, while there is
time to fix it:

```bash
mysql -u root -p        # or: psql -U postgres
```

You should reach the shell. If you do not, bring the exact error to class — that is the first thing
we sort out.

### Re-freeze your dependencies

If you installed anything since [Assignment 1](project-on-github.md), the file is stale:

```bash
pip freeze > requirements.txt
```

### Do not touch `SECRET_KEY` yet

It is sitting in `settings.py` in plain text and it *has* been pushed to GitHub. That is a genuine
problem, and Unit 2's [Environment Variables](../unit-2/using-environment-variables.md) session is
where we fix it properly. Leave it for now — just know that you know.

### Final commit

```bash
git add .
git commit -m "Assignment 2: root URL serves the song list"
git push
```

---

## Submission Checklist

- [ ] `/` shows the list of songs
- [ ] `/songs/1/` shows a song detail page (Option A) or its equivalent (Option B)
- [ ] Every nav and header link works from every page — no `NoReverseMatch` anywhere
- [ ] The README says which root-URL option I chose and why
- [ ] `requirements.txt` is current
- [ ] My database server starts and I can reach its shell
- [ ] Everything is **pushed** — `git status` says the working tree is clean and up to date

**Submit the repository URL.**

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 45% | `/` works, and every internal link still resolves |
| 30% | The choice was made deliberately, and the reasoning is written down |
| 25% | The project is ready for Unit 2 — dependencies current, database server confirmed |

---

## Stretch Goals

Optional, unmarked, useful.

- **Add `/songs/about/`** and work out why it does *not* collide with `<int:song_id>/`. Be ready
  to explain it.
- **Handle a missing song** — `/songs/99/` currently raises `IndexError`. Make it return a 404
  instead. Unit 2 replaces your solution with `get_object_or_404`, so compare them when you get
  there.
- **Try the other option** on a branch. `git switch -c root-option-b`, implement it, see what
  breaks, then decide which one you actually prefer. This is what branches are for.
- **Hand the README to a classmate** and watch them try to run your project without your help.
  Every question they ask is a gap in the README.

---

## Where to Next

That is Unit 1 delivered. Unit 2 picks your project up exactly where you left it — and the first
thing it does is delete that hardcoded `SONGS` list.

← [Assignment 1 — Put Your Project on GitHub](project-on-github.md)

- [Models and the ORM](../unit-2/models-and-the-orm.md) — skim it before the session; no exercises,
  just read it once
- [Database Setup](../unit-2/database-setup.md) — what your MySQL or PostgreSQL server is for
- [Unit 2 — Class Slides](../unit-2/slides.md)

!!! quote "The thing to watch for in Unit 2"

    The templates you built in Session 4 will survive it **unchanged**. One line in the view
    changes — `SONGS` becomes `Song.objects.all()` — and every page keeps working. When that
    happens, remember it. That is the entire reason we separate the Model from the Template.

---
