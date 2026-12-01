---
title: Assignment 9 · Who Are You, and What May You Do?
---

# Assignment 9 — Who Are You, and What May You Do?

**Due: before Assignment 10.** · **Effort: three hours.** ·
**Needs:** [Assignment 8](../unit-3/non-html-output-and-discovery.md) finished.

---

## Why This Exists

Open an incognito window and go to `/songs/new/`. Add a song. Now go to any song and delete it.

You are not logged in. You are nobody. And your site let you do both.

This has been true since Assignment 5 and it is the single largest defect in your project. This
assignment fixes it, and in doing so separates two questions that beginners run together:

- **Authentication** — *who are you?* Login, logout, sessions, the `User` model.
- **Authorisation** — *what are you allowed to do?* Permissions, groups, and the checks that use
  them.

A site can answer the first perfectly and still be wide open, because being logged in is not the
same as being allowed.

!!! quote "The rule that catches people out"

    Hiding a link is not access control. If `/songs/3/delete/` still works when you type it in, then
    removing the Delete button from the template has changed nothing except how obvious the hole is.
    Every protected page protects **itself**, in the view, and the template merely reflects that.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| Login, logout, and signup pages | A new user can register and sign in |
| Every write view protected | `/songs/new/` redirects an anonymous visitor to login |
| A permission-gated publish action | A logged-in user without the permission gets 403 |
| An **Editors** group | Screenshot of the group's permission list |
| `created_by` recorded on new songs | The detail page shows who added it |
| Messages on every state change | Flash messages after login, logout, and save |

**Submit:** the repository URL, plus credentials for one editor account and one plain account so the
grader can see the difference.

---

## Part A — Wire Up Django's Auth Views

Django ships the login, logout, password-change, and password-reset views. You are writing templates,
not views.

```bash
python manage.py startapp accounts
```

Add `'accounts'` to `INSTALLED_APPS`.

```python title="geetshala/urls.py"
path('accounts/', include('django.contrib.auth.urls')),
path('accounts/', include('accounts.urls')),
```

That first line gives you `login`, `logout`, `password_change`, `password_reset`, and their
done/confirm pages — nine URL patterns, all named. The second is for the signup view you are about
to write, which Django does **not** ship.

```python title="geetshala/settings.py"
LOGIN_URL = 'login'
LOGIN_REDIRECT_URL = 'song_list' // check the namespace for song listing page
LOGOUT_REDIRECT_URL = 'song_list' 
```

### The templates Django is looking for

`LoginView` looks for `registration/login.html`. The folder name is fixed:

```html title="templates/registration/login.html"
{% extends "base.html" %}

{% block content %}
  <h1>Sign in</h1>

  {% if form.errors %}
    <p class="error-message">Wrong username or password.</p>
  {% endif %}

  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <input type="hidden" name="next" value="{{ next }}">
    <button type="submit">Sign in</button>
  </form>

  <p><a href="{% url 'signup' %}">Create an account</a></p>
{% endblock %}
```

That `next` hidden field is what sends someone back to the page they were trying to reach. Leave it
out and every login dumps the user on the home page having forgotten what they wanted.

!!! warning "Logout must be a POST"

    Since Django 5.0, `LogoutView` rejects GET. A `<a href="{% url 'logout' %}">` link will give you
    a 405. Use a form:

    ```html
    <form method="post" action="{% url 'logout' %}">
      {% csrf_token %}
      <button type="submit">Sign out</button>
    </form>
    ```

    This is not bureaucracy. A GET logout means any page on the internet can sign your users out by
    embedding `<img src="https://yoursite/accounts/logout/">`. Unit 6 names that class of bug.

### Signup, which you do have to write

```python title="accounts/views.py"
from django.contrib.auth import login
from django.contrib.auth.forms import UserCreationForm
from django.contrib import messages
from django.shortcuts import redirect, render


def signup(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            messages.success(request, f"Welcome, {user.username}.")
            return redirect('song_list')
    else:
        form = UserCreationForm()
    return render(request, 'registration/signup.html', {'form': form})
```

```python title="accounts/urls.py"
from django.urls import path

from . import views

urlpatterns = [path('signup/', views.signup, name='signup')]
```

That is the same GET/POST form shape from Assignment 5, with `login(request, user)` added — which
creates the session that makes the browser "logged in" from then on.

### Show who is signed in

```html title="templates/base.html"
<nav>
  {% if user.is_authenticated %}
    <span>{{ user.username }}</span>
    <a href="{% url 'songs:song_create' %}">Add a song</a>
    <form method="post" action="{% url 'logout' %}">{% csrf_token %}<button>Sign out</button></form>
  {% else %}
    <a href="{% url 'login' %}">Sign in</a>
    <a href="{% url 'signup' %}">Register</a>
  {% endif %}
</nav>
```

`{{ user }}` is available in every template because of the `auth` context processor — one of the four
you were told not to delete in Assignment 7.

---

## Part B — Actually Protect the Views

Your views are classes now, so the decorator form does not apply directly. Use the mixins:

```python title="songs/views.py"
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin


class SongCreateView(LoginRequiredMixin, CreateView):
    model = Song
    form_class = SongForm

    def form_valid(self, form):
        form.instance.created_by = self.request.user
        messages.success(self.request, "Song added.")
        return super().form_valid(form)


class SongUpdateView(LoginRequiredMixin, UpdateView):
    ...


class SongDeleteView(LoginRequiredMixin, PermissionRequiredMixin, DeleteView):
    model = Song
    permission_required = 'songs.delete_song'
    success_url = reverse_lazy('songs:song_list')
```

!!! danger "Mixin order is not a style choice"

    The mixin goes **first**, before the generic view. Python resolves methods left to right, so
    `LoginRequiredMixin` must get the chance to intercept before `CreateView` starts doing its job.
    Write `CreateView, LoginRequiredMixin` and the check silently never runs — no error, no warning,
    an unprotected page that looks protected.

    Verify it by logging out and visiting the URL. Every time.

For your function-based `song_archive` and the feedback view, the decorator form still applies:

```python
from django.contrib.auth.decorators import login_required, permission_required

@login_required
def some_view(request):
    ...
```

### Record who added each song

```python title="songs/models.py"
from django.conf import settings


class Song(models.Model):
    ...
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='songs_added',
    )
```

```bash
python manage.py makemigrations songs && python manage.py migrate songs
```

Three decisions in there:

**`settings.AUTH_USER_MODEL`, never `from django.contrib.auth.models import User`.** If this project
ever swaps in a custom user model, every direct import breaks and every migration that referenced it
has to be rewritten. The setting is indirection that costs nothing today.

**`on_delete=models.SET_NULL`.** Deleting a user should not delete the songs they contributed.
`CASCADE` here would mean removing one staff member erases part of your catalogue.

**`null=True`** because your existing songs have no author, and because Assignment 4 taught you what
happens otherwise.

### Capture the logged-in user when a song is saved

The field exists, but nothing fills it yet. The person adding the song must **not** choose who
added it. That comes from the session, not the form. Django has already attached the signed-in
user to every request as `request.user`. All you do is copy it onto the song before it is saved.

**1. Keep `created_by` out of the form.** If it is in `fields`, a dropdown of every user appears and
anyone can claim any song was added by anyone else:

```python title="songs/forms.py"
class SongForm(forms.ModelForm):
    class Meta:
        model = Song
        fields = ['title', 'genre', 'lyrics', 'release_date', 'is_published']   # no created_by
```

Use your own field list. The point is that `created_by` is not in it. Never use `fields = '__all__'`
here.

**2. Set it in the view.** In a `CreateView`, override `form_valid()`. It runs after validation
passes and before the object is written to the database:

```python title="songs/views.py"
class SongCreateView(LoginRequiredMixin, CreateView):
    model = Song
    form_class = SongForm

    def form_valid(self, form):
        form.instance.created_by = self.request.user   # the unsaved Song the form built
        messages.success(self.request, "Song added.")
        return super().form_valid(form)                # this line does the save
```

`form.instance` is the `Song` object the form is about to save. Set the attribute **before**
calling `super().form_valid(form)`. Set it after, and the row is already in the database without
an author.

If you still have a function-based create view, the same idea uses `commit=False`:

```python title="songs/views.py"
@login_required
def song_create(request):
    if request.method == 'POST':
        form = SongForm(request.POST)
        if form.is_valid():
            song = form.save(commit=False)      # build the Song, don't hit the DB yet
            song.created_by = request.user
            song.save()                         # now save, with the author set
            messages.success(request, "Song added.")
            return redirect('songs:song_detail', song_id=song.id)
    else:
        form = SongForm()
    return render(request, 'songs/song_form.html', {'form': form})
```

!!! warning "Login protection is what makes this safe"

    `request.user` for a visitor who is not signed in is an `AnonymousUser`, not a row in the user
    table. Assigning it to a `ForeignKey` raises
    `ValueError: Cannot assign "<django.contrib.auth.models.AnonymousUser ...>": "Song.created_by" must be a "User" instance.`
    `LoginRequiredMixin` / `@login_required` guarantees you never reach this line anonymously.
    It is one more reason the protection goes on the view.

**3. Leave it alone on edit.** `SongUpdateView` needs no `form_valid` change. Since
`created_by` is not a form field, editing a song never touches it, and the original author stays.

**4. Show it.** On the detail page:

```html title="templates/songs/song_detail.html"
<p>Added by {{ song.created_by|default:"unknown" }}</p>
```

Songs created before this migration have `created_by = NULL` and show "unknown". New ones show
the username. To check, sign in, add a song, and open it in `/admin/`. The **Created by** field
should name you.

To list a user's own contributions later, use the `related_name` you set:
`request.user.songs_added.all()`.

---

## Part C — Permissions and Groups

Django created four permissions for `Song` the moment you migrated it: `add_song`, `change_song`,
`delete_song`, `view_song`. Look at them:

```python
from django.contrib.auth.models import Permission
Permission.objects.filter(content_type__app_label='songs')
```

### A custom permission

Publishing is not the same as editing. Say so:

```python title="songs/models.py"
class Song(models.Model):
    ...

    class Meta:
        ordering = ('-release_date', 'title')
        ...
        permissions = [('can_publish_song', 'Can publish a song')]
```

Migrate, then use it:

```python title="songs/views.py"
from django.contrib.auth.decorators import permission_required
from django.shortcuts import get_object_or_404, redirect


@permission_required('songs.can_publish_song', raise_exception=True)
def song_publish(request, pk):
    if request.method != 'POST':
        return HttpResponseNotAllowed(['POST'])
    song = get_object_or_404(Song, pk=pk)
    song.is_published = True
    song.save()
    messages.success(request, f"“{song.title}” is now live.")
    return redirect(song)
```

Note `redirect(song)` — pass a model instance and Django calls `get_absolute_url()` on it.

`raise_exception=True` returns **403 Forbidden**. Without it, Django redirects to the login page —
which is nonsense for someone already logged in who simply is not allowed, and it makes the two
failures indistinguishable. Use `raise_exception=True` for permissions; leave it off for login.

### The group

Assigning permissions to individuals does not scale past about four people. Create an **Editors**
group in the admin (Authentication → Groups), give it `songs | song | Can add song`,
`Can change song`, and `Can publish a song` — but **not** `Can delete song` — and put one test user
in it.

Or in the shell, which is reproducible:

```python
from django.contrib.auth.models import Group, Permission, User

editors, _ = Group.objects.get_or_create(name='Editors')
editors.permissions.set(Permission.objects.filter(
    codename__in=['add_song', 'change_song', 'can_publish_song']))

user = User.objects.get(username='testeditor')
user.groups.add(editors)
```

A user holds every permission of every group they are in, plus any granted directly.

### Reflect permissions in templates

```html title="songs/templates/songs/song_detail.html"
{% if perms.songs.change_song %}
  <a href="{% url 'songs:song_edit' song.pk %}">Edit</a>
{% endif %}

{% if perms.songs.can_publish_song and not song.is_published %}
  <form method="post" action="{% url 'songs:song_publish' song.pk %}">
    {% csrf_token %}<button>Publish</button>
  </form>
{% endif %}

{% if perms.songs.delete_song %}
  <a href="{% url 'songs:song_delete' song.pk %}">Delete</a>
{% endif %}
```

`{{ perms }}` comes from the `auth` context processor too.

**This is presentation, not protection.** The view already refuses. This only stops users from being
shown buttons that would fail.

### The test matrix — do this, do not skip it

Make three accounts and walk the grid by **typing URLs directly**, not by clicking:

| | Anonymous | Plain user | Editor | Superuser |
|---|---|---|---|---|
| View `/songs/` | ✅ | ✅ | ✅ | ✅ |
| `/songs/new/` | → login | ✅ | ✅ | ✅ |
| `/songs/1/edit/` | → login | ✅ | ✅ | ✅ |
| `/songs/1/delete/` | → login | **403** | **403** | ✅ |
| Publish button | hidden | hidden | ✅ | ✅ |
| POST to publish URL directly | → login | **403** | ✅ | ✅ |

That last row is the one that matters. Use your browser's dev tools or `curl` to POST to the publish
URL as a plain user. If it succeeds, your check is in the template instead of the view.

**Put this table, filled in with what actually happened, in `docs/access-matrix.md`.**

---

## Part D — Commit

```bash
git add .
git commit -m "Unit 4: authentication, permissions, and groups"
git push
```

---

## Submission Checklist

- [ ] `/accounts/login/`, `/accounts/logout/` (POST), and `/accounts/signup/` all work
- [ ] Logging in from a protected page returns me to that page, not the home page
- [ ] `LoginRequiredMixin` is listed **before** the generic view in every class
- [ ] Anonymous visitors are redirected away from create, edit, and delete
- [ ] `delete_song` is permission-gated and returns **403**, not a login redirect
- [ ] The custom `can_publish_song` permission exists and its migration is committed
- [ ] An **Editors** group exists with add/change/publish but not delete
- [ ] `created_by` is set automatically and shown on the detail page
- [ ] It uses `settings.AUTH_USER_MODEL`, not a direct `User` import
- [ ] `docs/access-matrix.md` records the real result of every cell
- [ ] I POSTed to the publish URL as an unprivileged user and got 403
- [ ] Messages appear after login, signup, save, and publish
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 25% | Login, logout, and signup work correctly, including `next` and POST-only logout |
| 35% | Every write path is protected **in the view**, with the right failure mode for each |
| 25% | Permissions and groups are modelled sensibly, including the custom permission |
| 15% | The access matrix was genuinely tested, not filled in from expectation |

---

## Stretch Goals

Optional, unmarked, useful.

- **Object-level permission.** Let users edit only the songs they added: override
  `get_queryset()` on `SongUpdateView` to filter by `created_by=self.request.user`. Note that this
  produces a 404, not a 403 — and think about why that is arguably the better answer.
- **Password reset by email.** The views are already wired up by `auth.urls`; set
  `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'` and watch the reset email
  appear in your terminal.
- **`UserCreationForm` with email.** Subclass it to require an email address, and note how little
  code that takes.
- **`AUTHENTICATION_BACKENDS`.** Write a backend that also accepts an email address as the
  username. Assignment 13 goes further with this.
- **Count the queries** on a page for a logged-in user versus an anonymous one. Authentication is
  not free either.

---

## Where to Next

Your site knows who people are. It still forgets everything else about them the instant a request
ends.

← [Assignment 8 — Everything That Is Not a Web Page](../unit-3/non-html-output-and-discovery.md)

→ **[Assignment 10 — Remember the Visitor](sessions-and-state.md)**

---
