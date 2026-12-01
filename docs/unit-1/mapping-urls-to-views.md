# Mapping URLs to Views

- URL routing system maps incoming URL requests to specific view functions or classes
- URL patterns defined in the `urls.py` file

---

## Uniform Resource Locator - URLs

- fundamental mechanism for locating resources on the web
- A reference (an address) to a resource on the Internet
- structured string that specifies the location of a resource and the protocol used to access it

Structure of a URL:

```plaintext
scheme://domain:port/path?query_string#fragment_id
```

| **Part** | **Description**                                               | **Example**            |
| -------- | ------------------------------------------------------------- | ---------------------- |
| Scheme   | The protocol to use (e.g., HTTP, HTTPS).                      | https://               |
| Hostname | The domain name or IP address of the server.                  | www.example.com        |
| Port     | The network port (optional; 80 for HTTP, 443 for HTTPS).      | :8000 (in development) |
| Path     | The specific location of the resource on the server.          | /products/detail/15/   |
| Query    | Additional parameters passed to the server (key-value pairs). | ?sort=price&limit=10   |
| Fragment | An internal section of the resource (not sent to server).     | #section-header        |

**Example**
In a Django application, the part you primarily define is the Path:

URL: `https://127.0.0.1:8000/songs/2025/`

Path: `/songs/2025/`

---

## URLconfs and Loose Coupling {#urlconfs-and-loose-coupling}

- URLconfs - URL configurations that map URL patterns to view functions or classes
- loose coupling between URL structure and view logic

URLconfs (The Map)
A URLconf is a Python list named urlpatterns containing path() definitions.

`geetshala/urls.py`(Project-level URLconf)

```python
# Project-level URLconf: routes to 'admin/' and the 'songs' app
from django.contrib import admin
from django.urls import path, include
from . import views
urlpatterns = [
    path('admin/', admin.site.urls),
    path('songs/', include('songs.urls')),  # Include URLs from the songs app
]
```

`songs/urls.py` (App-level URLconf)

```python
# App-level URLconf: routes to specific views within the songs app
from django.urls import path
from . import views
urlpatterns = [
    path('', views.song_list, name='song_list'),  # e.g., /songs/
    path('<int:song_id>/', views.song_detail, name='song_detail'),  # e.g., /songs/1/
]
```

### Loose Coupling

- a design principle that promotes separation of concerns
- the `urlpatterns` in `urls.py` files are decoupled from the actual view logic
- allows for easier maintenance and scalability of the application

**Benefit Example**

- `/songs/123/` can be routed to a view function `maintenance-mode.html` that displays a maintenance message without changing the URL structure.

- `/songs/123/` can be changed to `/geet/123/` to display the same song details without modifying the underlying view logic.

---

## Dynamic URLs {#dynamic-urls}

- URLs that contain variable parts
- allows a single URL pattern in `urls.py` to handle multiple requests with different parameters

```python
  # songs/urls.py

  from django.urls import path
  from . import views

  urlpatterns = [
    # Captures an integer (int:song_id)
    path('<int:song_id>/', views.song_detail, name='detail'),
  ]

```

**How it works**
When a user visits `/songs/543/hello-world/`, Django extracts `543` as `song_id` , passing it to the `song_detail` view function. And calls the view like this: `song_detail(request, song_id=543)`.

```python
# songs/views.py

from django.shortcuts import render
from django.http import HttpResponse

def song_detail(request, song_id):
    # The arguments (song_id) are passed directly from the URLconf
    response_text = f"You are viewing Song ID: {song_id}"
    return HttpResponse(response_text)
```

---

## Where to Next

- [Error Pages and Debugging](error-pages-and-debugging.md) — what happens when no pattern matches
- [Advanced URL Dispatching](../unit-3/advanced-url-dispatching.md) — namespaces, reverse lookups,
  and extra options passed from the URLconf

---
