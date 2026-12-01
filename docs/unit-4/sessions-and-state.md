---
title: Assignment 10 · Remember the Visitor
---

# Assignment 10 — Remember the Visitor

**Due: before Assignment 11.** · **Effort: about an hour and a half.** ·
**Needs:** [Assignment 9](accounts-and-permissions.md) finished.

---

## Why This Exists

HTTP has no memory. Every request arrives as though it were the first one your server has ever seen:
no history, no context, no idea that the same browser asked for something two seconds ago. Every
"logged in" banner, every shopping cart, every "recently viewed" list is an illusion built on top of
a protocol that offers none of it.

You already used that machinery in Assignment 9 without looking at it — `login(request, user)` wrote
to a session. This assignment opens the box: where that data lives, how long it survives, what it
costs, and when a plain cookie is the better tool.

!!! quote "The question to ask about every piece of state"

    *Who does this belong to, and how long should it live?* A user's theme preference, a guest's
    cart, a page number, a one-off "saved successfully" notice — those are four different answers,
    and using the wrong mechanism for any of them is how sites leak one person's data to another.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A written comparison of session backends | `docs/session-backends.md` |
| A recently-viewed list, per visitor | Works logged out; two browsers disagree |
| A cookie-backed preference | Survives a browser restart |
| Session security settings, explained | A table in `docs/session-backends.md` |

**Submit:** the repository URL and `docs/session-backends.md`.

---

## Part A — Look Inside a Session

Log in, then open your browser's developer tools → Application → Cookies. You have a `sessionid`
cookie holding something like `k8f3n2jd9s0a...`.

That string is **not your data**. It is a key. The data is on the server:

```python
python manage.py shell
```

```python
from django.contrib.sessions.models import Session
from django.utils import timezone

s = Session.objects.filter(expire_date__gt=timezone.now()).latest('expire_date')
print(s.session_key)          # matches your cookie
print(s.get_decoded())        # {'_auth_user_id': '1', '_auth_user_backend': ..., ...}
```

There is your login, as a row in a database table. `_auth_user_id` is the entire mechanism behind
"logged in".

**Now answer these in `docs/session-backends.md`:**

1. `get_decoded()` worked without a password. What does that tell you about who can read session
   data, and why does that make `SESSION_COOKIE_HTTPONLY` matter?
2. If you copied that `sessionid` value into another browser, what would happen? (Reason it out —
   do not do it to someone else's account.)
3. Delete the row and reload the site. What happens, and why is there no error?

### The four backends

Fill in this table in the same file, in your own words, with one sentence on when you would choose
each:

| `SESSION_ENGINE` | Where data lives | Survives a restart? | Cost per request |
|---|---|---|---|
| `...backends.db` (default) | | | |
| `...backends.cache` | | | |
| `...backends.cached_db` | | | |
| `...backends.signed_cookies` | | | |

!!! danger "`signed_cookies` is signed, not encrypted"

    The data travels in the cookie and the **user can read all of it** — base64 is not encryption.
    They cannot *change* it without your `SECRET_KEY`, which is what "signed" means. Put anything
    private in a `signed_cookies` session and you have published it to the person it is about.

    It is also capped by the 4 KB cookie limit, and it never expires server-side, so you cannot
    invalidate a session by force. Know all three before you choose it for its speed.

### Expiry, demonstrated

Add a temporary view that calls `request.session.set_expiry(60)`, hit it, and watch the session die
a minute later. Then try `set_expiry(0)` — the session ends when the browser closes — and confirm it.

| Setting | Effect |
|---|---|
| `SESSION_COOKIE_AGE` | Lifetime in seconds. Default `1209600` — two weeks |
| `SESSION_EXPIRE_AT_BROWSER_CLOSE` | `True` ends the session when the browser quits |
| `SESSION_COOKIE_HTTPONLY` | `True` (the default) hides the cookie from JavaScript — an XSS mitigation |
| `SESSION_COOKIE_SECURE` | `True` sends it only over HTTPS. **Must be `True` in production** |
| `SESSION_COOKIE_SAMESITE` | `'Lax'` by default; blocks the cookie on most cross-site requests |
| `SESSION_SAVE_EVERY_REQUEST` | Writes the session on every request — rolling expiry, more writes |

Set `SESSION_COOKIE_AGE` to something deliberate for your site and write one sentence on why.
`SESSION_COOKIE_SECURE` must come from your environment, not a hardcoded `True`, or local
development over HTTP stops working:

```python title="geetshala/settings.py"
SESSION_COOKIE_SECURE = not DEBUG
CSRF_COOKIE_SECURE = not DEBUG
```

---

## Part B — Recently Viewed

The first real use: a per-visitor list, no account required.

```python title="songs/views.py"
RECENT_LIMIT = 5


class SongDetailView(DetailView):
    model = Song

    def get(self, request, *args, **kwargs):
        response = super().get(request, *args, **kwargs)
        recent = request.session.get('recent_songs', [])
        pk = self.object.pk
        if pk in recent:
            recent.remove(pk)
        recent.insert(0, pk)
        request.session['recent_songs'] = recent[:RECENT_LIMIT]
        return response
```

```python title="songs/context_processors.py"
def recently_viewed(request):
    pks = request.session.get('recent_songs', [])
    if not pks:
        return {'recent_songs': []}
    songs = Song.objects.filter(pk__in=pks)
    by_pk = {s.pk: s for s in songs}
    return {'recent_songs': [by_pk[pk] for pk in pks if pk in by_pk]}
```

Register it alongside Assignment 7's processors, and show the list in `base.html`.

Three things worth noticing:

**Only primary keys go in the session.** Storing model instances would serialise a whole row into
your session table, and it would go stale the moment someone edits the song. Store the key, fetch
the object.

**One query, then reordered in Python.** `filter(pk__in=pks)` returns rows in database order, not
your order, so the dictionary rebuild puts them back. The alternative — a query per pk — is
Assignment 4's N+1 all over again.

**Mutating a list in place does not save it.**

```python
request.session['recent'].append(pk)     # silently lost
```

Django only writes the session when it sees an assignment to `request.session[...]`. Read the list
out, change it, assign it back — as above — or set `request.session.modified = True` yourself. This
bug wastes an hour of everyone's life exactly once.

**Test it in two browsers.** Chrome and Firefox, or one normal window and one incognito. Different
lists. That is what "per visitor" means, and seeing it is more convincing than being told.

---

## Part C — A Cookie

Sessions are server-side. Sometimes you want a small preference that costs nothing to store and does
not matter if it is lost:

```python title="songs/views.py"
def set_theme(request, theme):
    response = redirect(request.META.get('HTTP_REFERER', 'songs:song_list'))
    response.set_cookie(
        'theme', theme,
        max_age=60 * 60 * 24 * 365,
        httponly=False,     # the CSS switch is in JavaScript
        samesite='Lax',
    )
    return response
```

```python title="songs/context_processors.py"
def theme(request):
    return {'theme': request.COOKIES.get('theme', 'light')}
```

```html title="templates/base.html"
<html data-theme="{{ theme }}">
```

Set it, **quit the browser entirely**, reopen, and confirm the theme is still there. That is the
difference from a session that expires at browser close.

!!! danger "A cookie is user-controlled input"

    The visitor can set `theme` to anything, including `"><script>`. `{{ theme }}` in a template is
    escaped, so you are safe here — but the moment you use a cookie value in a query, a file path,
    or a redirect target, it is as untrusted as anything in `request.POST`. Validate it:

    ```python
    theme = request.COOKIES.get('theme')
    return {'theme': theme if theme in ('light', 'dark') else 'light'}
    ```

    Do this. Unit 6 covers the whole family of bugs that begin with trusting the client.

---

## Part D — Commit

```bash
git add .
git commit -m "Unit 4: sessions, recently viewed, and cookie preferences"
git push
```

---

## Submission Checklist

- [ ] `docs/session-backends.md` answers all three inspection questions and compares four backends
- [ ] The session security settings table is filled in, and `SESSION_COOKIE_SECURE = not DEBUG`
- [ ] Recently-viewed works logged out, and two browsers show different lists
- [ ] The recently-viewed context processor costs **one** query, not one per song
- [ ] I know why mutating a session list in place does not save, and my code does not do it
- [ ] The theme cookie survives a full browser restart, and its value is validated before use
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 40% | Sessions are understood at the mechanism level — key versus data, backends, expiry, security |
| 40% | Recently-viewed works per visitor and is query-efficient |
| 20% | The cookie preference works and its value is treated as untrusted |

---

## Stretch Goals

Optional, unmarked, useful.

- **`python manage.py clearsessions`.** Expired session rows are not deleted automatically — the
  table grows forever. Run it, see how many rows go, and note where you would schedule it.
- **Count queries for an anonymous versus authenticated request** on the same page. Sessions and
  auth both cost something; know how much.
- **A "continue where you left off" banner** using `request.session` and the page a user last
  visited. Then work out why you must never store a full URL from user input without validating it.
- **Cart-style state for a playlist** — add songs to an ordered list in the session, reorder them,
  then persist the whole thing to the database when the user signs in.

---

## Where to Next

Your site remembers people. It is still missing pages every site needs — and you are about to find
out how much of that Django has already written for you.

← [Assignment 9 — Who Are You, and What May You Do?](accounts-and-permissions.md)

→ **[Assignment 11 — Stop Writing Code](caching-and-contrib-apps.md)**

---
