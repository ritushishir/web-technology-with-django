---
title: Assignment 5 · Forms - Let Visitors Create Records
---

# Assignment 5 - Let Visitors Create Records

**Due: before the first session of Unit 3.** · **Effort: about three hours.** ·
**Needs:** [Assignment 4](running-the-site-from-the-admin.md) finished — a customised admin over the
`Song` model.

---

## Why This Exists

Everything your site has done so far is *read*. The database fills up through the shell or the
admin, both of which require you to trust the person at the keyboard completely.

This assignment opens the door the other way: a form on a public page, filled in by someone you have
never met, whose input you must assume is wrong, malicious, or both until proven otherwise. Django's
form system exists because writing that check by hand, correctly, every time, is something nobody
has ever managed.

By the end of it your project is a demoable application: browse songs, add one, and send feedback —
all from the browser, none of it from a terminal. The stretch goals take it the rest of the way to
full CRUD.

!!! danger "The rule that has no exceptions"

    Data arriving in `request.POST` is a **claim**, not a fact. It has not been validated, typed, or
    cleaned, and the browser that sent it may not have been a browser. The only version of it you
    are allowed to trust is `form.cleaned_data`, after `form.is_valid()` returned `True`.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A feedback page using `forms.Form` | `/feedback/` accepts a submission and thanks the visitor |
| A song submission page using `forms.ModelForm` | `/songs/new/` adds a song that appears on `/` |
| CSRF protection on every form | `{% csrf_token %}` present, and the 403 seen once on purpose |

**Submit:** the repository URL.

---

## Part A — A Standard Form: Feedback

A `forms.Form` is for input that is **not** a database row. Feedback about your site is exactly
that: you want it validated and delivered, not stored as a first-class model.

```bash
python manage.py startapp feedback
```

Add `'feedback'` to `INSTALLED_APPS`. Skipping this is the reason your template will not be found.

### The form

```python title="feedback/forms.py"
from django import forms


class FeedbackForm(forms.Form):
    name = forms.CharField(label='Your name', max_length=100)
    email = forms.EmailField(label='Your email')
    message = forms.CharField(
        label='Your feedback',
        widget=forms.Textarea(attrs={
            'rows': 5,
            'placeholder': 'What worked, what did not?',
        }),
    )
```

Three things are happening in that class, and they are worth naming separately:

| Piece | Job |
|---|---|
| **Field** (`EmailField`) | Validates and converts. You never wrote an email check — and the one you would have written would have been worse. |
| **Widget** (`Textarea`) | Presentation only. It decides the HTML element and its attributes, nothing about correctness. |
| **`clean_<field>`** | Your rule, run *after* the field's own validation, returning the value it approves. |

### The view — one function, two paths

```python title="feedback/views.py"
from django.shortcuts import render, redirect

from .forms import FeedbackForm


def feedback_view(request):
    if request.method == 'POST':
        form = FeedbackForm(request.POST)          # bound: has data
        if form.is_valid():
            # do other stuff here
            return HTTPResponse('Thanks for the feedback')
    else:
        form = FeedbackForm()                      # unbound: blank

    return render(request, 'feedback/feedback.html', {'form': form})

```
---

### The template

```html title="feedback/templates/feedback/feedback.html"
{% extends "base.html" %}

{% block content %}
  <h1>Tell us what you think</h1>

  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Send feedback</button>
  </form>
{% endblock %}
```

It **extends `base.html`**. The form is a page on your site, not a stray document — the nav and
header you built in Unit 1 belong on it.

!!! danger "Remove `{% csrf_token %}` once, on purpose"

    Delete it, submit, and read the 403 page Django gives you. Then put it back. Cross-Site Request
    Forgery is the attack where another site submits this form on your logged-in visitor's behalf,
    and that one tag is the whole defence. You should know what its absence looks like so you
    recognise it at 2am.

### The URLs

```python title="feedback/urls.py"
from django.urls import path

from . import views

urlpatterns = [
    path('', views.feedback_view, name='feedback'),
]
```

```python title="geetshala/urls.py"
path('feedback/', include('feedback.urls')),
```

Then add a **Feedback** link to the nav in `base.html`. A form nobody can find is a form nobody
fills in.

---

## Part B — A ModelForm: Adding Songs

A `ModelForm` builds itself from the model. You declared those fields once in `models.py`; declaring
them again in a form would be two sources of truth waiting to disagree.

```python title="songs/forms.py"
from django import forms

from .models import Song


class SongForm(forms.ModelForm):
    class Meta:
        model = Song
        fields = ['title', 'genre', 'lyrics', 'release_date', 'is_published']
        labels = {
            'title': 'Title of the song',
            'release_date': 'When was it released?',
            'is_published': 'Should this song be in the portal?',
        }
        widgets = {
            'lyrics': forms.Textarea(attrs={'rows': 10}),
            'release_date': forms.DateInput(attrs={'type': 'date'}),
        }

```

### Create and update — one view, or two?

`ModelForm` differs from `Form` in exactly one place: `instance`.

```python title="songs/views.py"
from django.shortcuts import render, redirect, get_object_or_404

from .forms import SongForm
from .models import Song

def song_create(request):
    if request.method == 'POST':
        form = SongForm(request.POST)
        if form.is_valid():
            song = form.save()
            return redirect('song_detail', song_id=song.id)
    else:
        form = SongForm()
    return render(request, 'songs/song_form.html', {'form': form, 'heading': 'Add a song'})

```

Same GET/POST shape as the feedback view, with one difference: `form.save()` writes the row for you,
because the form knows which model it came from. There is no `cleaned_data` to unpack and no `Song(...)`
to construct.

`redirect('song_detail', song_id=song.id)` is Post/Redirect/Get — after a successful POST, send the
browser somewhere on a plain GET. Return a rendered page instead and refreshing resubmits the form,
which is how people end up with the same song in their catalogue three times.

```python title="songs/urls.py"
urlpatterns = [
    path('', views.song_list, name='song_list'),
    path('new/', views.song_create, name='song_create'),
    path('<int:song_id>/', views.song_detail, name='song_detail'),
]
```
---

## Part C — Commit

```bash
pip freeze > requirements.txt
git add .
git commit -m "Unit 2: feedback form and song submission form"
git push
```

Update your README's **What works so far** section. It still claims your data comes from a hardcoded
list in `songs/views.py`. Three assignments ago, that was true.

---

## Submission Checklist

- [ ] `/feedback/` renders, displays thank you note while submitting
- [ ] `/songs/new/` creates a song and it appears on `/`
- [ ] The README describes what the project does *now*
- [ ] Everything is pushed

---

## Stretch Goals

Optional, unmarked, useful.

- **Add an edit page.** `/songs/<id>/edit/`, using the *same* `SongForm` and the *same*
  `song_form.html`. The only difference from `song_create` is `instance`:

    ```python
    def song_edit(request, song_id):
        song = get_object_or_404(Song, pk=song_id)
        if request.method == 'POST':
            form = SongForm(request.POST, instance=song)      # bound to an existing row
            if form.is_valid():
                form.save()
                return redirect('song_detail', song_id=song.id)
        else:
            form = SongForm(instance=song)                    # pre-filled from the database
        return render(request, 'songs/song_form.html',
                      {'form': form, 'heading': f'Edit {song.title}'})
    ```

    `instance=song` is the entire difference between "create a row" and "update this row" —
    `form.save()` works out whether to issue an `INSERT` or an `UPDATE` on its own. Check that
    editing a song **changes** it rather than creating a second copy; forgetting `instance=` on the
    POST branch is exactly how that bug happens.

- **Add a delete flow that cannot happen by accident.** `/songs/<id>/delete/` shows a confirmation
  page on GET and only deletes on POST:

    ```python
    def song_delete(request, song_id):
        song = get_object_or_404(Song, pk=song_id)
        if request.method == 'POST':
            song.delete()
            return redirect('song_list')
        return render(request, 'songs/song_confirm_delete.html', {'song': song})
    ```

    ```html title="songs/templates/songs/song_confirm_delete.html"
    {% extends "base.html" %}
    {% block content %}
      <h1>Delete “{{ song.title }}”?</h1>
      <p>This cannot be undone.</p>
      <form method="post">
        {% csrf_token %}
        <button type="submit">Yes, delete it</button>
        <a href="{% url 'song_detail' song.id %}">Cancel</a>
      </form>
    {% endblock %}
    ```

    **A GET request must never change anything.** If `/songs/3/delete/` deleted on GET, then a link,
    a bookmark, a browser prefetch, or a search engine crawler could empty your catalogue without
    anyone clicking anything. GET shows the confirmation; POST performs the deletion. That is not a
    Django rule — it is how HTTP is defined.

    Then add **Edit** and **Delete** links to `song_detail.html`.

---

## Where to Next

Unit 2 is delivered. You have a database, an ORM, an administrative interface, and forms — which is
most of what a content application is.

Look at `songs/views.py`. `song_list`, `song_detail`, and `song_create` — plus `song_edit` and
`song_delete` if you took the stretch goals — are the same handful of lines with different nouns.
Django noticed this too.

← [Assignment 4 — Run the Site from the Admin](running-the-site-from-the-admin.md)

- [Working with Generic Views](../unit-3/working-with-generic-views.md) — where those four functions
  become four class names
- [Advanced URL Dispatching](../unit-3/advanced-url-dispatching.md)
- [Unit 3 — Class Slides](../unit-3/slides.md)

---
