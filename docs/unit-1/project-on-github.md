---
title: Assignment 1 · Put Your Project on GitHub
---

# Assignment 1 — Put Your Project on GitHub

**Due: before Assignment 2.** · **Effort: about an hour.**

---

## Why This Exists

Right now your entire Django project exists in exactly one place: a folder on one laptop. You may want to be able to share it with your friends and set it up on other machine as well.

And, everything after this point is *incremental* — [Assignment 2](root-url-and-database-prep.md)
changes files in this repository, and every unit from 2 onward adds to it. A version-controlled
project is what makes "add to it" safe: you can break something, look at what changed, and put it
back.

!!! quote "The habit, not the task"

    Committing is not a thing you do at the end of an assignment. It is a thing you do every time
    something works. Small commits are how you find the change that broke it.

---

## What You Are Handing In

| Deliverable | Proof |
|---|---|
| A GitHub repository holding your `geetshala` project | The repository URL |
| A clean repository — code in, generated files out | `myenv/` and `db.sqlite3` are absent |
| A README a stranger can follow | It renders on the repository front page |

**Submit:** the repository URL.

---

## Step 1 — Name It Whatever You Like

`geetshala`, `my-django-project`, `nepali-songs`, `web-tech-assignment` — the repository name is
yours to choose and nothing in the code depends on it. What matters is that it is *yours*, it is
reachable, and it has your work in it.

Keep the Django project package itself named `geetshala` though — the notes and slides refer to
`geetshala.settings` throughout, and renaming the inner package breaks every dotted path
(Session 2 demonstrated exactly this).

---

## Step 2 — Write the `.gitignore` First

Do this **before** you push. Some of what is sitting in your project folder right now must never
reach GitHub.

```plaintext title=".gitignore — in the same folder as manage.py"
# Virtual environment — thousands of files, and it is machine-specific
myenv/
venv/
.venv/
env/

# Python bytecode
__pycache__/
*.py[cod]

# The development database — data, not code
db.sqlite3
db.sqlite3-journal

# Secrets — Unit 2 puts real credentials in here
.env

# Editor and OS noise
.vscode/
.idea/
.DS_Store
```

| Line | Why it is there |
|---|---|
| `myenv/` | A virtual environment is *derived* from `requirements.txt`. Committing it pushes tens of thousands of files that will not even run on a different OS. |
| `db.sqlite3` | A database file is data, not source. Two people editing it produce merge conflicts nobody can resolve. |
| `.env` | Unit 2 moves your database password into this file. A committed password is a leaked password — and Git remembers it even after you delete it. |
| `__pycache__/` | Compiled bytecode, regenerated on every run. |

---

## Step 3 — Freeze Your Dependencies

If the virtual environment is not going into the repository, something has to say what was in it.

```bash
pip freeze > requirements.txt
```

Run this **inside your activated virtual environment**, otherwise you capture every package on your
whole machine. The file should be short — Django, `asgiref`, `sqlparse`, and little else. If it has
sixty lines, your venv was not active.

??? tip "How do I know the venv is active?"

    Your prompt shows `(myenv)` at the front, and `which python` (Windows: `where python`) points
    inside the environment folder rather than at the system Python.

---

## Step 4 — Add a README

One paragraph and four commands. A stranger — and that includes you in three months — should be
able to run your project without asking you anything.

````markdown title="README.md"
# Geetshala

A Nepali song and lyrics library, built through the Web Technology with Django course.

## Running it locally

```bash
python3 -m venv myenv
source myenv/bin/activate        # Windows: myenv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver
```

Then open <http://127.0.0.1:8000/songs/>.

## What works so far

- `/songs/` — the list of songs
- `/songs/<id>/` — one song's detail page

Data currently comes from a hardcoded list in `songs/views.py`. Unit 2 replaces it
with a database.
````

You will come back and edit this README in the next assignment. That is normal — a README that
never changes is a README nobody is reading.

---

## Step 5 — Push It

Create an empty repository on GitHub — **no** README, `.gitignore`, or licence, since you already
have your own and pre-filled files make the first push conflict.

```bash
git add .
git commit -m "Unit 1: project, URLs, views, and templates"

git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```

**Then open the repository page in your browser and actually look at it.** This is the step people
skip.

??? tip "`git push` is asking for a password and rejecting the right one"

    GitHub stopped accepting account passwords over HTTPS in 2021. Use one of:

    - a **personal access token** as the password (GitHub → Settings → Developer settings →
      Personal access tokens), or
    - **SSH keys**, and a `git@github.com:...` remote URL instead of `https://...`, or
    - the **GitHub CLI** — `gh auth login`, which sets the credentials up for you.

    Any of the three is fine. Pick one and remember which.

---

## Submission Checklist

Work down this list on the repository page in your browser, not from memory.

- [ ] The repository exists on GitHub and I can open it in a browser
- [ ] `manage.py`, `geetshala/`, and `songs/` are all there
- [ ] `myenv/` is **not** there
- [ ] `db.sqlite3` is **not** there
- [ ] `__pycache__/` is **not** there
- [ ] `.gitignore`, `README.md`, and `requirements.txt` are committed
- [ ] `requirements.txt` lists Django and is under ten lines
- [ ] The README renders on the front page
- [ ] `git status` says the working tree is clean and up to date with `origin/main`

**Submit the repository URL.**

---

## How It Is Assessed

| Weight | What is being checked |
|---|---|
| 40% | The repository is clean — generated files and secrets kept out, source kept in |
| 30% | It is reproducible — `requirements.txt` is present, accurate, and frozen from an active venv |
| 30% | The README lets someone else run the project without asking you |

---

## Where to Next

Your project is safe and shareable. Now give it a working front door.

→ **[Assignment 2 — Make the Front Door Work](root-url-and-database-prep.md)** — point `/` at the
song list and get the project ready for a real database

---
