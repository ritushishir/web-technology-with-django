---
title: Assignment 6 · Delete Half Your Views
---

# Assignment 6 — Delete Half Your Views

**Due: before Assignment 7.** · **Effort: two to three hours.** ·
**Needs:** [Assignment 5](../unit-2/forms-and-user-submissions.md) finished — working function-based
views and a `SongForm` over the `Song` model.

---

## Why This Exists

Open `songs/views.py` and read it honestly. `song_list`, `song_detail`, and `song_create` — plus
`song_edit` and `song_delete` if you took Assignment 5's stretch goals — are all the same shape:
fetch an object or a queryset, build a form if there is one, branch on `request.method`, save,
redirect. You changed the nouns and retyped the structure.

Django noticed this about ten years before you did. This assignment replaces those functions with
five classes, most of which are three lines long, and then asks you to prove the site still works
identically.

!!! note "If you skipped the edit and delete stretch goals"

    You are not behind. Build them here as `SongUpdateView` and `SongDeleteView` — in generic-view
    form they are four lines each, which is rather the point. The only extra work is the two
    templates, `song_form.html` (you already have it) and `song_confirm_delete.html`. The point is not that classes are better — it is that **you should only be
writing the part that is specific to your application.**

The second half of the assignment tidies the URLconf that all of this hangs off: namespaces, named
patterns, reverse lookups, and passing options from the URL into the view.

!!! quote "The trade you are making"

    Function-based views show you everything and make you write everything. Generic views write
    almost everything and show you almost nothing. When a generic view does something you did not
    ask for, the answer is in a parent class you have never opened — so the price of the brevity is
    knowing where to look.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| Five generic class-based views replacing your function-based ones | `songs/views.py`, considerably shorter |
| Identical behaviour to Assignment 5, plus full CRUD | Every page still works; edit and delete now exist |
| A namespaced URLconf | `{% url 'songs:song_list' %}` throughout |
| `get_absolute_url()` on the model | `success_url` appears nowhere for create/update |
| A paginated list page | `/songs/?page=2` works |
| An archive view fed by URLconf options | `/songs/archive/2007/` and `/songs/archive/2007/8/` |

**Submit:** the repository URL, plus the before/after line count of `songs/views.py`.

---

## Part A — Before You Change Anything

```bash
git switch -c generic-views
wc -l songs/views.py
```

Write that number down. You are going to quote it at the end.

Then open your templates and note their names:

```plaintext
songs/templates/songs/song_list.html
songs/templates/songs/song_detail.html
songs/templates/songs/song_form.html
songs/templates/songs/song_confirm_delete.html     ← create this if you have not yet
```

!!! quote "A coincidence that is not a coincidence"

    Those are **exactly** the four filenames Django's generic views look for by default:
    `<app>/<model>_list.html`, `<model>_detail.html`, `<model>_form.html`,
    `<model>_confirm_delete.html`. Assignment 5 told you to name them that way without saying why.
    This is why. Conventions are only free if you follow them before you need them.

---

## Part B — Function, Then Class

Before the generic views, write **one** plain `View` subclass by hand, so you see what the generic
ones are subclasses of:

```python title="songs/views.py — temporary, for understanding"
from django.views import View
from django.shortcuts import render, redirect

from .forms import SongForm


class SongCreateRaw(View):
    def get(self, request):
        return render(request, 'songs/song_form.html', {'form': SongForm()})

    def post(self, request):
        form = SongForm(request.POST)
        if form.is_valid():
            song = form.save()
            return redirect('song_detail', song_id=song.id)
        return render(request, 'songs/song_form.html', {'form': form})
```

Compare it with your `song_create` function. The logic is identical; `if request.method == 'POST'`
has become a method name. That is the whole idea of a class-based view, and everything else Django
adds is built on top of it.

```python title="songs/urls.py"
path('new-raw/', views.SongCreateRaw.as_view(), name='song_create_raw'),
```

`as_view()` is what turns the class back into the callable Django's URL resolver expects. Visit the
page, confirm it works, then delete this class — you will not be keeping it.

---

## Part C — The Five Generic Views

```python title="songs/views.py"
from django.contrib import messages
from django.urls import reverse_lazy
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView

from .forms import SongForm
from .models import Song


class SongListView(ListView):
    model = Song
    context_object_name = 'songs'
    paginate_by = 5

    def get_queryset(self):
        return Song.objects.filter(is_published=True).order_by('-release_date')

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['total_published'] = self.get_queryset().count()
        return context


class SongDetailView(DetailView):
    model = Song


class SongCreateView(CreateView):
    model = Song
    form_class = SongForm

    def form_valid(self, form):
        messages.success(self.request, "Song added.")
        return super().form_valid(form)


class SongUpdateView(UpdateView):
    model = Song
    form_class = SongForm

    def form_valid(self, form):
        messages.success(self.request, "Song updated.")
        return super().form_valid(form)


class SongDeleteView(DeleteView):
    model = Song
    success_url = reverse_lazy('songs:song_list')
```

That is every CRUD operation on your site. Five things are worth stopping on:

**`form_class = SongForm`, not `fields = [...]`.** Both work. `fields` makes Django generate a
throwaway `ModelForm` — and throws away your labels, your widgets, and any `clean_<field>` or
`clean()` methods you wrote. Those rules would silently stop running and the form would still appear
to work. Use `form_class` whenever you have a form worth keeping.

If you have no custom validation yet, add `clean_title` now — reject titles under five characters —
so there is something to notice when it stops running.

**`get_queryset()` is where your filtering goes.** `model = Song` alone means "every row". Override
`get_queryset` and the list view answers your question instead of Django's.

**`get_context_data()` is where extra context goes,** and it must call `super()` first and return the
result. Forget the `super()` call and you lose `page_obj`, `object_list`, and everything else the
view was about to pass.

**`form_valid()` is the hook for "do something else on success".** Call `super().form_valid(form)`
and it saves the object and issues the redirect — so your extra work goes *before* the `return`.

**`reverse_lazy`, not `reverse`.** `success_url` is evaluated when the class body is read, which
happens while Django is still loading and the URLconf may not exist yet. `reverse_lazy` defers the
lookup until it is actually needed. Swap it for `reverse` and read the error you get — it is a
confusing one, and it is worth recognising.

### Why `SongCreateView` and `SongUpdateView` have no `success_url`

Because the model is about to tell them where to go:

```python title="songs/models.py"
from django.urls import reverse


class Song(models.Model):
    ...

    def get_absolute_url(self):
        return reverse('songs:song_detail', args=[self.pk])
```

`CreateView` and `UpdateView` both call `get_absolute_url()` on the saved object when no
`success_url` is set. One method on the model, and both views know where to redirect — and so will
the sitemap and the feed you build in Assignment 8.

### Templates: two small changes

`DetailView` gives the template `song` (from the model name) and `object`. Your detail template
already uses `song`, so it needs nothing.

`ListView` would give you `song_list` and `object_list`; `context_object_name = 'songs'` keeps the
name your template already uses.

Pagination needs markup, because Django will not invent your navigation:

```html title="songs/templates/songs/song_list.html"
{% if is_paginated %}
  <nav class="pagination">
    {% if page_obj.has_previous %}
      <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
    {% endif %}
    <span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>
    {% if page_obj.has_next %}
      <a href="?page={{ page_obj.next_page_number }}">Next</a>
    {% endif %}
  </nav>
{% endif %}
```

Note `?page=2` — state in a query string, not a URL path. Assignment 10 looks at where else state
can live; here just notice that the page number never touches your URL patterns.

### Messages need somewhere to appear

`form_valid` is now queueing messages that nothing displays. Add this to `base.html`, once:

```html title="templates/base.html"
{% if messages %}
  <ul class="messages">
    {% for message in messages %}<li class="{{ message.tags }}">{{ message }}</li>{% endfor %}
  </ul>
{% endif %}
```

---

## Part D — URLconf Tricks

### Namespacing

Your project is going to grow a `feedback` app, an `accounts` app, and more. Two apps both wanting a
URL named `detail` is a matter of time.

```python title="songs/urls.py"
from django.urls import path

from . import views

app_name = 'songs'

urlpatterns = [
    path('', views.SongListView.as_view(), name='song_list'),
    path('new/', views.SongCreateView.as_view(), name='song_create'),
    path('archive/<int:year>/', views.song_archive, {'month': None}, name='song_archive'),
    path('archive/<int:year>/<int:month>/', views.song_archive, name='song_archive_month'),
    path('<int:pk>/', views.SongDetailView.as_view(), name='song_detail'),
    path('<int:pk>/edit/', views.SongUpdateView.as_view(), name='song_edit'),
    path('<int:pk>/delete/', views.SongDeleteView.as_view(), name='song_delete'),
]
```

!!! warning "`namespace=` on its own will not work"

    [The notes](advanced-url-dispatching.md#urlconf-tricks) show
    `include('songs.urls', namespace='songs')`. Try it without setting `app_name` in
    `songs/urls.py` and Django refuses:

    ```plaintext
    ImproperlyConfigured: Specifying a namespace in include() without providing an app_name is not supported.
    ```

    Set `app_name` in the included module and plain `include('songs.urls')` namespaces it for you.
    The `namespace=` argument is for the rarer case of mounting the *same* app twice under two
    different names.

**This breaks every `{% url %}` tag you have written.** That is the assignment, not an accident:

```html
{% url 'song_list' %}      →  {% url 'songs:song_list' %}
{% url 'song_detail' song.id %}  →  {% url 'songs:song_detail' song.id %}
```

Also update `reverse()` in `get_absolute_url`, the `success_url` on `SongDeleteView`, and anything in
`geetshala/urls.py` pointing at `song_list`. Then click every link on every page. A `NoReverseMatch`
is Django telling you precisely which one you missed, which is more than most frameworks offer.

??? tip "`<int:pk>` instead of `<int:song_id>`"

    Generic detail, update, and delete views look for a URL keyword called `pk` (or `slug`). Keep
    `song_id` and you get `AttributeError: Generic detail view must be called with either an object
    pk or a slug`. Renaming the capture group is the fix — and note that your function-based
    `song_archive` below is free to name its captures whatever it likes, because nothing generic is
    reading them.

### Extra options from the URLconf

Not everything should become a class. An archive page is a good place to see the last URLconf
feature — passing a fixed dictionary of extra arguments into the view:

```python title="songs/views.py"
from django.shortcuts import render


def song_archive(request, year, month=None):
    songs = Song.objects.filter(is_published=True, release_date__year=year)
    if month:
        songs = songs.filter(release_date__month=month)
    return render(request, 'songs/song_archive.html', {
        'songs': songs,
        'year': year,
        'month': month,
    })
```

Two URL patterns, one view. The first pattern passes `{'month': None}` explicitly from the URLconf;
the second lets the URL capture supply it. Visit `/songs/archive/2007/` and `/songs/archive/2007/8/`
and confirm both work.

??? tip "But the default argument already does that"

    It does — `month=None` in the signature would be enough here, and the extra-options dictionary
    is doing nothing you could not do in Python. Its real use is passing *configuration* the URL
    cannot express: `{'template_name': 'songs/archive_compact.html'}` to reuse one view at two URLs
    with different output. Know the feature; reach for it rarely.

### `reverse()` in Python

`{% url %}` is for templates. In Python, use `reverse`:

```python
from django.urls import reverse

reverse('songs:song_list')                 # '/songs/'
reverse('songs:song_detail', args=[3])     # '/songs/3/'
reverse('songs:song_archive', kwargs={'year': 2007})
```

Try all three in `manage.py shell`. Hardcoding `'/songs/3/'` anywhere in your project is now a
defect: change the URL pattern once and every hardcoded string is silently wrong.

---

## Part E — Prove Nothing Broke

Walk the whole site by hand, on a fresh server start, without touching a terminal:

| # | Step | What it proves |
|---|---|---|
| 1 | `/` lists songs, five per page | `ListView` with `get_queryset` and `paginate_by` |
| 2 | Page 2 works, and the controls vanish on a short list | `is_paginated` and `page_obj` |
| 3 | A song's detail page opens from the list | `DetailView` and `get_absolute_url` |
| 4 | Add a song; submit it with bad input first | `CreateView` kept `SongForm`'s validation |
| 5 | A valid submission lands on the new song's detail page | `get_absolute_url` as the success URL |
| 6 | Edit that song; the form arrives pre-filled | `UpdateView` and `instance` |
| 7 | Delete it; GET confirms, POST removes | `DeleteView` and `success_url` |
| 8 | `/songs/archive/2007/` and `/songs/archive/2007/8/` | Two patterns, one view, extra options |
| 9 | Every nav and header link on every page | Namespacing is complete — no `NoReverseMatch` |
| 10 | A flash message appears after each save | `form_valid` and the `messages` block |

Step 4 is the one that matters most: if a three-character title is now accepted, `form_class` is
missing and Django generated a throwaway form that discarded your validation.

Then:

```bash
wc -l songs/views.py
git add .
git commit -m "Unit 3: generic views, namespaced URLs, pagination, archive"
git switch main && git merge generic-views && git push
```

---

## Submission Checklist

- [ ] `songs/views.py` uses `ListView`, `DetailView`, `CreateView`, `UpdateView`, and `DeleteView`
- [ ] `SongForm` is still in use via `form_class` — my custom validation still rejects bad input
- [ ] `get_queryset()` limits the list to published songs
- [ ] `get_context_data()` adds at least one extra variable, and calls `super()`
- [ ] `form_valid()` queues a message, and `base.html` displays messages
- [ ] `get_absolute_url()` exists on `Song`, and create/update have no `success_url`
- [ ] `songs/urls.py` sets `app_name`, and **every** `{% url %}` uses the `songs:` prefix
- [ ] No `NoReverseMatch` anywhere — I clicked every link on every page
- [ ] `/songs/?page=2` works and the pagination controls appear only when needed
- [ ] `/songs/archive/2007/` and `/songs/archive/2007/8/` both work from two patterns and one view
- [ ] I used `reverse()` in the shell for all three forms
- [ ] All ten walkthrough steps pass, on a fresh server start
- [ ] The before/after line count of `songs/views.py` is in my commit message
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 30% | The five generic views work and the site behaves exactly as before |
| 20% | The extension points are used correctly — `get_queryset`, `get_context_data`, `form_valid`, `form_class` |
| 20% | Namespacing is complete and consistent; nothing is hardcoded |
| 15% | `get_absolute_url` is present and actually relied upon |
| 15% | Pagination and the archive view work, including the two-patterns-one-view arrangement |

---

## Stretch Goals

Optional, unmarked, useful.

- **Read the source.** `python -c "from django.views.generic import ListView; import inspect;
  print(inspect.getmro(ListView))"` prints the eight classes `ListView` is assembled from. Find
  which one defines `get_queryset`.
- **Add a slug.** Give `Song` a `SlugField`, use `<slug:slug>` in the detail URL, and set
  `slug_field`/`slug_url_kwarg` on the detail view. Then work out what happens to old `/songs/3/`
  links — Unit 4's `redirects` app is the answer.
- **`ArchiveIndexView` and `YearArchiveView`** are generic views built for exactly the page you
  wrote by hand. Rewrite `song_archive` with one and compare.
- **Mixins.** Write a `PublishedOnlyMixin` with a `get_queryset` that filters to published songs, and
  use it on both the list and detail views. This is the reuse argument for CBVs, in miniature.
- **Keep a function.** Pick one view that reads better as a function and leave it that way, then
  write one sentence defending the choice. "Always use CBVs" is a slogan, not an argument.

---

## Where to Next

Your views are as short as they will get. The templates they render are still doing everything by
hand.

← [Assignment 5 — Let Visitors Type Things In](../unit-2/forms-and-user-submissions.md)

→ **[Assignment 7 — Teach the Template Engine New Words](extending-the-template-engine.md)**

---
