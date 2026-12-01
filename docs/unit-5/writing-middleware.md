---
title: Assignment 12 · Write Your Own Middleware
---

# Assignment 12 — Write Your Own Middleware

**Due: before Assignment 13.** · **Effort: about two hours.** ·
**Needs:** [Assignment 11](../unit-4/caching-and-contrib-apps.md) finished.

---

## Why This Exists

You have edited `MIDDLEWARE` four times now — for flatpages, for redirects, and you read about the
cache pair. Each time you were told where in the list to put something and why the position mattered.
You followed instructions about a pipeline you have never opened.

Middleware is the layer every request passes through on the way in and every response passes through
on the way out. It is where anything that applies to *all* requests belongs: authentication, session
loading, security headers, compression, logging, timing. It is also the first place to look when
something happens to your responses that no view asked for.

This assignment has you write four of them, break the ordering on purpose, and see what that costs.

!!! quote "The shape of the whole idea"

    ```
    request  →  M1  →  M2  →  M3  →  view
    response ←  M1  ←  M2  ←  M3  ←  view
    ```

    Top-down going in, bottom-up coming out. The first middleware in the list is the outermost
    layer: it sees the request first and the response **last**.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A timing middleware | A `X-Response-Time` header on every response |
| A request-logging middleware using `process_view` | A log line naming the view that will run |
| An exception-handling middleware | A deliberate crash produces a logged, friendly response |
| A maintenance-mode middleware | A flag turns the whole site into a notice, except `/admin/` |
| A written trace of your stack | `docs/middleware-order.md` |
| Evidence of a deliberately broken order | The error or misbehaviour, captured |

**Submit:** the repository URL and `docs/middleware-order.md`.

---

## Part A — Read the Stack You Already Have

Open `settings.py` and look at `MIDDLEWARE`. Every line is doing something to every request.

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'django.contrib.flatpages.middleware.FlatpageFallbackMiddleware',
    'django.contrib.redirects.middleware.RedirectFallbackMiddleware',
]
```

**In `docs/middleware-order.md`, write one line per entry** saying what it does and what would break
without it. Not from memory — check. Three of them you can verify immediately:

- Comment out `SessionMiddleware` and load any page. Read the error. Then put it back.
- Comment out `AuthenticationMiddleware` and read what `{{ user }}` becomes.
- Comment out `MessageMiddleware` and submit a form that queues a message.

!!! danger "`SessionMiddleware` must come before `AuthenticationMiddleware`"

    `AuthenticationMiddleware` sets `request.user` by reading `_auth_user_id` out of
    `request.session` — which does not exist yet if the session middleware has not run. Swap the two
    lines and Django raises:

    ```plaintext
    AssertionError: The Django authentication middleware requires session middleware to be
    installed. Edit your MIDDLEWARE setting to insert
    'django.contrib.sessions.middleware.SessionMiddleware' before
    'django.contrib.auth.middleware.AuthenticationMiddleware'.
    ```

    **Do it, capture that error, and put it in your notes.** Django checking its own ordering is a
    courtesy, not a guarantee — most ordering mistakes fail silently instead.

### The built-ins worth knowing by name

| Middleware | What it does |
|---|---|
| `SecurityMiddleware` | HTTPS redirect, HSTS, `X-Content-Type-Options`, referrer policy — all driven by settings |
| `CommonMiddleware` | `APPEND_SLASH` (the reason `/songs` reaches `/songs/`), ETags, disallowed user agents |
| `GZipMiddleware` | Compresses responses over 200 bytes. **Not enabled by default**, and for good reason |
| `XFrameOptionsMiddleware` | Sets `X-Frame-Options: DENY` — nobody may embed your site in an iframe |

Try `APPEND_SLASH` for yourself: visit `/songs` without the trailing slash and watch the redirect in
your network tab. That behaviour you have relied on for ten assignments is one middleware.

??? tip "Why `GZipMiddleware` is off by default"

    Compressing a response that contains both secret data and attacker-influenced data can leak the
    secret through the compressed size — the BREACH attack. Django ships it disabled and lets you
    decide. Unit 6 revisits this; for now, note that "why is this not on by default?" usually has an
    answer worth finding.

---

## Part B — The Minimum Middleware

```python title="geetshala/middleware.py"
class DoNothingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response        # called ONCE, at startup

    def __call__(self, request):
        # --- request is on the way in ---
        response = self.get_response(request)   # everything inside runs here
        # --- response is on the way out ---
        return response
```

That is the whole contract. Two things follow from it:

**`__init__` runs once per process, not per request.** Anything expensive — reading a config file,
opening a connection — belongs here. Anything request-specific absolutely does not: store state on
`self` and you have shared it between every concurrent request in that worker.

**`self.get_response(request)` is the rest of the world.** Everything below you in the list, plus
the view, happens inside that one call. Do not call it and the view never runs.

### 1. Timing

```python title="geetshala/middleware.py"
import logging
import time

logger = logging.getLogger(__name__)


class TimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = time.monotonic()
        response = self.get_response(request)
        duration = time.monotonic() - start

        response['X-Response-Time'] = f"{duration * 1000:.0f}ms"
        if duration > 0.5:
            logger.warning("Slow request: %s %s took %.2fs", request.method, request.path, duration)
        return response
```

```python title="geetshala/settings.py"
MIDDLEWARE = [
    'geetshala.middleware.TimingMiddleware',      # FIRST — so it times everything else
    'django.middleware.security.SecurityMiddleware',
    ...
]
```

`time.monotonic()`, not `time.time()`: a clock adjustment mid-request can make `time.time()` go
backwards and report a negative duration.

Check the header in your browser's network tab. Then **move it to the bottom of the list** and
compare the numbers — the difference is exactly how much time your other middleware costs.

### 2. `process_view`

`__call__` runs before URL resolution, so it does not know which view will handle the request.
`process_view` runs after:

```python title="geetshala/middleware.py"
class RequestLogMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        return self.get_response(request)

    def process_view(self, request, view_func, view_args, view_kwargs):
        user = request.user if hasattr(request, 'user') else 'anonymous'
        logger.info("%s %s → %s (%s)", request.method, request.path,
                    view_func.__name__, user)
        return None      # None means "carry on"
```

Returning `None` continues normally. Returning an `HttpResponse` **skips the view entirely** — which
is how access-control middleware works, and how Part B's maintenance mode will work.

Note `hasattr(request, 'user')`: whether `request.user` exists depends on whether
`AuthenticationMiddleware` has already run, which depends on where you put this class. Middleware
cannot assume the work of middleware below it.

### 3. `process_exception`

```python title="geetshala/middleware.py"
from django.http import HttpResponseServerError
from django.template.loader import render_to_string


class ErrorReportMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        return self.get_response(request)

    def process_exception(self, request, exception):
        logger.exception("Unhandled %s at %s (user=%s)",
                         type(exception).__name__, request.path, request.user)
        return None      # let Django's normal error handling take over
```

`logger.exception` includes the traceback. Returning `None` means "I have recorded this, now do what
you would have done" — which in `DEBUG` is the yellow error page, and in production is your 500
page. That is almost always what you want: a middleware that swallows exceptions is a middleware
that hides bugs.

**Test it.** Add a temporary view that raises `ValueError("boom")`, visit it, and confirm your log
line appears *and* you still get Django's normal error page.

??? tip "`process_exception` only sees exceptions from the view"

    An exception raised in another middleware's `__call__`, or in template rendering after the
    response has been returned, does not reach it. This is why real error tracking (Sentry, in Unit
    6) hooks in at more than one place.

### 4. Maintenance mode

The one that earns its keep:

```python title="geetshala/middleware.py"
from django.conf import settings
from django.http import HttpResponse


class MaintenanceModeMiddleware:
    EXEMPT_PREFIXES = ('/admin/', '/static/')

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if not getattr(settings, 'MAINTENANCE_MODE', False):
            return self.get_response(request)

        if request.path.startswith(self.EXEMPT_PREFIXES):
            return self.get_response(request)

        if request.user.is_authenticated and request.user.is_staff:
            response = self.get_response(request)
            response['X-Maintenance-Mode'] = 'bypassed'
            return response

        return HttpResponse(
            render_to_string('maintenance.html'),
            status=503,
            content_type='text/html',
        )
```

```python title="geetshala/settings.py"
MAINTENANCE_MODE = os.getenv('MAINTENANCE_MODE', 'False') == 'True'
```

Five things are deliberate here:

**Status 503, not 200.** `503 Service Unavailable` tells search engines "come back later" instead of
"this page now says *we are down*". A maintenance page returning 200 gets indexed.

**`/admin/` is exempt** so you can fix whatever you took the site down for.

**Staff bypass**, so you can verify the fix before letting everyone back in.

**It reads `request.user`**, so it must sit **after** `AuthenticationMiddleware`. Put it first and
you get `AttributeError: 'WSGIRequest' object has no attribute 'user'`. Try it and capture the error.

**`/static/` is exempt** so your maintenance page still has its CSS.

Flip `MAINTENANCE_MODE=True` in `.env`, restart, and check all four paths: anonymous visitor sees the
notice, staff sees the site, `/admin/` works, and `curl -I` shows `503`.

---

## Part C — Break the Order on Purpose

Each of these is a real bug that someone has shipped. Do them one at a time, observe, revert, and
record the result in `docs/middleware-order.md`.

| Change | What to look for |
|---|---|
| `AuthenticationMiddleware` before `SessionMiddleware` | The assertion error from Part A |
| `MaintenanceModeMiddleware` first | `AttributeError` on `request.user` |
| `CsrfViewMiddleware` removed | Your forms submit... and the protection is gone with no warning |
| `TimingMiddleware` first vs last | The measured duration changes — by how much? |
| `XFrameOptionsMiddleware` removed | `curl -I` no longer shows `X-Frame-Options` |

That third row is the important one. Removing CSRF protection produces **no error at all** — the
site works better, from the attacker's point of view. Most middleware ordering and configuration
mistakes are like this: silent. The assertion Django raises for sessions-before-auth is the
exception, not the rule.

---

## Part D — Write the Trace

Finish `docs/middleware-order.md` with a trace of one real request through your final stack. For
`GET /songs/3/` as a logged-in user, list in order:

1. Each middleware on the way in, and what it did or added to the request
2. The view
3. Each middleware on the way out, and what it did to the response

Then do the same for `GET /nonexistent-page/` and note where the flatpage and redirect fallbacks
enter the story — which is on the **way out**, after a 404 has already been produced.

```bash
git add .
git commit -m "Unit 5: custom middleware for timing, logging, errors, and maintenance mode"
git push
```

---

## Submission Checklist

- [ ] `docs/middleware-order.md` describes every entry in my stack
- [ ] I captured the sessions-before-auth assertion error
- [ ] `X-Response-Time` appears on every response
- [ ] I compared the timing with the middleware first versus last, and recorded the difference
- [ ] `process_view` logs the resolved view name
- [ ] `process_exception` logs a traceback and still lets Django's error page render
- [ ] Maintenance mode returns **503**, exempts `/admin/` and `/static/`, and lets staff through
- [ ] I confirmed the `AttributeError` from putting maintenance mode before auth
- [ ] All five ordering experiments are recorded with what actually happened
- [ ] I noticed that removing CSRF protection produced no error
- [ ] Both request traces are written out, including where the 404 fallbacks run
- [ ] Nothing stores per-request state on `self`
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 20% | The existing stack is understood entry by entry, verified rather than recited |
| 35% | All four middlewares work and use the right hook for the job |
| 20% | Maintenance mode is correct in its details — status code, exemptions, position |
| 15% | The ordering experiments were performed and their results recorded honestly |
| 10% | The request traces are accurate, including the response-side ordering |

---

## Stretch Goals

Optional, unmarked, useful.

- **`process_template_response`.** Make a middleware that adds a variable to the context of any view
  returning a `TemplateResponse`. Note that your `render()`-based views do **not** return one, which
  is the catch.
- **Rate limiting.** Cap POSTs to `/feedback/` at five per IP per hour using Django's cache
  framework (`django.core.cache.cache`). Then work out why `REMOTE_ADDR` is the wrong thing to key
  on behind a proxy, and what `X-Forwarded-For` does about it — including why trusting that header naively is its own
  vulnerability.
- **Turn on `GZipMiddleware`** and measure the response size of your song list before and after.
- **Middleware as a function.** Django accepts a factory function instead of a class. Rewrite
  `TimingMiddleware` that way and decide which you find clearer.
- **Async middleware.** Read about `async_capable` and `sync_capable`. Mixing sync and async
  middleware makes Django insert adapters — find out what that costs.

---

## Where to Next

You can see the whole request pipeline now. Next: what happens when the database on the other end of
it was not yours to design.

← [Assignment 11 — Make It Fast, and Stop Writing Code](../unit-4/caching-and-contrib-apps.md)

→ **[Assignment 13 — Inherit Someone Else's Database](legacy-database-integration.md)**

---
