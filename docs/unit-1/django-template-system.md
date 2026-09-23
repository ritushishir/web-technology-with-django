# The Django Template System

---

- DTS is Django's built-in mechanism for generating HTML, XML, or other text-based formats
- separates the presentation layer(how the data looks) from the business logic(how the data is processed) adhering to the MVT architecture

## 🎨 Using the Template System

- objective of the having a separation of data logic from presentation.
- creating template files (usually .html) that contain static HTML mixed with dynamic placeholders using tags, variables, and filters.

**Template Hierarchy and Location**

- default directory for templates is `templates/` within each app directory
- alternatively, define a global `templates/` directory at the project level and configure it in `settings.py`

```python
    # mysite/settings.py

    TEMPLATES = [
      {
        ...
        'DIRS': [BASE_DIR / 'templates'], # Points to project_root/templates/
        ...
    },
  ]
```

### 🔖 Basic Template Tags and Filters {#basic-template-tags-and-filters}

- **Variables({{...}})**: placeholders for dynamic content, enclosed in double curly braces `{{ }}`

```html
<h1>{{ song.title }}</h1>
<p>Artist: {{ song.artist.name }}</p>
<p>Comment: {{ song.comments.1 }}</p>
```

- **Template Tags**: control flow, loops, and conditional logic

| Tag                     | Purpose                                                  | Example                                             |
| ----------------------- | -------------------------------------------------------- | --------------------------------------------------- |
| {% if ... %}          | Conditional statements.                                  | `{% if user.is_authenticated %}`                    |
| {% for item in items %}         | Loops over iterable objects.                   | `{% for song in songs %}`                           |
| {% csrf_token %}      | Security tag, required in all POST forms.                | `<form method="post">{% csrf_token %}</form>`       |
| {% url 'name' arg1 %} | Looks up a URL by its defined name, avoiding hardcoding. | `<a href="{% url 'song:detail' song.id %}">...</a>` |

How to use it in templates:

```html
{% if user.is_authenticated %}
<p>Welcome, {{ user.username }}!</p>
{% else %}
<p>Please log in.</p>
{% endif %}
```

```html
{% for song in songs %}
<h2>{{ song.title }}</h2>
<p>Artist: {{ song.artist.name }}</p>
{% endfor %}
```

??? tip "Mini-Challenge: Set up Link to Details page in List of Songs and to List of Songs in Details Page"

  Use the `{% url %}` tag to create a link to the song detail page dynamically.

  ```html
    <a href="{% url 'song_detail' song.geet_id %}">View Details</a>
  ```

- **Template Filters**: modify the display of variables (e.g., formatting dates, converting text to uppercase)

* Filters are applied using the pipe `|` symbol.

* Filter - date, default, length, safe

* `{{ song.release_date | date:"F j, Y" }}`
* `{{ name              | default:"Anonymous" }}`
* `{{ comments          | length }}`
* `{{ html_content      | safe }}`

```html
  <p>Current date: {{ current_date|date:"F j, Y" }}</p>
  <p>Uppercase Name: {{ user.username|upper }}</p>
```

## Templates in Views(context of MVT)

??? tip "Mini-Challenge: What is the role of View?"

    - processes user requests
    - retrieves data from the Model
    - instructs the Django to render the appropriate Template using that data

1. The `render()` function

- combines a given template with a context dictionary and returns an HttpResponse object with that rendered text.
- easiest way to generate HTML responses using templates
- signature: `render(request, template_name, context=None, content_type=None, status=None, using=None)`

```python
from django.shortcuts import render
def song_list(request):
    songs = Song.objects.all()  # Retrieve all songs from the database
    context = {'songs': songs}  # Context dictionary to pass to the template
    return render(request, 'songs/song_list.html', context)  # Render the template with context
```

2. Manual Rendering(Under the Hood)

- simple or non-HTML responses, you might manually load and render templates using `loader` and `HttpResponse`

```python
from django.http import HttpResponse
from django.template import loader
def song_list(request):
    songs = Song.objects.all()  # Retrieve all songs from the database
    template = loader.get_template('songs/song_list.html')  # Load the template
    context = {'songs': songs}  # Context dictionary to pass to the template
    rendered_template = template.render(context, request)  # Render the template with context
    return HttpResponse(rendered_template)  # Return an HttpResponse with the rendered content
```

## 📥 Template Loading

- process of locating and loading correct template file requested by the view

For `render(request, 'songs/song_list.html', context)`

- Check `TEMPLATES` setting in `settings.py` for directories to search
- Search in app-specific `templates/` directories if `APP_DIRS` is `True
- Load the template file if found, else raise `TemplateDoesNotExist` error

**Configuration** in `settings.py`

```python
# geetshala/settings.py
TEMPLATES = [
    {
        ...
        'APP_DIRS': True,  # Enable app-level templates directory
        ...
    },
]
```

## 🧱 Template Inheritance {#template-inheritance}

- allows you to create a base template that defines the base tempalte containing common elements(header, footer, navigation) and then have child templates override or fill in specific blocks of content

- Don't Repeat Yourself (DRY) principle

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
  <head>
    <title>{% block title %} Welcome to Geetshala{% endblock %}</title>
  </head>
  <body>
    <header>
      <h1>Welcome to Geetshala</h1>
    </header>
    <nav>
      <!-- Navigation links -->
    </nav>
    <main>
      {% block content %}
      <!-- Default content can go here -->
      {% endblock %}
    </main>
    <footer>
      <p>&copy; 2024 Geetshala</p>
    </footer>
  </body>
</html>
```

```html
<!-- child.html -->
{% extends "base.html" %} {% block title %}Home - Geetshala{% endblock %} {%
block content %}
<h2>List of Songs</h2>
<p>Top Songs</p>
{% endblock %}
```

---

## Where to Next

This is the last topic in Unit 1. Two short assignments turn what you have built into a project
that is ready for Unit 2 — do them in order:

- **[Assignment 1 — Put Your Project on GitHub](project-on-github.md)** — `.gitignore`, a README,
  and a repository you can hand to anyone
- **[Assignment 2 — Make the Front Door Work](root-url-and-database-prep.md)** — point `/` at the
  song list and get ready for a real database

Going further with templates:

- [Deep Dive - Django Template System](../unit-3/deep-dive-django-templates.md) — context processors,
  custom tags and filters, custom loaders, standalone mode

---
