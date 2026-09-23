## Getting Started with Django { #getting-started-with-django }

### Setting up a Virtual Environment

- Install the latest version of Django using pip, the Python package manager

```bash
pip install django
```

- Create and activate a virtual environment to isolate your Django project dependencies

```bash
python3 -m venv myenv
source myenv/bin/activate  # On Windows use `myenv\Scripts\activate`
```

This creates and activates a [virtual environment](../unit-1/virtual-environment.md) named `myenv`.

This makes other commands available only within this isolated environment.

Verify the installation by checking the Django version

```bash
django-admin --version
```

e.g. `django-admin` command-line utility is used to create and manage Django projects and applications.

### Starting a Project

Run the following command to create a new Django project named `geetshala`:

```bash
django-admin startproject geetshala
```

- `manage.py` file - command-line utility for managing the project
- `settings.py` file - configuration settings for the project
- `urls.py` file - URL routing for the project
- `wsgi.py` file - entry point for WSGI-compatible web servers to serve the project

### Running the Development Server

```bash
python manage.py runserver
```

```bash
django-admin runserver
```

![you-should-see-django-welcome-page](..//unit-1/assets/django-welcome-page.png)

### Default SQLite Database

- Django uses SQLite as the default database as a lightweight, file-based database that requires minimal setup
- suitable for development and small-scale applications

??? tip "Mini-Challenge: Where is the configuration for SQLite Database?"

    The SQLite database file is typically located in the root directory of your Django project and is named `db.sqlite3` by default.

Swapping SQLite for a real database server comes later —
see [Database Setup](../unit-2/database-setup.md).

---

??? tip "Let the World Know What You Have Built!"

    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```

---

### Dissecting the Django Project Structure

```plaintext
geetshala/
    manage.py
    geetshala/
        __init__.py
        settings.py
        urls.py
        wsgi.py
        asgi.py
```

- The outer `geetshala/` directory is the project root directory
- `manage.py` - A command-line utility that lets you interact with this Django project in various ways
- The inner `geetshala/` directory is the actual Python package for your project. Its name is the Python package name you will need to use to import anything inside it (e.g. `geetshala.settings`).
- `__init__.py` - An empty file that tells Python that this directory should be considered a Python package.
- `settings.py` - Settings/configuration for this Django project
- `urls.py` - The URL declarations for this Django project; a "table of contents" of your Django-powered site
- `wsgi.py` - An entry-point for WSGI-compatible web servers to serve your project
- `asgi.py` - An entry-point for ASGI-compatible web servers to serve your project

---

#### [Project and App Structure](project-and-app-structure.md)

---

### Where to Next

Now that the project runs, the rest of Unit 1 covers what it actually does:

- [Architectural Design Patterns](mtv-and-design-patterns.md) — MTV, MVC, and DRY
- [How Django Processes a Request](how-django-processes-a-request.md) — request to response, step by step
- [Mapping URLs to Views](mapping-urls-to-views.md) — URLconfs, loose coupling, and dynamic URLs
- [Error Pages and Debugging](error-pages-and-debugging.md) — the pretty error page and custom 404s
- [The Django Template System](django-template-system.md) — variables, tags, filters, and inheritance

---

###### Next Steps:: Model, Administration Site, and Form Processing

---
