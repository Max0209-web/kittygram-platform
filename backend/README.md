# Kittygram Backend

Django REST Framework API for cats, collections, likes, and user authentication.

## Tech

- Python 3.11+
- Django 5.2
- Django REST Framework
- Djoser
- SQLite for local development
- Pillow
- Docker

## Run

```bash
python -m venv .venv
. .venv/Scripts/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

## API assets

- `schema.yaml` - OpenAPI schema.
- `kittygram_collection.json` - Postman collection.
