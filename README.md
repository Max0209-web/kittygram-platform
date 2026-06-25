# Kittygram Platform

Full-stack pet catalog application with a Django REST API and a React frontend. This repository combines the backend and frontend parts into one public portfolio snapshot.

## Backend

- Django 5.2
- Django REST Framework
- Djoser token authentication
- Cats and collections CRUD
- Owner/admin permissions through `IsOwnerOrAdminOrReadOnly`
- Pagination, filtering, likes, and collection actions
- Image handling with Pillow
- OpenAPI schema and Postman collection
- Dockerized backend runtime

## Frontend

- React 17
- React Router
- Authentication context
- Protected routes
- Reusable UI components for forms, cards, collections, modals, pagination, and controls

## Structure

```text
backend/    Django REST API
frontend/   React client
```

## Backend setup

```bash
cd backend
python -m venv .venv
. .venv/Scripts/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

## Frontend setup

```bash
cd frontend
npm install
npm start
```

## API documentation

- `backend/schema.yaml` contains the OpenAPI schema.
- `backend/kittygram_collection.json` contains a Postman collection for manual API checks.

## Public snapshot notes

Runtime data, uploaded media, local databases, virtual environments, and private environment files are excluded from the repository.
