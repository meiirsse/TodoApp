# TodoApp

REST API для управления задачами на FastAPI.

## Stack

* FastAPI
* PostgreSQL
* SQLAlchemy
* Alembic
* JWT Authentication
* Pytest

## Installation

```bash
git clone <repository-url>
cd TodoApp

pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/todoapp
SECRET_KEY=your_secret_key
```

## Database Migrations

```bash
alembic upgrade head
```

## Run Application

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## Running Tests

```bash
pytest
```
