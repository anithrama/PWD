

https://github.com/user-attachments/assets/140c3460-f70c-47e5-b2a8-4ce40fe150b8

﻿# PWD Management System

A Django-based public works department (PWD) management system designed to manage contractors, staff, tenders, work assignments, complaints, and progress tracking.

## Overview

This project provides a centralized workflow for handling PWD operations, including:

- Contractor registration and approval
- Staff management and assignment
- Tender creation, quotes, allotment, and review
- Work creation, allotment, and completion tracking
- Public complaint submission and response handling
- Media uploads for contractor documents and staff profiles

## Technology Stack

- Python 3.13
- Django 5.1.7
- SQLite (development)
- Django templates for frontend rendering
- Static file handling with Django staticfiles
- Media file handling for uploads

## Repository Structure

```
pwd/
  README.md
  db.sqlite3
  manage.py
  media/
  pwd/
    __init__.py
    asgi.py
    settings.py
    urls.py
    wsgi.py
  pwdapp/
    admin.py
    apps.py
    models.py
    views.py
    migrations/
    static/
    templates/
```

## Key Modules

- `pwd/settings.py` — project configuration, database setup, static/media settings
- `pwd/urls.py` — URL routing and view mapping
- `pwdapp/models.py` — core data models for login, contractors, staff, categories, tenders, work, and complaints
- `pwdapp/views.py` — application logic for authentication, registration, management, and workflow operations
- `pwdapp/templates/` — HTML templates for admin, staff, contractor, and public interfaces

## Features

- Admin dashboard for managing contractors, staff, categories, work, and complaints
- Contractor registration with file upload support for license documents
- Staff registration and approval workflows
- Tender lifecycle: creation, application, allotment, acceptance, and review
- Work management: create, assign, track progress, and complete
- Public complaint submission and admin response handling
- Role-based dashboards for admin, contractor, and staff users

## Installation

1. Clone the repository:

```bash
git clone https://github.com/anithrama/PWD.git
cd PWD
```

2. Install Python dependencies:

```bash
pip install django
```

3. Apply database migrations:

```bash
cd pwd
python manage.py migrate
```

4. Create a Django superuser:

```bash
python manage.py createsuperuser
```

5. Run the development server:

```bash
python manage.py runserver
```

6. Open the application in a browser:

```
http://127.0.0.1:8000/
```

7. Access the admin interface:

```
http://127.0.0.1:8000/admin/
```

## Configuration Notes

- The project uses SQLite by default for local development.
- Media files are stored under the `media/` directory.
- Debug mode is enabled in `pwd/settings.py` (`DEBUG = True`). Disable this in production.

## Recommended Improvements

- Replace plaintext custom login storage with Django `User` model authentication.
- Add form validation and stronger password policies.
- Add a `.gitignore` file to exclude `db.sqlite3`, `media/`, and `__pycache__/` files.
- Harden production settings by moving secrets out of source control.

## Security Considerations

- Do not use the current settings in a production environment.
- Ensure the `SECRET_KEY` is kept private and never committed to public repositories.
- Use secure password hashing and user authentication for all accounts.

## Contact

For questions or support, review the app source files in `pwd/pwdapp/` and the routing logic in `pwd/urls.py`.
