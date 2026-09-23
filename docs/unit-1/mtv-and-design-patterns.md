# Architectural Design Patterns

---

## The MTV Architecture

- Model-Template-View architecture, a variation of the traditional MVC (Model-View-Controller) pattern

* **Model(M)** - Data layer, handles data and database interactions

  Artists, Albums, Songs

- **View(V)** - Business logic layer, processes user requests, interacts with the model, and selects the appropriate template for rendering

  Displaying a list of songs, particular song, processing a form submission

- **Template(T)** - Presentation layer, manages the user interface and presentation logic

Displaying different components for same song for logged-in users and anonymous users

---

## MVC Design Pattern

- A software design pattern for developing web applications
- three main components: Model, View, and Controller

| MVC | MTV (Django) | Who writes it |
| --- | ------------ | ------------- |
| Model | Model | You — `models.py` |
| View | Template | You — `templates/` |
| Controller | View | You — `views.py` |
| — | URL dispatcher | Django, configured by you in `urls.py` |

The naming differs, the responsibilities do not. Django calls the "controller" a **view** because it
decides *what to view*, and the framework itself handles the dispatching a classic controller would do.

---

## Don't Repeat Yourself (DRY) Principle

- Every piece of knowledge must have a single, unambiguous, authoritative representation within a system
- A software development principle aimed at reducing repetition of code and promoting reusability

### 🏗️ Example of DRY in Django

- Reusable components like models, views, and templates
- creating a single template for Artist information and reusing it across different views
- Template inheritance - define a base template and extend it for specific pages with common elements

→ See [Template Inheritance](django-template-system.md#template-inheritance) for DRY applied to the
presentation layer.

---

## Where to Next

- [How Django Processes a Request](how-django-processes-a-request.md) — the MTV pieces in motion
- [Project and App Structure](project-and-app-structure.md) — how the code is organised around them

---
