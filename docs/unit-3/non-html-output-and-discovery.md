---
title: Assignment 8 · Everything That Is Not a Web Page
---

# Assignment 8 — Everything That Is Not a Web Page

**Due: before the first session of Unit 4.** · **Effort: two to three hours.** ·
**Needs:** [Assignment 7](extending-the-template-engine.md) finished.

---

## Why This Exists

Every response your site has produced so far has been HTML for a human with a browser. That is one
audience. Your catalogue also has to serve a spreadsheet someone wants to open in Excel, a
JavaScript front end that wants JSON, a printer that wants PDF, a feed reader that wants XML, and a
search engine crawler that wants to be told what exists and where.

All of them are `HttpResponse` objects. The only difference is the `Content-Type` header and what
you write into the body — and once you have seen that, the entire category stops being mysterious.

The second half of this assignment is about being **found**. A site nobody can discover is a site
nobody visits, and Django ships the two frameworks that fix it.

!!! quote "One sentence that covers the whole first half"

    A view returns bytes plus a label saying what those bytes are. HTML is not special; it is just
    the default label.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A CSV export | `/songs/export.csv` downloads and opens in a spreadsheet |
| A JSON endpoint | `/songs/api/` returns valid JSON |
| A generated binary file | A PDF or a QR code image, served from a view |
| Model `Meta` options | `ordering`, `verbose_name`, `get_latest_by` |
| An RSS feed | `/feeds/latest/` validates |
| A sitemap and `robots.txt` | `/sitemap.xml` lists every song URL |
| SEO and OpenGraph tags | A link preview, or the rendered `<head>` |

**Submit:** the repository URL, the downloaded CSV, and a screenshot of your feed in a reader or
validator.

---

## Part A — MIME Types, Concretely

Start with the smallest possible demonstration. Add this view temporarily:

```python title="songs/views.py — temporary"
from django.http import HttpResponse


def mime_demo(request):
    body = "<h1>Hello</h1>"
    return HttpResponse(body, content_type=request.GET.get('as', 'text/html'))
```

Now visit the same view four times:

| URL | What the browser does |
|---|---|
| `/songs/mime-demo/` | Renders a heading |
| `/songs/mime-demo/?as=text/plain` | Shows the literal tags as text |
| `/songs/mime-demo/?as=application/json` | Shows it as data, possibly in a JSON viewer |
| `/songs/mime-demo/?as=application/octet-stream` | Offers to download it |

**Identical bytes. Four behaviours.** The only thing that changed was a header. Open your browser's
network tab and look at `Content-Type` on each response, then delete this view.

The other header that matters:

```python
response['Content-Disposition'] = 'attachment; filename="songs.csv"'
```

`attachment` means *download it*. `inline` means *display it if you can*. This is what decides
whether a PDF opens in a tab or lands in the Downloads folder, and it is independent of the MIME
type.

---

## Part B — CSV

No template, no library. Write straight into the response, because `HttpResponse` behaves like a
file object:

```python title="songs/views.py"
import csv

from django.http import HttpResponse

from .models import Song


def export_songs_csv(request):
    response = HttpResponse(content_type='text/csv; charset=utf-8')
    response['Content-Disposition'] = 'attachment; filename="songs.csv"'
    response.write('﻿')          # BOM — see the warning below

    writer = csv.writer(response)
    writer.writerow(['Title', 'Genre', 'Release date', 'Published'])

    for song in Song.objects.all().order_by('title'):
        writer.writerow([
            song.title,
            song.get_genre_display(),
            song.release_date or '',
            'yes' if song.is_published else 'no',
        ])

    return response
```

!!! warning "Open it in Excel before you call it done"

    Your titles are in Devanagari. Without that `﻿` byte-order mark, Excel on Windows guesses
    the encoding, guesses wrong, and renders your song titles as mojibake — while the file itself is
    perfectly valid UTF-8. The three characters are the difference between "it works" and "it works
    on my machine".

    Do not skip this check. Open the downloaded file in a real spreadsheet application.

Note the export writes `Song.objects.all()`, not just published songs. Decide deliberately which one
you want and say so in a comment — an export that silently omits rows is worse than one that omits
them loudly.

---

## Part C — JSON

```python title="songs/views.py"
from django.http import JsonResponse


def song_list_api(request):
    songs = list(
        Song.objects.filter(is_published=True)
        .values('id', 'title', 'genre', 'release_date')
    )
    return JsonResponse({'count': len(songs), 'songs': songs})
```

`JsonResponse` sets `application/json` for you and serialises with Django's JSON encoder, which
knows how to turn a `date` into a string — something the standard `json` module refuses to do.

`.values(...)` returns dictionaries rather than model instances, which is exactly what you want
here and is also the cheapest possible query: only those four columns are selected, and the enormous
`lyrics` column stays in the database.

??? tip "Why `safe=False` exists"

    `JsonResponse(songs)` with a bare list raises a `TypeError` telling you to pass `safe=False`.
    That is deliberate: a top-level JSON array was historically exploitable in old browsers, so
    Django makes you ask for it. Wrapping the list in an object, as above, is the better fix.

!!! note "This is not a REST API"

    No authentication, no pagination, no POST, no versioning. It is a JSON view, and for a read-only
    list that is a perfectly respectable thing to be. A real API is what Django REST Framework is
    for, and it is out of scope for this course.

---

## Part D — A Generated Binary File

Pick **one**. Both produce binary content from Python and hand it back as a response.

=== "Option A — A PDF of one song (ReportLab)"

    ```bash
    pip install reportlab
    ```

    ```python title="songs/views.py"
    from django.http import HttpResponse
    from django.shortcuts import get_object_or_404
    from reportlab.lib.pagesizes import A4
    from reportlab.pdfgen import canvas


    def song_pdf(request, pk):
        song = get_object_or_404(Song, pk=pk)

        response = HttpResponse(content_type='application/pdf')
        response['Content-Disposition'] = f'inline; filename="song-{song.pk}.pdf"'

        p = canvas.Canvas(response, pagesize=A4)
        width, height = A4
        p.setFont("Helvetica-Bold", 18)
        p.drawString(60, height - 80, song.title)
        p.setFont("Helvetica", 11)

        y = height - 120
        for line in song.lyrics.splitlines():
            p.drawString(60, y, line)
            y -= 16
            if y < 60:
                p.showPage()
                y = height - 60

        p.showPage()
        p.save()
        return response
    ```

    !!! warning "Devanagari will not render in Helvetica"

        ReportLab's built-in fonts have no Devanagari glyphs; you will get black boxes or nothing.
        Registering a Unicode TTF (`pdfmetrics.registerFont(TTFont('Noto', 'NotoSansDevanagari.ttf'))`)
        fixes it. **Either fix it or write one line in your README stating the limitation** — the
        unacceptable outcome is shipping it without noticing.

=== "Option B — A QR code for the song's URL (qrcode + Pillow)"

    This is the [mini-challenge from the notes](specialized-content-and-output.md#other-possibilities).

    ```bash
    pip install qrcode pillow
    ```

    ```python title="songs/views.py"
    import qrcode

    from django.http import HttpResponse
    from django.shortcuts import get_object_or_404


    def song_qr(request, pk):
        song = get_object_or_404(Song, pk=pk)
        url = request.build_absolute_uri(song.get_absolute_url())

        img = qrcode.make(url)
        response = HttpResponse(content_type='image/png')
        img.save(response, 'PNG')
        return response
    ```

    ```html title="songs/templates/songs/song_detail.html"
    <img src="{% url 'songs:song_qr' song.pk %}" alt="QR code linking to this song" width="160">
    ```

    `request.build_absolute_uri()` turns `/songs/3/` into `http://127.0.0.1:8000/songs/3/`. A QR code
    containing a relative path is a QR code that scans to nothing — and note that this is the first
    time your code has needed to know its own domain. Unit 4's `sites` framework is the grown-up
    answer to that question.

    **Scan it with your phone.** That is the test.

Wire whichever you chose into `songs/urls.py` and link to it from the detail page.

---

## Part E — Model `Meta`

Metadata about the model itself, declared once and used everywhere:

```python title="songs/models.py"
class Song(models.Model):
    ...

    class Meta:
        ordering = ('-release_date', 'title')
        verbose_name = 'song'
        verbose_name_plural = 'songs'
        get_latest_by = 'release_date'
        indexes = [models.Index(fields=['is_published', '-release_date'])]
```

```bash
python manage.py makemigrations songs
python manage.py migrate songs
```

!!! note "`Meta` changes are migrations too"

    `ordering` and `verbose_name` produce a migration that alters no columns —
    `AlterModelOptions`, which exists purely to keep the migration state honest. `indexes` produces
    a real `CREATE INDEX`. Run `sqlmigrate` on it and see the difference.

What each one buys you:

| Option | Effect |
|---|---|
| `ordering` | Every unordered queryset is now sorted — your `ListView`, the feed, the sitemap, the admin |
| `verbose_name` | What the admin and form error messages call the thing |
| `get_latest_by` | Enables `Song.objects.latest()` and `.earliest()` with no argument |
| `indexes` | The database can answer "published songs, newest first" without sorting the whole table |

Try `Song.objects.latest()` in the shell. Then remove `get_latest_by` and try again — the error
message tells you exactly what it was for.

??? tip "`ordering` is not free"

    It appends an `ORDER BY` to queries that never asked for one, including `Song.objects.count()`
    on some backends, and it can quietly defeat your careful `order_by` in a subquery. It is the
    right default for a catalogue; know that it is a default you applied globally.

---

## Part F — Be Findable

### The feed (for people)

```python title="songs/feeds.py"
from django.contrib.syndication.views import Feed
from django.urls import reverse

from .models import Song


class LatestSongsFeed(Feed):
    title = "Geetshala — latest songs"
    description = "New songs added to the Geetshala catalogue."

    def link(self):
        return reverse('songs:song_list')

    def items(self):
        return Song.objects.filter(is_published=True).order_by('-added_on')[:10]

    def item_title(self, item):
        return item.title

    def item_description(self, item):
        return item.lyrics[:200]

    def item_link(self, item):
        return item.get_absolute_url()

    def item_pubdate(self, item):
        return item.added_on
```

```python title="geetshala/urls.py"
from songs.feeds import LatestSongsFeed

path('feeds/latest/', LatestSongsFeed(), name='latest_songs_feed'),
```

Note the feed class is **instantiated** in the URLconf — `LatestSongsFeed()`, with parentheses. It is
a callable object, not a view function. Forget them and you get a confusing error about the class
not being callable in the way Django expects.

`added_on` is the field you added in Assignment 4, finally earning its place: a feed ordered by
release date would announce a 1970s song as "new" the day you type it in. Feeds are ordered by when
*you* published, not when the world did.

Paste the URL into a feed reader, or the
[W3C Feed Validator](https://validator.w3.org/feed/) if your site is reachable. Also just open
`view-source:` on it — it is XML, and it is readable.

### The sitemap (for crawlers)

```python title="songs/sitemaps.py"
from django.contrib.sitemaps import Sitemap
from django.urls import reverse

from .models import Song


class SongSitemap(Sitemap):
    changefreq = "weekly"
    priority = 0.8

    def items(self):
        return Song.objects.filter(is_published=True)

    def lastmod(self, obj):
        return obj.added_on

    # location() is not needed: Sitemap calls get_absolute_url() by default


class StaticViewSitemap(Sitemap):
    changefreq = "monthly"
    priority = 0.5

    def items(self):
        return ['songs:song_list', 'feedback:feedback']

    def location(self, item):
        return reverse(item)
```

```python title="geetshala/settings.py"
INSTALLED_APPS = [..., 'django.contrib.sitemaps']
```

```python title="geetshala/urls.py"
from django.contrib.sitemaps.views import sitemap
from songs.sitemaps import SongSitemap, StaticViewSitemap

sitemaps = {'songs': SongSitemap, 'static': StaticViewSitemap}

path('sitemap.xml', sitemap, {'sitemaps': sitemaps}, name='django.contrib.sitemaps.views.sitemap'),
```

!!! warning "The sitemap needs to know your domain — and it will tell you so"

    A sitemap contains absolute URLs, and Django gets the domain from the `sites` framework. If
    `django.contrib.sites` is not installed you will get
    `ImproperlyConfigured: To use sitemaps, either enable the sites framework or pass a Site/RequestSite object`.

    Add `'django.contrib.sites'` to `INSTALLED_APPS`, set `SITE_ID = 1`, migrate, then edit the Site
    record in the admin so it says `127.0.0.1:8000` rather than `example.com`. Unit 4 explains what
    else the sites framework is for — you are meeting it early because sitemaps insist.

**This is what `get_absolute_url` was for.** The feed uses it, the sitemap uses it, your templates
use it, and `CreateView` redirects to it. One method, four consumers — and if you had hardcoded
`/songs/3/` in any of them, changing the URL pattern would break them silently.

### `robots.txt`

```python title="geetshala/urls.py"
from django.views.generic import TemplateView

path('robots.txt', TemplateView.as_view(
    template_name='robots.txt', content_type='text/plain'), name='robots'),
```

```plaintext title="templates/robots.txt"
User-agent: *
Disallow: /admin/
Disallow: /accounts/
Allow: /

Sitemap: http://127.0.0.1:8000/sitemap.xml
```

`TemplateView` with a `content_type` — a generic view from Assignment 6, serving something that is
not HTML. The two halves of Unit 3 meeting.

!!! note "`robots.txt` is a request, not a fence"

    Well-behaved crawlers obey it. Nothing enforces it, and listing `/admin/` there tells a curious
    human exactly where to look. It is not a security control; Unit 4's authentication is.

### SEO and OpenGraph tags

```html title="templates/base.html — in <head>"
<meta name="description" content="{% block meta_description %}{{ site_tagline }}{% endblock %}">
<meta property="og:site_name" content="{{ site_name }}">
<meta property="og:title" content="{% block og_title %}{{ site_name }}{% endblock %}">
<meta property="og:description" content="{% block meta_description %}{{ site_tagline }}{% endblock %}">
<meta property="og:type" content="website">
<meta property="og:url" content="{{ request.build_absolute_uri }}">
<link rel="alternate" type="application/rss+xml" title="Latest songs"
      href="{% url 'latest_songs_feed' %}">
```

```html title="songs/templates/songs/song_detail.html"
{% block og_title %}{{ song.title }} — {{ site_name }}{% endblock %}
{% block meta_description %}{{ song.lyrics|first_lines:1 }}{% endblock %}
```

`{{ site_name }}` and `{{ site_tagline }}` come from Assignment 7's context processor, and
`first_lines` is Assignment 7's filter. That `<link rel="alternate">` is what makes a browser or
reader offer to subscribe without anyone typing the feed URL.

??? tip "A block used twice"

    `{% block meta_description %}` appears twice in `base.html`, and a child template overriding it
    changes both. Django allows a block to be *used* more than once but not *defined* more than
    once — if you get `'block' tag with name 'meta_description' appears more than once`, the fix is
    `{{ block.super }}` or a second block name. Work out which you need.

---

## Part G — Commit

```bash
pip freeze > requirements.txt
git add .
git commit -m "Unit 3: CSV, JSON, binary output, feeds, sitemap, and SEO metadata"
git push
```

---

## Submission Checklist

- [ ] I saw the same bytes behave four ways and understand that only the header changed
- [ ] `/songs/export.csv` downloads, and **Devanagari renders correctly in a real spreadsheet**
- [ ] The JSON endpoint returns valid JSON with a date serialised as a string
- [ ] My PDF or QR view works — the PDF opens, or the QR code scans to the right page
- [ ] If Devanagari does not render in my PDF, my README says so
- [ ] `Meta` sets `ordering`, `verbose_name`, `get_latest_by`, and an index; the migration is committed
- [ ] `Song.objects.latest()` works with no arguments
- [ ] `/feeds/latest/` returns XML, ordered by `added_on`, and opens in a feed reader
- [ ] `/sitemap.xml` lists every published song plus my static pages, with absolute URLs
- [ ] The `Site` record says my real host, not `example.com`
- [ ] `/robots.txt` serves as `text/plain`
- [ ] The detail page's `<title>`, description, and `og:` tags differ per song
- [ ] Nothing anywhere hardcodes a song URL — everything goes through `get_absolute_url` or `{% url %}`
- [ ] Everything is pushed

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 15% | MIME types and `Content-Disposition` are understood, not copied |
| 25% | CSV and JSON are correct, encoding included — the Devanagari check is not optional |
| 15% | The binary output works, or its limitation is honestly documented |
| 15% | `Meta` options are set deliberately and their effects can be explained |
| 30% | The feed, sitemap, robots.txt, and metadata all work and all resolve URLs properly |

---

## Stretch Goals

Optional, unmarked, useful.

- **A ZIP of every song as a text file**, built with `zipfile` straight into the response. Then work
  out why this is a bad idea for ten thousand songs, and what `StreamingHttpResponse` does about it.
- **A per-genre feed.** `Feed` subclasses can take arguments from the URL via `get_object()` —
  `/feeds/genre/bhajan/`. Read the syndication docs for the three methods you need.
- **JSON-LD structured data.** Add a `MusicComposition` `<script type="application/ld+json">` block
  to the detail page and check it against Google's Rich Results Test.
- **An Atom feed alongside the RSS one.** Subclass your feed, set `feed_type = Atom1Feed`, and serve
  both. Three lines for a second format.
- **Content negotiation.** Make `/songs/` return JSON when the request's `Accept` header asks for it
  and HTML otherwise. This is how real APIs do what you did by hand with `?as=` in Part A.

---

## Where to Next

Unit 3 is delivered. Your site renders, exports, syndicates, and can be found.

It also lets **anyone at all** add, edit, and delete songs. Right now `/songs/new/` is open to the
entire internet, and that has been true since Assignment 5.

← [Assignment 7 — Teach the Template Engine New Words](extending-the-template-engine.md)

- [Session and State Management](../unit-4/session-and-state-management.md)
- [Authentication and Authorization](../unit-4/authentication-and-authorization.md)
- [Unit 4 — Class Slides](../unit-4/slides.md)

→ **[Assignment 9 — Who Are You, and What May You Do?](../unit-4/accounts-and-permissions.md)**

---
