# Quick Notes

**A full-stack note-taking web application for organizing notes into notebooks, folders, and bibliographic references.**

[Live Demo](https://quick-notes-app-blfx.onrender.com/) | [Demo Video](https://lnkd.in/p/eAVQC6Hp)

**Demo access:** create your own account on the live demo to try it. This is a public demo: please don't use real passwords or sensitive data.

> The demo runs on Render's free tier, so the first load may take a few seconds while the service wakes up.

## Overview

Quick Notes is a personal knowledge management app: notes can be organized into notebooks, folders, and bibliographies, tagged, searched, and filtered. It was built as a portfolio project to practice REST API design, JWT authentication, relational database modeling, and cloud deployment.

## Features

- User registration and login with JWT authentication, protected endpoints, and automatic logout when the token expires
- User-specific data isolation: each user only sees and edits their own data
- Create, edit, and delete notes, notebooks, folders, and bibliographies
- Associate notes with notebooks, folders, and bibliographic references
- Search across note fields
- Tag system with dynamic filtering by notebook, folder, bibliography, and tag
- Modal-based, responsive interface
- Database migrations with Alembic

## Screenshots

![All notes view](docs/all_notes_view.png)

![Notebooks view](docs/notebooks_view.png)

![New note creation](docs/new_note_modal.png)

![Notebook inside notebook](docs/notebook_inside_notebook.png)

![Filters inheritance](docs/filters_inheritance.png)

![Many-to-many relationships](docs/relation_many_to_many.png)

## Data model

Users own notes, notebooks, folders, and bibliographies. The model combines one-to-many relationships (for example, a user and their notes) with many-to-many relationships (notes with notebooks, and notes with bibliographies), and every query is scoped to the authenticated user.

## Tech Stack

| Category | Technology |
|---|---|
| Backend | Python, FastAPI |
| ORM & Migrations | SQLAlchemy, Alembic |
| Database | PostgreSQL |
| Authentication | JWT (Passlib, Python-Jose) |
| Frontend | HTML5, CSS3, Vanilla JavaScript, Jinja2 |
| Deployment | Render (web service and PostgreSQL database) |

## Running Locally

**Requirements:** Python 3.x and a PostgreSQL database (local or hosted).

```bash
# 1. Clone the repository
git clone https://github.com/josedanieltiradoramirez/quick-notes-app.git
cd quick-notes-app

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux / macOS

# 3. Install dependencies
pip install -r requirements.txt
```

**4. Configure environment variables.** Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/quick_notes
SECRET_KEY=GENERATE_A_RANDOM_SECRET
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SECRET_KEY` | Secret used to sign JWT tokens. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"` |

```bash
# 5. Apply database migrations
alembic upgrade head

# 6. Run the application
uvicorn app.main:app --reload
```

The app will be available at `http://127.0.0.1:8000`.


## Roadmap

- Docker support
- Automated testing and CI/CD
- New note-organization features

## Status

Portfolio project, still evolving.

## Author

**José Daniel Tirado Ramírez** | Technical Support Engineer | Python, FastAPI, PostgreSQL

- GitHub: https://github.com/josedanieltiradoramirez
- LinkedIn: https://www.linkedin.com/in/josedanieltiradoramirez
