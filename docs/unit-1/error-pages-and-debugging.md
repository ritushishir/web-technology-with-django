# Error Pages and Debugging

---

## Django's Pretty Error

- pretty error pages during development
- detailed error messages with stack traces and debugging information
- project is in DEBUG mode (`DEBUG = True` in `settings.py`)

**Key Features of the Pretty Error Page**

- **Stack Trace**: shows the sequence of function calls that led to the error
- **Code Context**: provides a snippet of code around the line where the error occurred, helping to identify the issue
- **Variable Inspection**: allows inspection of local variables at the point of error
- **Request Information**: displays details about the HTTP request that caused the error, including headers and GET/POST data
- **Settings Overview**: shows relevant settings from `settings.py` that might affect the error

??? tip "Mini-Challenge: What happens in PRODUCTION?"

    - ⚠️ Security Note: Sensitive Information Might Be Exposed
    - Set `DEBUG = False` in production server. Django will send a generic HTTP 500 error page to the user and log the detailed error internally.

---

## ❓ 404 Errors (Page Not Found)

- occurs when a user requests a URL that does not exist in the application
- Django returns a 404 Not Found error page
- customizable 404 error page to provide a better user experience

**Handling 404 Errors in Django**

- URL Resolution: Ensure that the requested URL is correctly defined in the `urls.py` file
- View Logic: Verify that the view function handling the request is properly implemented and returns a valid HTTP response
- Custom 404 Page: Create a custom 404 error template (e.g., `404.html`) and configure Django to use it by setting `handler404` in the project's `urls.py` file

```python
  # geetshala/urls.py
  from django.contrib import admin
  from django.urls import path
  from django.conf.urls import handler404
  from . import views
  urlpatterns = [
      path('admin/', admin.site.urls),
  ]
  handler404 = 'geetshala.views.custom_404_view'
```

```python
  # geetshala/views.py
  from django.http import HttpResponse

  def custom_404_view(request, exception):
    return HttpResponse("Custom 404 - Trying to render a page", status=404)
```

---

## Where to Next

- [Mapping URLs to Views](mapping-urls-to-views.md) — why a URL fails to match in the first place
- [Middleware and Security](../unit-4/middleware-and-security.md) — the production side of `DEBUG = False`

---
