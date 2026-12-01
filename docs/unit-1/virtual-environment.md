### Virtual Environment

A virtual environment is an isolated Python environment that allows you to manage dependencies for different projects separately. This helps avoid conflicts between packages required by different projects.

To create and activate a virtual environment, you can use the following commands:

```bash
python -m venv myenv
source myenv/bin/activate  # On Windows use `myenv\Scripts\activate`
```

- Try to run `django-admin --version` to check if Django is installed in your virtual environment.
- If Django is not installed, you can install it using pip:

```bash
pip install django
```

### Environment Replication

Your application needs exactly replica of your virtual environment. 

??? tip "How to share the massive venv folder itself?"

    - **The Rule**: never commit the venv folder to Git
    - **Freezing**: `pip freeze > requirements.txt` -> Creates the blueprint
    - **Recreating**: `pip install -r requirements.txt`

