---
title: Assignment 3 · Songs from the Database
---

# Assignment 3 — Songs from the Database

**Due: before Assignment 4.** · **Effort: two to three hours.** ·
**Needs:** [Assignment 2](../unit-1/root-url-and-database-prep.md) finished — this work is committed
to the same repository.

---

## Why This Exists

Currently your application has the dummy list for songs.

And, this assignment gives the project a **memory**. By the end of it, `/` still looks exactly the same —
and that is the point. The hardcoded `SONGS` list is gone, the rows come from MySQL, and the
templates you wrote in Unit 1 have not changed by a single character.

!!! quote "The moment to watch for"

    One line in the view changes — `SONGS` becomes `Song.objects.all()` — and every page keeps
    working. When it happens, stop and notice it. That is the entire reason Model, Template, and
    View are separate things.

---

## Part A — A Real Database

SQLite got you through Unit 1 by being invisible. It is a file, it needs no server, and it quietly
accepts almost anything you give it. Production databases do none of those things, and the
differences are worth meeting now rather than in Unit 6.

=== "MySQL (used in the notes)"

    Install the server, secure it, and confirm you can reach the shell — all of this is in
    [Database Setup](database-setup.md):

    ```bash
    mysql -u root -p
    ```

    Then create a database and a dedicated user. **Do not** let Django connect as `root`:

    ```sql
    CREATE DATABASE geetshala;
    CREATE USER 'djangouser'@'localhost' IDENTIFIED BY 'a-password-you-choose';
    GRANT ALL PRIVILEGES ON geetshala.* TO 'djangouser'@'localhost';
    FLUSH PRIVILEGES;
    ```

    ```bash
    pip install mysqlclient
    ```

=== "PostgreSQL"

    Equally acceptable. The `ENGINE` and driver differ; nothing else in this assignment does.

    ```sql
    CREATE DATABASE geetshala;
    CREATE USER djangouser WITH PASSWORD 'a-password-you-choose';
    GRANT ALL PRIVILEGES ON DATABASE geetshala TO djangouser;
    ```

    ```bash
    pip install "psycopg[binary]"
    ```

    Then use `'ENGINE': 'django.db.backends.postgresql'` and port `5432`.

---

## Part B — Get the Secrets Out of Your Code

Do this **before** you write the `DATABASES` block, so the password never touches a tracked file.

### 1. Install `python-dotenv`

```bash
pip install python-dotenv
```

### 2. Write `.env` — next to `manage.py`, never committed

```plaintext title=".env"

DB_NAME=geetshala
DB_USER=djangouser
DB_PASSWORD=a-password-you-choose
DB_HOST=localhost
DB_PORT=3306
```

[Assignment 1](../unit-1/project-on-github.md) already put `.env` in your `.gitignore`. Confirm it —
`git check-ignore -v .env` should print the matching line. If it prints nothing, stop and fix that
first.

### 3. Commit a `.env.example` instead

```plaintext title=".env.example — this one IS committed"

DB_NAME=geetshala
DB_USER=djangouser
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=3306
```

Keys with no values. It documents *what* the project needs without leaking *what yours are* — which
is the only reason a stranger can still follow your README.

### 4. Read them in `settings.py`

```python title="geetshala/settings.py"
import os
from pathlib import Path
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / '.env')

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.getenv('DB_NAME'),
        'USER': os.getenv('DB_USER'),
        'PASSWORD': os.getenv('DB_PASSWORD'),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '3306'),
    }
}
```

## Part C — The Model


Define the `Song` model with four fields, and create migrations by running `python manage.py makemigrations`.


---

## Part D — Migrations

Migrate the db chnages by running

```bash
python manage.py makemigrations songs
```

### Verify that the chnages are now reflected in the database

```sql
mysql -u djangouser -p geetshala
SHOW TABLES;
DESCRIBE songs_song;
```

---

## Part E — CRUD in the Shell

```bash
python manage.py shell
```

Work through every operation below.

```python
from songs.models import Song

# --- Create: two ways, and they are not the same ---
s = Song(title="फूलको आँखामा फूलै संन्सार", lyrics="...", release_date="2004-10-11", is_published=True)
s.save()                       # two steps: build, adjust, then INSERT

Song.objects.create(title="Sayaun Thunga Phulka", lyrics="...",
                    release_date="2007-08-03", is_published=True)   # one step

# --- Read ---
Song.objects.all()                         # QuerySet: every row
Song.objects.filter(is_published=True)     # QuerySet: a subset
Song.objects.get(id=1)                     # a single instance
Song.objects.order_by('-release_date')     # QuerySet, newest first
Song.objects.count()

# --- Update ---
song = Song.objects.get(id=1)
song.title = "A better title"
song.save()                                           # runs save(), one row

Song.objects.filter(is_published=False).update(is_published=True)   # one SQL statement

# --- Delete ---
Song.objects.get(id=2).delete()
Song.objects.filter(title="").delete()
```

### Make `get()` fail, on purpose

```python
Song.objects.get(id=9999)       # what exception?
Song.objects.filter(id=9999)    # what do you get instead?
```

Run both. The difference between them decides how you write every detail view for the rest of this
course, so meet it now while nothing is at stake.

### Finish with at least five real songs

Published and unpublished, with and without release dates. Assignment 4's filters and Assignment 5's
forms are both boring to test against two rows.

---

## Part F — Rewire the Views

This is the payoff.

```python title="songs/views.py"
from django.shortcuts import render, get_object_or_404

from .models import Song


def song_list(request):
    songs = Song.objects.filter(is_published=True).order_by('-release_date')
    return render(request, 'songs/song_list.html', {'songs': songs})


def song_detail(request, song_id):
    song = get_object_or_404(Song, pk=song_id)
    return render(request, 'songs/song_detail.html', {'song': song})
```

---

## Part G — Commit

```bash
pip freeze > requirements.txt     # mysqlclient and python-dotenv are new
git add .
git commit -m "Unit 2: Song model, MySQL, and env-based settings"
git push
```

Then **look at the diff on GitHub** and confirm `.env` is not in it. Ten seconds, and it is the
check people skip.
---

## Stretch Goals

Optional, unmarked, useful.

- **Add a `slug` field** with `unique=True`, make a second migration, and read it. Compare
  `0002_*.py` with `0001_initial.py` — one creates a table, one alters it.
- **Roll a migration back.** `python manage.py migrate songs 0001`, look at the table, then migrate
  forward again. Knowing this works is worth more than never needing it.

---

## Where to Next

Your data is real, but the only way to add a song is still the shell. Next you get a full
administrative interface — and you do not write a form to get it.

← [Assignment 2 — Make the Front Door Work](../unit-1/root-url-and-database-prep.md)

→ **[Assignment 4 — Run the Site from the Admin](running-the-site-from-the-admin.md)**

---
