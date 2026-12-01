---
title: Assignment 16 · Attack Your Own Site
---

# Assignment 16 — Attack Your Own Site

**Due: before Assignment 17.** · **Effort: three hours.** ·
**Needs:** [Assignment 15](speaking-two-languages.md) finished.

---

## Why This Exists

Django has been protecting you for fifteen assignments and mostly not telling you. The ORM has been
parameterising every query. The template engine has been escaping every variable. `CsrfViewMiddleware`
has been rejecting forged POSTs. You have benefited from all of it without ever seeing what it
prevents.

That is a problem, because the protections are **defaults you can switch off**, and people switch
them off — with `|safe`, with `mark_safe`, with `@csrf_exempt`, with raw SQL, with `DEBUG = True` on
a production server. If you have never seen the attack, you cannot recognise the moment you are
disabling the defence.

This assignment has you break your own site on purpose, in a controlled way, and then repair it.

!!! danger "The boundary of this work"

    Everything here happens on **your own project, on your own machine**. These techniques are for
    understanding and defending systems you are responsible for. Running any of them against a site
    you do not own is a crime in most countries, including Nepal, and the fact that it was for
    learning is not a defence.

    Work on a branch — `git switch -c security-audit` — so every deliberate vulnerability is easy to
    revert and easy for a grader to see.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A completed `check --deploy` | Zero warnings, or each remaining one justified |
| Five attacks, demonstrated and fixed | `docs/security-audit.md` with evidence for each |
| A security headers middleware | `curl -I` shows CSP and five other headers |
| Hardened cookie and session settings | Settings table with reasons |
| Custom 404 and 500 pages | Both render with `DEBUG = False` |
| Logging that captures real errors | A log file with a real traceback in it |
| Rate limiting on the feedback form | The sixth submission in an hour is refused |

**Submit:** the repository URL and `docs/security-audit.md` — the audit *is* the assignment.

---

## Part A — Let Django Audit You First

```bash
python manage.py check --deploy
```

With `DEBUG = True` this is quiet. Run it as production would:

```bash
DEBUG=False python manage.py check --deploy
```

You will get a list of warnings — `security.W004` through `security.W022` or thereabouts. **Paste
the full output into `docs/security-audit.md` as your starting point.**

Work through every one. For each, either fix it or write one sentence explaining why it does not
apply:

```python title="geetshala/settings.py"
DEBUG = os.getenv('DEBUG', 'False') == 'True'
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', '').split(',') if not DEBUG else ['*']

SECURE_SSL_REDIRECT = not DEBUG
SECURE_HSTS_SECONDS = 31536000 if not DEBUG else 0
SECURE_HSTS_INCLUDE_SUBDOMAINS = not DEBUG
SECURE_HSTS_PRELOAD = not DEBUG
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_REFERRER_POLICY = 'strict-origin-when-cross-origin'
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

SESSION_COOKIE_SECURE = not DEBUG
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'

CSRF_COOKIE_SECURE = not DEBUG
CSRF_COOKIE_HTTPONLY = False      # the JS-reading case; see below
CSRF_COOKIE_SAMESITE = 'Lax'
CSRF_TRUSTED_ORIGINS = [o for o in os.getenv('CSRF_TRUSTED_ORIGINS', '').split(',') if o]

X_FRAME_OPTIONS = 'DENY'
```

Three of those deserve more than a line:

!!! danger "`SECURE_HSTS_SECONDS` is a one-way door"

    HSTS tells browsers "never speak HTTP to this domain again", and they **remember it for the full
    duration**. Set a year on a domain whose HTTPS is not working and you have made your site
    unreachable for a year, for every visitor who loaded it once. There is no way to undo it from
    the server.

    Deploy with `SECURE_HSTS_SECONDS = 60` first. Confirm HTTPS works everywhere. Then raise it.

**`ALLOWED_HOSTS` is not a formality.** It is the defence against Host header poisoning — an attacker
sends `Host: evil.com`, and any absolute URL your app builds (a password reset link, for example)
points at their server. `['*']` in production makes the check meaningless.

**`CSRF_COOKIE_HTTPONLY = False` is deliberate.** Django's own documentation recommends leaving it
false: the token is not a secret to the user, and AJAX code needs to read it. Making it `HttpOnly`
breaks JavaScript form submission for no security gain, because CSRF protection does not depend on
the cookie being unreadable.

---

## Part B — Five Attacks

For each: **break it, capture the evidence, fix it, capture that too.** Every one goes in your audit
document with a screenshot or a terminal transcript.

### 1. SQL injection

Write a deliberately bad search view:

```python title="songs/views.py — VULNERABLE, temporary"
from django.db import connection


def unsafe_search(request):
    q = request.GET.get('q', '')
    with connection.cursor() as cursor:
        cursor.execute(f"SELECT id, title FROM songs_song WHERE title LIKE '%{q}%'")
        rows = cursor.fetchall()
    return render(request, 'songs/search_results.html', {'rows': rows})
```

Now attack it:

```
/songs/unsafe-search/?q=' OR '1'='1
/songs/unsafe-search/?q=' UNION SELECT id, password FROM auth_user -- 
```

The second one returns **password hashes through a search box**. Screenshot it.

Now the safe versions — both of them:

```python
# The ORM — always parameterised, no exceptions
Song.objects.filter(title__icontains=q)

# Raw SQL when you genuinely need it — parameters, never f-strings
cursor.execute("SELECT id, title FROM songs_song WHERE title LIKE %s", [f"%{q}%"])
```

Run the same attack against both. It returns nothing, because `' OR '1'='1` is now searched for as
literal text rather than executed as SQL.

**This is why ORM queries such as `filter(title__icontains=q)` are not vulnerable** — the ORM
parameterises every value you pass it. And it is why the raw cursor in Assignment 13's auth
backend used `%s`.

Delete the vulnerable view when you are done.

### 2. XSS

Django escapes template variables by default. Turn it off and see:

```html title="A temporary vulnerable template"
<p>{{ song.lyrics|safe }}</p>
```

Add a song whose lyrics are:

```html
<script>alert(document.cookie)</script>
```

View the page. With `|safe` the alert fires — and `document.cookie` is showing you that a script
injected into your page can read cookies. Screenshot it.

Now remove `|safe` and reload. The tags render as visible text. That is Django protecting you, and it
has been doing it on every page since Unit 1.

**Then check your own project for real instances:**

```bash
grep -rn "|safe\|mark_safe\|autoescape off" --include="*.py" --include="*.html" .
```

You have at least two from earlier assignments: `{{ flatpage.content|safe }}` from Assignment 11 and
the Markdown filter if you added it. For each one, write in your audit **who can write that content
and why that is acceptable** — or sanitise it:

```bash
pip install nh3
```

```python
import nh3
clean = nh3.clean(untrusted_html)
```

!!! danger "`SESSION_COOKIE_HTTPONLY` is why the alert could not steal a login"

    Your session cookie is `HttpOnly`, so `document.cookie` does not include it. That is defence in
    depth working exactly as intended: the XSS still happened, but it could not escalate to session
    theft. Note this in your audit — it is the clearest example of layered defence you will build.

### 3. CSRF

Create a file on your desktop — not in the project — called `attack.html`:

```html
<!DOCTYPE html>
<html><body>
  <h1>Free Nepali Songs! Click here!</h1>
  <form id="f" action="http://127.0.0.1:8000/songs/3/delete/" method="post">
    <input type="hidden" name="confirm" value="yes">
  </form>
  <script>document.getElementById('f').submit();</script>
</body></html>
```

Log into your site, then open `attack.html` from the filesystem. You get a **403 CSRF verification
failed** — Django refused a POST from a page that could not have a valid token. Screenshot it.

Now add `@csrf_exempt` to the delete view, restart, and try again. **The song is deleted.** That is
the whole attack: the victim's browser sent their session cookie automatically, because that is what
browsers do.

Remove `@csrf_exempt`.

Then look at `SESSION_COOKIE_SAMESITE = 'Lax'` — with it set, modern browsers would not have sent the
cookie cross-site at all, so even the exempt view might have survived. **Two independent defences.**
Note in your audit which browsers you tested and what happened, because SameSite behaviour varies.

### 4. Session hijacking

From Assignment 10 you know the session cookie is a key, not data. So:

1. Log in as your test editor in Firefox. Copy the `sessionid` cookie value.
2. In Chrome, visit your site logged out, and paste that value into a `sessionid` cookie.
3. Reload. **You are logged in as the editor.**

Screenshot both browsers. That is session hijacking, and it needs nothing but the cookie value —
which is why XSS that can read cookies is so severe, and why `HttpOnly` matters.

Now the defences, in your settings and in your audit:

| Defence | What it stops |
|---|---|
| `SESSION_COOKIE_HTTPONLY` | JavaScript reading the cookie |
| `SESSION_COOKIE_SECURE` | The cookie crossing the network in plaintext |
| `SESSION_COOKIE_AGE` | A stolen cookie working forever |
| `login()` cycling the key | Session fixation — a planted id surviving login |
| `SESSION_COOKIE_SAMESITE` | The cookie riding along on cross-site requests |

Verify the fourth one: note your `sessionid` while logged out, log in, and confirm it changed.

### 5. Email header injection and form abuse

Your feedback form takes a name and an email address. If you ever send that as mail:

```python title="VULNERABLE — do not ship"
send_mail(subject=f"Feedback from {name}", message=msg,
          from_email=email, recipient_list=['admin@example.com'])
```

A `name` of:

```
Ram\nBcc: victim1@example.com, victim2@example.com
```

injects a header, and your server becomes a spam relay. Django's `send_mail` rejects newlines in
headers — `BadHeaderError` — which is the protection. **Demonstrate it**: wire up the console email
backend, submit the payload, and capture the exception.

```python title="geetshala/settings.py"
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

Then fix it properly — never put user input in a header at all:

```python
send_mail(
    subject="New feedback from the site",           # fixed
    message=f"From: {name} <{email}>\n\n{msg}",     # user input in the BODY
    from_email=settings.DEFAULT_FROM_EMAIL,         # yours
    recipient_list=[settings.FEEDBACK_EMAIL],
)
```

### Rate limiting

Even a perfectly safe form can be abused by volume. Use Django's cache framework — with no `CACHES`
setting it falls back to a per-process in-memory cache, which is enough to try this locally:

```python title="feedback/views.py"
from django.core.cache import cache


def feedback_view(request):
    if request.method == 'POST':
        key = f"feedback-rate:{request.META.get('REMOTE_ADDR', 'unknown')}"
        attempts = cache.get(key, 0)
        if attempts >= 5:
            messages.error(request, "Too many submissions. Please try again later.")
            return redirect('feedback:feedback')
        cache.set(key, attempts + 1, timeout=3600)
        ...
```

Submit six times and confirm the sixth is refused.

!!! warning "`REMOTE_ADDR` is wrong behind a proxy"

    In Assignment 17 your app sits behind nginx, and `REMOTE_ADDR` becomes the **proxy's** address —
    so every visitor shares one rate limit bucket. The real client is in `X-Forwarded-For`.

    But that header is set by the client and appended to by each proxy, so trusting it naively lets
    anyone forge their address and bypass the limit entirely. The correct approach is to trust only
    the entry your own proxy added.

    **Write the fix you would use in your audit.** In production, use `django-ratelimit` rather than
    this hand-rolled version.

---

## Part C — Security Headers

Assignment 12 taught you to write middleware. This is the most valuable one:

```python title="geetshala/middleware.py"
class SecurityHeadersMiddleware:
    CSP = (
        "default-src 'self'; "
        "script-src 'self'; "
        "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; "
        "font-src 'self' https://fonts.gstatic.com; "
        "img-src 'self' data:; "
        "frame-ancestors 'none'; "
        "base-uri 'self'; "
        "form-action 'self'"
    )

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        response = self.get_response(request)
        response.setdefault('Content-Security-Policy', self.CSP)
        response.setdefault('X-Content-Type-Options', 'nosniff')
        response.setdefault('Referrer-Policy', 'strict-origin-when-cross-origin')
        response.setdefault('Permissions-Policy',
                            'geolocation=(), microphone=(), camera=(), payment=()')
        return response
```

```bash
curl -I http://127.0.0.1:8000/songs/
```

Three notes:

**`setdefault`, not assignment.** `SecurityMiddleware` and `XFrameOptionsMiddleware` already set some
of these from your settings. Overwriting them means your settings silently stop working.

**`frame-ancestors 'none'` is the modern `X-Frame-Options: DENY`.** Both are there because older
browsers only understand the latter.

**`script-src 'self'` will break something.** Your language switcher uses
`onchange="this.form.submit()"` — an inline handler, which CSP blocks. Find it, move the script to a
file, and confirm the switcher still works. **This is the point of the exercise:** CSP tells you
where your inline JavaScript is, and inline JavaScript is what makes XSS exploitable.

`X-XSS-Protection` is deliberately absent. It is obsolete, removed from modern browsers, and
`1; mode=block` introduced its own vulnerabilities. [The notes](advanced-web-security.md) include it;
do not.

---

## Part D — Errors That Do Not Talk

### Turn `DEBUG` off and look

```bash
DEBUG=False python manage.py runserver --insecure
```

Visit a URL that does not exist, and one that raises. You get Django's plain 404 and 500.

Now put `DEBUG = True` back briefly and trigger an error. Read the yellow page carefully: your file
paths, your installed apps, your settings, your local variables, and — in the settings section —
everything not named like a secret. **Screenshot it and write down three specific things an attacker
learns.** That page on a production server is a full disclosure of your application.

### Custom pages

```html title="templates/404.html"
{% extends "base.html" %}
{% load i18n %}
{% block content %}
  <h1>{% translate "Page not found" %}</h1>
  <p>{% translate "We could not find that page." %}</p>
  <p><a href="{% url 'songs:song_list' %}">{% translate "Browse all songs" %}</a></p>
{% endblock %}
```

```html title="templates/500.html"
<!DOCTYPE html>
<html><head><title>Something went wrong</title></head>
<body>
  <h1>Something went wrong</h1>
  <p>We have been notified. Please try again shortly.</p>
</body></html>
```

!!! danger "`500.html` must not extend `base.html`"

    A 500 means something is already broken — possibly the database, possibly a context processor.
    Your `base.html` calls `catalogue_stats`, which queries. If the database is down, rendering your
    error page raises a **second** exception and the visitor gets a bare server error instead.

    The 500 page is the one template that must depend on nothing. Test it: stop MySQL, load a page,
    and confirm you get your page and not a stack trace.

They only render with `DEBUG = False`, and `runserver` needs `--insecure` to serve static files in
that mode.

### Logging

```python title="geetshala/settings.py"
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {'format': '{asctime} {levelname} {name} {message}', 'style': '{'},
    },
    'handlers': {
        'console': {'class': 'logging.StreamHandler', 'formatter': 'verbose'},
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': BASE_DIR / 'logs' / 'geetshala.log',
            'maxBytes': 5 * 1024 * 1024,
            'backupCount': 5,
            'formatter': 'verbose',
        },
    },
    'loggers': {
        'django': {'handlers': ['console', 'file'], 'level': 'INFO'},
        'django.request': {'handlers': ['file'], 'level': 'ERROR', 'propagate': False},
        'geetshala': {'handlers': ['console', 'file'], 'level': 'INFO'},
    },
}
```

`mkdir logs` and gitignore it. `RotatingFileHandler` is the difference between a log and a disk-full
incident.

Trigger a real 500 and confirm the traceback lands in the file. Your `ErrorReportMiddleware` from
Assignment 12 is now writing somewhere permanent.

!!! danger "Never log a password, a token, or a session key"

    `logger.info("Login attempt: %s", request.POST)` logs the password in plaintext, forever, in a
    file that is backed up and probably shipped to a log aggregator. Audit your own log calls for
    this — including the ones you wrote in Assignment 12.

---

## Part E — The Audit Document

`docs/security-audit.md` is the deliverable. Structure it:

1. **`check --deploy` output**, before and after, with every warning resolved or justified
2. **Five attacks**, each with: what you did, evidence it worked, the fix, evidence it stopped
3. **A settings table**: every security setting, its value, and one line on what it defends against
4. **Your `|safe` inventory** — every instance, who controls that content, why it is acceptable
5. **The rate-limiting proxy problem** and your intended fix
6. **A defence-in-depth paragraph**: pick the XSS attack and list every independent layer that
   limited the damage. There are at least four.
7. **What you did not fix**, and why. An honest known-issues list is worth more than a claim of
   completeness.

```bash
git add .
git commit -m "Unit 6: security audit, headers middleware, error pages, and logging"
git switch main && git merge security-audit && git push
```

**Confirm no deliberately vulnerable code reached `main`:**

```bash
grep -rn "csrf_exempt\|unsafe_search" --include="*.py" .
```

---

## Submission Checklist

- [ ] `DEBUG=False python manage.py check --deploy` gives zero unjustified warnings
- [ ] `ALLOWED_HOSTS` is not `['*']` when `DEBUG` is false
- [ ] `SECURE_HSTS_SECONDS` starts low, and my notes say why
- [ ] SQL injection demonstrated, password hashes extracted, both fixes verified
- [ ] XSS demonstrated with `|safe`, and every real `|safe` in my project is justified or sanitised
- [ ] CSRF demonstrated with an external HTML file — 403, then deletion with `@csrf_exempt`
- [ ] Session hijacking demonstrated across two browsers, and key cycling on login verified
- [ ] Email header injection demonstrated, then made impossible by construction
- [ ] Rate limiting refuses the sixth submission; the proxy problem is written up
- [ ] `curl -I` shows CSP plus four more headers, set with `setdefault`
- [ ] CSP broke my inline JavaScript, I found it, and I fixed it properly
- [ ] `404.html` and `500.html` render with `DEBUG = False`
- [ ] **`500.html` renders with the database stopped**
- [ ] Logging writes real tracebacks to a rotating file, and no log call records a credential
- [ ] `docs/security-audit.md` has all seven sections
- [ ] No vulnerable code reached `main`

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 20% | `check --deploy` is clean and every setting choice is defended |
| 35% | All five attacks were genuinely performed and fixed, with evidence |
| 15% | Headers middleware is correct, including `setdefault` and the CSP consequences |
| 15% | Error handling and logging are production-shaped — especially the dependency-free 500 |
| 15% | The audit document shows security thinking, not a checklist — sections 4, 6, and 7 |

---

## Stretch Goals

Optional, unmarked, useful.

- **Directory traversal.** Add file upload to songs, then try uploading `../../settings.py`. Find
  out what `FileField` and `upload_to` already do about it, and what serving media in production
  does not.
- **`django-csp`** instead of a hand-rolled header, with nonce support so you can keep some inline
  script safely.
- **Sentry**, free tier, and trigger a real error. Compare the report with your log file.
- **`pip-audit`** on your `requirements.txt`. Dependency vulnerabilities are the ones you cannot
  find by reading your own code.
- **Timing attacks.** Does your login reveal whether a username exists, by responding faster for
  unknown users? Django's `ModelBackend` runs the hasher anyway to avoid exactly this. Check whether
  your Assignment 13 legacy backend does.

---

## Where to Next

Your site is defensible. It is also still on your laptop, where nobody can reach it.

← [Assignment 15 — Make It Speak Nepali](speaking-two-languages.md)

→ **[Assignment 17 — Ship It, Then Keep It Alive](deploy-and-operate.md)**

---
