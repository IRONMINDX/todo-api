# Todo API

A REST API for managing todo items, built with [FastAPI](https://fastapi.tiangolo.com/). This repository is currently in its initial project-setup stage.

## Current status

The application currently exposes a health-check endpoint:

- `GET /health` — returns `{"status": "healthy"}`.

The project also includes an application package scaffold intended to keep API routes, configuration, database code, models, schemas, repositories, services, middleware, utilities, and tests organised as the project grows. These areas are scaffolded; they are not yet implemented as complete features.

## Tech stack

- **Python**
- **FastAPI** — API framework
- **Pydantic** — data validation (via FastAPI)
- **Uvicorn** — ASGI development server
- **python-dotenv** — environment variable support

Exact dependency versions are pinned in `requirements.txt`.

## Project structure

```text
todo-api/
├── app/
│   ├── api/             # API route modules
│   ├── config/          # Application configuration
│   ├── core/            # Core application components
│   ├── db/              # Database integration
│   ├── middleware/      # Custom middleware
│   ├── models/          # Database models
│   ├── repositories/    # Data-access layer
│   ├── schemas/         # Request/response schemas
│   ├── services/        # Business logic
│   ├── tests/           # Automated tests
│   └── utils/           # Shared utilities
├── main.py              # FastAPI application entry point
└── requirements.txt     # Python dependencies
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/IRONMINDX/todo-api.git
cd todo-api
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the development server

```bash
uvicorn main:app --reload
```

The API will be available at:

- API base URL: http://127.0.0.1:8000
- Interactive Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## API

### Health check

Check whether the application is responding.

**Request**

```http
GET /health
```

**Response**

```json
{
  "status": "healthy"
}
```

You can try it with curl:

```bash
curl http://127.0.0.1:8000/health
```

## Development notes

- Keep API route handlers focused on HTTP concerns.
- Put business logic in the service layer and data-access logic in the repository layer as those layers are implemented.
- Use Pydantic schemas to validate API input and shape responses.
- Keep configuration and secrets out of source control. A local `.env` file is ignored by Git.

## Roadmap

The repository structure is prepared for the next stages of development, which may include:

- Database configuration and migrations
- User and todo data models
- CRUD endpoints for todo items
- Repository and service-layer implementation
- Automated tests

These are planned development areas, not features claimed to be available in the current setup.

## License

No license has been specified yet.