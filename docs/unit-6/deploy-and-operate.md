---
title: Assignment 17 · Ship It, Then Keep It Alive
---

# Assignment 17 — Ship It, Then Keep It Alive

**Due: end of the course.** · **Effort: four to five hours.** ·
**Needs:** [Assignment 16](security-audit.md) finished — a clean `check --deploy`.

---

## Why This Exists

`python manage.py runserver` is a development tool. Django's own documentation says, in as many
words, not to use it in production — it is single-threaded by design, it serves static files
inefficiently, it has never been security-audited, and it restarts itself whenever a file changes.

Everything you have built for sixteen assignments exists on one laptop. This assignment moves it to
a real server process, behind a real web server, with static files handled properly, configuration
split by environment, and — the part most courses skip — the things you need **after** it is
running: monitoring, backups, and a written procedure for the day it breaks.

!!! quote "The definition of done"

    Done is not "it deployed". Done is "someone else can deploy it, and when it falls over at 2am
    the person on call can fix it from your runbook without phoning you."

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| Split settings per environment | `settings/base.py`, `development.py`, `production.py` |
| Static files collected and served | `collectstatic` runs; CSS loads with `DEBUG = False` |
| Gunicorn serving the app | No `runserver` anywhere in the deployment |
| A containerised, reproducible build | `docker compose up` gives a working site |
| A deployment procedure | `docs/deployment.md` someone else can follow |
| Monitoring in place | Health check endpoint, request timing, error logs |
| A tested backup and restore | `docs/runbook.md` with a real restore transcript |
| A load test | Numbers, and what broke first |

**Submit:** the repository URL, `docs/deployment.md`, `docs/runbook.md`, and a screenshot of the
running containerised site.

---

## Part A — Settings That Know Where They Are

One `settings.py` with `if DEBUG:` scattered through it does not survive contact with a second
environment.

```plaintext
geetshala/settings/
├── __init__.py
├── base.py           ← everything common
├── development.py    ← local
└── production.py     ← the server
```

```python title="geetshala/settings/base.py"
from pathlib import Path
import os
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent.parent      # note: three levels now
load_dotenv(BASE_DIR / '.env')

SECRET_KEY = os.getenv('SECRET_KEY')
INSTALLED_APPS = [...]
MIDDLEWARE = [...]
DATABASES = {...}
LANGUAGES = [...]
# everything that is true everywhere
```

```python title="geetshala/settings/development.py"
from .base import *                                  # noqa: F403

DEBUG = True
ALLOWED_HOSTS = ['localhost', '127.0.0.1']

EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
CACHES = {'default': {'BACKEND': 'django.core.cache.backends.locmem.LocMemCache'}}

INSTALLED_APPS += ['debug_toolbar']                  # noqa: F405
MIDDLEWARE.insert(0, 'debug_toolbar.middleware.DebugToolbarMiddleware')
INTERNAL_IPS = ['127.0.0.1']
```

```python title="geetshala/settings/production.py"
from .base import *                                  # noqa: F403

DEBUG = False

ALLOWED_HOSTS = [h for h in os.getenv('ALLOWED_HOSTS', '').split(',') if h]
if not ALLOWED_HOSTS:
    raise ImproperlyConfigured("ALLOWED_HOSTS must be set in production.")
if not SECRET_KEY or len(SECRET_KEY) < 50:
    raise ImproperlyConfigured("SECRET_KEY is missing or too short.")

SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 60                             # raise it after HTTPS is proven
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

CACHES = {'default': {
    'BACKEND': 'django.core.cache.backends.redis.RedisCache',
    'LOCATION': os.getenv('REDIS_URL', 'redis://127.0.0.1:6379/1'),
}}
SESSION_ENGINE = 'django.contrib.sessions.backends.cached_db'

STATIC_ROOT = BASE_DIR / 'staticfiles'
STORAGES = {
    'default': {'BACKEND': 'django.core.files.storage.FileSystemStorage'},
    'staticfiles': {'BACKEND': 'whitenoise.storage.CompressedManifestStaticFilesStorage'},
}
```

```bash
export DJANGO_SETTINGS_MODULE=geetshala.settings.development
python manage.py check
```

Set the default in `manage.py` and `wsgi.py` so nothing accidentally runs production settings
locally — or worse, development settings on the server.

Three things are deliberate:

**`BASE_DIR` gained a `.parent`.** The settings file moved one directory deeper. Get this wrong and
your templates, locale files, and `.env` all silently fail to load. Check it first.

**Production *refuses to start* when misconfigured.** An `ImproperlyConfigured` at boot is infinitely
better than a server running with `ALLOWED_HOSTS = []` and a default secret key. Make the failure
loud and early.

**`cached_db` sessions** — one of the four backends you compared in Assignment 10. Reads come from
Redis, writes go to the database, so sessions are fast *and* survive a cache restart.

---

## Part B — Static Files

In development, `runserver` serves your CSS. In production it does not exist.

```python title="geetshala/settings/base.py"
STATIC_URL = 'static/'
STATICFILES_DIRS = [BASE_DIR / 'static']      # where you write CSS
```

```bash
pip install whitenoise
```

```python title="geetshala/settings/base.py — MIDDLEWARE"
MIDDLEWARE = [
    'geetshala.middleware.TimingMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',      # immediately after SecurityMiddleware
    ...
]
```

```bash
python manage.py collectstatic --noinput
```

That copies every static file from every app — yours, the admin's, debug toolbar's — into
`STATIC_ROOT`. Gitignore `staticfiles/`: it is generated.

**`STATIC_ROOT` and `STATICFILES_DIRS` must not be the same directory.** Django raises an error if
they are, because `collectstatic` would be copying a directory into itself.

`CompressedManifestStaticFilesStorage` does two jobs: it gzips everything, and it renames each file
with a hash of its contents — `main.a4f2c9.css`. That hash is why you can cache static files for a
year and still ship a CSS change instantly; the filename changes, so the cache misses.

!!! danger "The manifest storage will break your build, on purpose"

    It parses your CSS for `url()` references and fails if a file is missing:

    ```plaintext
    ValueError: The file 'images/logo.png' could not be found with
    <whitenoise.storage.CompressedManifestStaticFilesStorage object>
    ```

    That is a broken link on your live site, caught at build time instead of by a visitor. Fix the
    reference — do not switch to a storage backend that ignores it.

    In templates, always `{% static 'css/main.css' %}`. A hardcoded `/static/css/main.css` will
    404 in production because the real filename now has a hash in it.

Verify properly:

```bash
DJANGO_SETTINGS_MODULE=geetshala.settings.production python manage.py collectstatic --noinput
DJANGO_SETTINGS_MODULE=geetshala.settings.production gunicorn geetshala.wsgi:application
```

Load the site. **If the CSS loads, static files work.** This is the single most common "it worked
locally" failure, and this is the test that catches it.

---

## Part C — A Real Application Server

```bash
pip install gunicorn
gunicorn geetshala.wsgi:application --bind 0.0.0.0:8000 --workers 3
```

`geetshala.wsgi:application` is the WSGI callable — the standard interface between a Python web
application and a server, and the reason Gunicorn needs to know nothing about Django.

```python title="gunicorn.conf.py"
import multiprocessing

bind = "0.0.0.0:8000"
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "sync"
timeout = 30
graceful_timeout = 30
max_requests = 1000
max_requests_jitter = 50
accesslog = "-"
errorlog = "-"
```

`max_requests` recycles each worker after a thousand requests — a blunt but effective defence
against slow memory leaks. The `jitter` stops all workers recycling at the same instant.

!!! danger "Multiple workers is where `locmem` finally bites"

    Three workers means three processes, and with `LocMemCache` — Django's default when `CACHES`
    is not set — that is **three separate caches**. Anything cached in one worker is invisible to
    the others, so a visitor refreshing the page can get a different answer each time.

    Your production settings use Redis, which is shared. **Demonstrate the bug anyway**: run
    Gunicorn with `locmem` and four workers, cache a value that changes (a counter you increment on
    each request works), refresh repeatedly, and screenshot two different values. Then switch to
    Redis and confirm it stops.

**Now go back to the beginning of the course.** Unit 1's `SONGS` list lived in a module, in memory.
With three workers, three processes would each have had their own copy — and any "edit" would have
applied to one of them at random, depending on which worker got the request. The database was never
only about persistence. It was about being the one place all your processes agree on.

That is what "shared nothing" means: the application servers hold no state, so you can run three or
thirty and they all behave identically. State lives in the database, in Redis, and in object storage
— never in the worker.

**In `docs/deployment.md`, list every piece of state in your application and say where it lives.**
Sessions, cache, uploaded media, static files, the database. Any item whose answer is "on the
server's disk" is a thing that breaks when you add a second server.

---

## Part D — Containerise It

```dockerfile title="Dockerfile"
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DJANGO_SETTINGS_MODULE=geetshala.settings.production

RUN apt-get update && apt-get install -y --no-install-recommends \
        gcc default-libmysqlclient-dev pkg-config gettext \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN python manage.py collectstatic --noinput && \
    python manage.py compilemessages

RUN useradd --create-home appuser && chown -R appuser /app
USER appuser

EXPOSE 8000
CMD ["gunicorn", "geetshala.wsgi:application", "-c", "gunicorn.conf.py"]
```

```yaml title="compose.yaml"
services:
  db:
    image: mysql:8
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - dbdata:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine

  web:
    build: .
    env_file: .env
    environment:
      DB_HOST: db
      REDIS_URL: redis://redis:6379/1
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    ports:
      - "8000:8000"

volumes:
  dbdata:
```

```bash
docker compose up --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

Four things worth understanding rather than copying:

**`compilemessages` runs at build time.** Assignment 15 asked you to decide whether to commit `.mo`
files. If you chose not to, this line is what makes the decision work — and if you forget it, your
site silently serves English.

**`USER appuser`.** A container running as root that gets compromised is a much worse day than one
running as `appuser`. This is the containerised version of not letting Django connect to MySQL as
`root`, from Assignment 3.

**`depends_on` with `condition: service_healthy`.** Without the health check, `web` starts while
MySQL is still initialising and dies on connection refused. Ordering containers is not the same as
waiting for them.

**`dbdata` is a named volume.** Without it, `docker compose down` deletes your database. Find out
the difference between `down` and `down -v` before you run either on anything you care about.

!!! warning "`.env` is still not in the image"

    `env_file: .env` reads it at **run** time from the host. Your `.dockerignore` must exclude
    `.env`, or `COPY . .` bakes your secrets into a layer that anyone with the image can read —
    including after you "delete" the file in a later layer, because layers are permanent.

    ```plaintext title=".dockerignore"
    .env
    .git
    __pycache__/
    *.pyc
    staticfiles/
    logs/
    db.sqlite3
    ```

### nginx in front

Optional but recommended, as a fourth service: it terminates TLS, serves `/static/` and `/media/`
directly from disk, and passes everything else to Gunicorn. The key line is forwarding the headers
Django needs to know it is behind a proxy:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

That last one is what makes `SECURE_PROXY_SSL_HEADER` work — without it, Django sees an HTTP request,
`SECURE_SSL_REDIRECT` fires, and you get an infinite redirect loop. It is also the header your
rate limiter from Assignment 16 needs, and the reason that assignment told you `REMOTE_ADDR` would
stop being the client.

---

## Part E — Know That It Is Alive

### A health check

```python title="geetshala/views.py"
from django.db import connection
from django.core.cache import cache
from django.http import JsonResponse


def healthz(request):
    checks = {}
    ok = True

    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
        checks['database'] = 'ok'
    except Exception as exc:
        checks['database'] = f'error: {exc.__class__.__name__}'
        ok = False

    try:
        cache.set('healthz', 1, 10)
        checks['cache'] = 'ok' if cache.get('healthz') == 1 else 'error: no readback'
    except Exception as exc:
        checks['cache'] = f'error: {exc.__class__.__name__}'
        ok = False

    return JsonResponse({'status': 'ok' if ok else 'degraded', 'checks': checks},
                        status=200 if ok else 503)
```

Put it **outside** `i18n_patterns` — a load balancer does not speak Nepali.

Two rules this follows:

**It returns 503 when unhealthy.** A load balancer reads the status code, not the body. A health
check that always returns 200 keeps routing traffic to a dead server.

**It reports the exception *class*, never the message.** `error: OperationalError` is enough to
diagnose. The full message can contain your database host and credentials, and this endpoint is
public.

Test it: `docker compose stop db`, hit `/healthz/`, confirm 503, start it again.

### Timing you already have

Your `TimingMiddleware` from Assignment 12 sets `X-Response-Time` and logs anything over half a
second. Your `ErrorReportMiddleware` logs tracebacks. Assignment 16 sent both to a rotating file.

**Monitoring is not a thing you bolt on at the end** — you built it in Unit 5 and did not call it
that. Say so in `docs/deployment.md`, and list which metrics you now have and which you do not:

| Metric | Have it? | Where from |
|---|---|---|
| Response time per request | ✅ | `TimingMiddleware` |
| Error rate | partial | log file, counted by hand |
| Requests per second | ❌ | would need an access log aggregator |
| Database connection count | ❌ | would need MySQL metrics |
| CPU / memory | ❌ | would need host metrics |

The honest gaps are the point. Prometheus, Grafana, and Sentry fill them; naming what you are missing
is what tells you which to add first.

### Find the slow page

```bash
pip install django-debug-toolbar
```

Already in your development settings from Part A. Walk every page in your site with it open and
record, in `docs/deployment.md`, the **three slowest pages and their query counts**. You have been
measuring by hand since Assignment 4; this is the tool that does it properly.

---

## Part F — The Runbook

`docs/runbook.md` is what someone reads at 2am. Write it for a competent colleague who does not know
your project.

### Backups, actually tested

```bash title="scripts/backup.sh"
#!/bin/bash
set -euo pipefail

STAMP=$(date +%Y%m%d-%H%M%S)
DEST="${BACKUP_DIR:-./backups}"
mkdir -p "$DEST"

docker compose exec -T db mysqldump \
    -u"$DB_USER" -p"$DB_PASSWORD" --single-transaction --routines "$DB_NAME" \
    | gzip > "$DEST/geetshala-$STAMP.sql.gz"

find "$DEST" -name 'geetshala-*.sql.gz' -mtime +7 -delete
echo "Backed up to $DEST/geetshala-$STAMP.sql.gz"
```

`--single-transaction` takes a consistent snapshot without locking the tables, so the site stays up
while it runs.

!!! danger "An untested backup is not a backup"

    **Do this, for real, and paste the transcript into your runbook:**

    1. Run the backup.
    2. Note `Song.objects.count()`.
    3. Delete a song. Verify it is gone from the site.
    4. Restore from the backup.
    5. Verify the song is back and the count matches.

    Most backup systems that have never been restored do not work. Yours now has been. The
    transcript of step 4 and 5 is the deliverable — not the script.

### The runbook contents

1. **Architecture** — one diagram or list: what runs where, what talks to what.
2. **Deploy** — the exact commands, in order, including migrations and `collectstatic`.
3. **Rollback** — how to get back to the previous version. Include the hard case: a deploy that ran
   a migration. (The answer involves `migrate <app> <previous>` and knowing which migrations are
   reversible — you did this in Assignment 4.)
4. **Four incidents**, each with symptom → diagnosis → fix:
   - The site returns 500 on every page
   - The site is up but very slow
   - Static files 404 and the site renders unstyled
   - The database is full or unreachable
5. **Backup and restore**, with your real transcript.
6. **Maintenance mode** — how to turn it on. You built it in Assignment 12; this is where it pays off.
7. **Routine tasks and their schedule** — `clearsessions`, log rotation, `pip-audit`, backup
   verification, dependency updates.
8. **Escalation** — who to contact, and what to include when you do.

---

## Part G — Load Test

```bash
pip install locust
```

```python title="locustfile.py"
from locust import HttpUser, task, between


class Visitor(HttpUser):
    wait_time = between(1, 3)

    @task(5)
    def song_list(self):
        self.client.get("/songs/")

    @task(3)
    def song_detail(self):
        self.client.get("/songs/1/")

    @task(1)
    def health(self):
        self.client.get("/healthz/")
```

```bash
locust -f locustfile.py --headless --users 50 --spawn-rate 5 --run-time 2m \
       --host http://localhost:8000
```

Record in `docs/deployment.md`:

- requests per second sustained
- median and 95th-percentile response time
- failure rate
- **what broke first** — and it will be something

Then change one thing — worker count, or turning the cache off — and re-run. One variable at a time,
or you have learned nothing about which change mattered.

!!! note "50 users on your laptop is not a capacity plan"

    Locust and the application are competing for the same CPU, and your database is in a container on
    the same machine. The numbers are for **comparison between your own runs**, not for predicting
    real traffic. Say so when you report them — a performance number without its conditions is
    marketing.

---

## Part H — Ship It

Deploy somewhere real if you can: a Railway or Render free tier, an Oracle or AWS free VM, or a
university server. If you cannot, `docker compose up` on a clean machine with only your repository
and a `.env` counts — that is what the deployment document has to prove.

Final checks against the running site:

```bash
curl -I https://your-host/songs/          # 200, security headers present
curl https://your-host/healthz/           # {"status": "ok", ...}
curl -I https://your-host/ne/songs/       # Nepali
curl -I https://your-host/admin/          # reachable, over HTTPS
```

```bash
git add .
git commit -m "Unit 6: split settings, static files, Gunicorn, Docker, monitoring, runbook"
git push
git tag -a v1.0 -m "Geetshala 1.0 — end of course"
git push --tags
```

---

## Submission Checklist

- [ ] Settings are split, and `BASE_DIR` still resolves correctly
- [ ] Production settings **refuse to start** with a missing `SECRET_KEY` or `ALLOWED_HOSTS`
- [ ] `collectstatic` runs and CSS loads under Gunicorn with `DEBUG = False`
- [ ] Every static reference uses `{% static %}`; none are hardcoded
- [ ] Gunicorn serves the site with multiple workers; `runserver` is nowhere in the deployment
- [ ] I demonstrated the multi-worker `locmem` cache bug and fixed it with Redis
- [ ] `docs/deployment.md` lists every piece of application state and where it lives
- [ ] `docker compose up --build` gives a working site on a clean machine
- [ ] `.dockerignore` excludes `.env`, and the image does not contain secrets
- [ ] The container runs as a non-root user
- [ ] `compilemessages` runs in the build, and the deployed site serves Nepali
- [ ] `/healthz/` returns 503 with the database stopped and 200 with it running
- [ ] It leaks no credentials in its error output, and sits outside `i18n_patterns`
- [ ] The three slowest pages and their query counts are recorded
- [ ] **I restored from a backup and the transcript is in the runbook**
- [ ] The runbook covers all eight sections, including the migration rollback case
- [ ] Load test numbers are recorded with their conditions, and I know what broke first
- [ ] The site is deployed, or `compose up` on a clean machine is demonstrated
- [ ] Everything is pushed and tagged `v1.0`

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 20% | Settings are properly split and production fails loudly when misconfigured |
| 15% | Static files work under a real server — the failure this catches is the common one |
| 20% | The container build is reproducible, secure, and complete (including translations) |
| 15% | The shared-nothing argument is understood and demonstrated, not recited |
| 15% | Monitoring exists and the gaps in it are named honestly |
| 15% | **The runbook is usable by someone else, and the restore was actually performed** |

---

## Stretch Goals

Optional, unmarked, useful.

- **CI.** A GitHub Actions workflow running `check --deploy`, `pip-audit`, and your tests on every
  push. Then make merging to `main` depend on it passing.
- **Media on object storage.** `django-storages` with S3 or Cloudflare R2, so uploaded files stop
  living on a server's disk — the last item on your state list.
- **Celery.** Move CSV export and PDF generation from Assignment 8 into a background worker, so a
  slow request stops occupying a web worker.
- **Read replicas.** A database router — the technique from Assignment 13 — sending reads to a
  replica and writes to the primary.
- **Zero-downtime deploys.** Two web containers, nginx in front, and a rolling restart. Then work
  out which of your migrations would break this, and read about backwards-compatible schema changes.
- **Restore onto a different machine.** The only real test of a backup is restoring it somewhere the
  original never ran.

---

## The End

Seventeen assignments ago you had a Django project on one laptop with a hardcoded list of songs in a
Python file.

It now has a real database behind an ORM, migrations with a history, an administrative interface
your non-technical colleague can use, forms that validate untrusted input, class-based views, a
namespaced URLconf, a template language you extended, feeds and sitemaps and CSV and JSON exports,
authentication and permissions and groups, sessions and caching, middleware you wrote yourself, an
integration with a database you did not design, two languages, a security audit you performed by
attacking it, and a deployment someone else could repeat.

Every one of those was a decision, not a recipe — which `on_delete`, which cache level, which layer
enforces the permission, what happens when the migration meets real rows. That is the part that
transfers to the next framework, and the next job.

← [Assignment 16 — Attack Your Own Site](security-audit.md)

**Go and build something that is not a song catalogue.**

---
