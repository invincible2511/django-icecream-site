# django-icecream-site

Django learning project (2022): a small multi-page website for a fictional ice-cream shop ("Acronto Ice-Creams") with a contact form saved to the database.

## What it does

- Home, About, Services and Contact pages rendered from Django templates that share a Bootstrap base layout.
- The contact form validates minimum lengths, saves a `Contact` record (name, email, phone, message, date) and shows a success or error message.
- Submissions can be browsed in the Django admin, which has custom site titles.

## Screenshots

![Screenshot 1](https://user-images.githubusercontent.com/74676573/193886201-4f733c3a-1f43-4d5a-b040-b3ab7a29d070.png)
![Screenshot 2](https://user-images.githubusercontent.com/74676573/193886345-21bcd939-9897-4f1a-bb3d-0bac67f88897.png)
![Screenshot 3](https://user-images.githubusercontent.com/74676573/193886374-baab50e7-b885-4df0-9d6e-c9c02cac7dcb.png)
![Screenshot 4](https://user-images.githubusercontent.com/74676573/193886504-4b7183cb-2d57-4b05-9627-feda9b954f26.png)
![Screenshot 5](https://user-images.githubusercontent.com/74676573/193886623-6b273ff4-7f33-4b71-92d3-a96ea4e6512b.png)
![Screenshot 6](https://user-images.githubusercontent.com/74676573/193886631-41fa7843-9bdc-4b7c-bb02-de80eee8fb64.png)

## Tech stack

Python, Django 4.0, SQLite, Bootstrap.

## How to run

```bash
cd onl_icecream_DJ
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install "django>=4.0,<5"
export DJANGO_SECRET_KEY="any-long-random-string"   # optional for local use
python manage.py migrate               # creates db.sqlite3
python manage.py createsuperuser       # optional, for /admin
python manage.py runserver             # http://127.0.0.1:8000
```

Without `DJANGO_SECRET_KEY` the app falls back to a development-only key.

## Project structure

```
onl_icecream_DJ/
  manage.py
  project1/        settings, root URLs (admin + home app)
  home/            Contact model, views for the four pages, migrations
  templates/       base.html and one template per page
  static/img/      site images
```

## Notes and limitations

- This is a learning project. `DEBUG` is on and `ALLOWED_HOSTS` is empty, so it is set up for local use only.
- There is no `requirements.txt`. The project was generated with Django 4.0.2.
- The contact form only checks field lengths and does not validate email or phone formats.
