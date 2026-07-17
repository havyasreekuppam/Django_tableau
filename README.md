# Django Tableau Placement Dashboard

This project is a small Django application that displays a Tableau Public dashboard inside a web page. The app renders a placement dashboard at the home route using Tableau's JavaScript embed code.

## Project Overview

- Framework: Django 5.2.4
- App name: `myapp`
- Main route: `/`
- Admin route: `/admin/`
- Database: SQLite for local development
- Dashboard source: Tableau Public

## Features

- Django-based web application structure
- Embedded Tableau Public visualization
- Responsive Tableau dashboard sizing for desktop, tablet, and mobile screens
- Simple home page served from `myapp/templates/index.html`

## Project Structure

```text
.
├── README.md
└── proj
    ├── manage.py
    ├── myapp
    │   ├── templates
    │   │   └── index.html
    │   ├── views.py
    │   ├── models.py
    │   ├── admin.py
    │   └── apps.py
    └── proj
        ├── settings.py
        ├── urls.py
        ├── asgi.py
        └── wsgi.py
```

## Requirements

- Python 3.10 or newer
- Django 5.2.4

## Setup Instructions

1. Clone the repository:

   ```bash
   git clone https://github.com/havyasreekuppam/Django_tableau.git
   cd Django_tableau
   ```

2. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install Django:

   ```bash
   pip install django==5.2.4
   ```

4. Move into the Django project directory:

   ```bash
   cd proj
   ```

5. Run database migrations:

   ```bash
   python manage.py migrate
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

7. Open the app in a browser:

   ```text
   http://127.0.0.1:8000/
   ```

## How It Works

The root URL is configured in `proj/proj/urls.py` and points to the `index` view in `myapp/views.py`. That view renders `myapp/templates/index.html`, which contains the Tableau Public embed code for the placement dashboard.

## Important Files

- `proj/manage.py`: Django command-line utility
- `proj/proj/settings.py`: Django settings and installed apps
- `proj/proj/urls.py`: URL routing for the project
- `proj/myapp/views.py`: View that renders the dashboard page
- `proj/myapp/templates/index.html`: HTML page with Tableau embed code

## Notes

This project is configured for local development. Before deploying to production, update security settings such as `SECRET_KEY`, `DEBUG`, and `ALLOWED_HOSTS`.

The local SQLite database file (`db.sqlite3`) is generated after running migrations and is not committed to the repository.
