# How Django Processes a Request

---

## Dynamic Web Pages

- static web pages - same content for every user
- dynamic web pages - content changes based on user interactions, preferences, or other factors

## Dynamic Content

- generated on-the-fly based on user requests and interactions
- personalized user experiences, real-time data updates, and interactive features
- examples - social media feeds, e-commerce product recommendations, news websites

- **View** - processes user requests, retrieves data from the **model**, and selects the appropriate **template** for rendering dynamic content

## The Request Flow

![how-django-processes-a-request](assets/how-django-processes-a-request.png)

- Example of a user requesting a web page from a Django application `/songs`

![django-invalid-url-requests](assets/invalid-url.png)

??? tip "Mini-Challenge: What happens when an invalid URL is requested?"

    When an invalid URL is requested, Django returns a 404 Not Found error page, indicating that the requested resource could not be found on the server.

??? tip "Mini-Challenge: What is the sequence of steps Django takes to process a request?"

    1. User sends a request to `/songs`
    2. Django's URL dispatcher matches the URL to a view function
    3. The view function retrieves data from the model (e.g., list of songs)
    4. The view selects a template and passes the data to it
    5. The template renders the HTML with dynamic content
    6. Django sends the rendered HTML back to the user's browser

??? tip "Mini-Challenge: Resolve this issue - The requested URL /songs was not found on this server."

    - App Registration: Ensure that the app containing the `/songs` view is registered in the `INSTALLED_APPS` list in `settings.py`.
    - URL Configuration: Verify that the URL pattern for `/songs` is correctly defined in the `urls.py` file of the project or app.
    - View Function: Check that the view function handling the `/songs` request is properly implemented and returns a valid HTTP response.

---

## Where to Next

- [Mapping URLs to Views](mapping-urls-to-views.md) — the dispatcher step in detail
- [The Django Template System](django-template-system.md) — the rendering step in detail
- [Error Pages and Debugging](error-pages-and-debugging.md) — what you see when a step fails

---
