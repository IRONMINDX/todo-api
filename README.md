# Todo API

A RESTful Todo API built with **FastAPI**, **SQLAlchemy**, and **PostgreSQL**. The repository is developed through ten sequential feature branches, with each branch representing a development milestone from the initial scaffold through automated testing.

> **Repository note:** GitHub's default branch is `feature/task-01-project-setup`. The later milestones are maintained in their own branches rather than being merged into that default branch. To work with the most complete implementation documented here, check out `feature/task-10-testing_automation`.

## Development history — all 10 branches

The branches form a progression of features. Each milestone builds on the work introduced earlier.

| # | Branch | Milestone | What it introduces |
|---|---|---|---|
| 01 | [`feature/task-01-project-setup`](https://github.com/IRONMINDX/todo-api/tree/feature/task-01-project-setup) | Project setup | FastAPI application entry point, health-check route, dependency list, and an organised application package structure. |
| 02 | [`feature/task-02-database`](https://github.com/IRONMINDX/todo-api/tree/feature/task-02-database) | PostgreSQL integration | SQLAlchemy engine, session factory, and declarative model base for connecting the application to PostgreSQL. |
| 03 | [`feature/task-03-alembic_migrations`](https://github.com/IRONMINDX/todo-api/tree/feature/task-03-alembic_migrations) | Database migrations | Alembic configuration and migration environment, preparing the project to version and apply database schema changes. |
| 04 | [`feature/task-04-user_module`](https://github.com/IRONMINDX/todo-api/tree/feature/task-04-user_module) | User module | User database model and Pydantic schemas for creating, updating, and serialising user data; an initial users-table migration. |
| 05 | [`feature/task-05-repository`](https://github.com/IRONMINDX/todo-api/tree/feature/task-05-repository) | Repository layer | A user repository that encapsulates database operations such as creating, retrieving, updating, and deleting users. |
| 06 | [`feature/task-06-service`](https://github.com/IRONMINDX/todo-api/tree/feature/task-06-service) | Service layer | User service logic and validation, including required-name checks and duplicate-email checks. |
| 07 | [`feature/task-07-todo_module`](https://github.com/IRONMINDX/todo-api/tree/feature/task-07-todo_module) | Todo module | Todo model and schemas, user-to-todo relationship, database migrations, and CRUD API routes backed by repository and service layers. |
| 08 | [`feature/task-08-Search_filter`](https://github.com/IRONMINDX/todo-api/tree/feature/task-08-Search_filter) | Search, filtering, pagination | Todo listing can be narrowed by title search, status, and priority, and paginated using page and page-size parameters. |
| 09 | [`feature/task-09-error_handling`](https://github.com/IRONMINDX/todo-api/tree/feature/task-09-error_handling) | Error handling and logging | Custom handlers for validation and unexpected errors, plus HTTP request logging and execution-time measurement. |
| 10 | [`feature/task-10-testing_automation`](https://github.com/IRONMINDX/todo-api/tree/feature/task-10-testing_automation) | Testing automation | Pytest test files for the health endpoint and Todo API, completing the ten-branch development sequence. |

## Feature overview in Task 10

The following describes the code present in `feature/task-10-testing_automation`, not necessarily the code available on the default branch.

- **Health check:** `GET /health`.
- **Todo creation:** `POST /todos/`.
- **Todo listing:** `GET /todos/`, with optional search, status, priority, and pagination filters.
- **Todo retrieval:** `GET /todos/{todo_id}`.
- **Todo update:** `PUT /todos/{todo_id}`.
- **Todo deletion:** `DELETE /todos/{todo_id}`.
- **Persistence:** PostgreSQL through SQLAlchemy.
- **Schema management:** Alembic migration scripts for users, todos, and the todo due-date field.
- **Application structure:** route, schema, model, repository, and service modules.
- **Error responses and logs:** custom exception handlers and request logging.
- **Tests:** pytest files under `tests/`.

The user module currently provides model, schema, repository, and service components. A user-facing registration/login API or authentication system is **not** documented as implemented.

## Tech stack

- **Python**
- **FastAPI** — HTTP API framework
- **Pydantic** — request validation and response schemas
- **SQLAlchemy 2.x** — ORM and database sessions
- **PostgreSQL** — relational database
- **Alembic** — database schema migrations
- **Uvicorn** — ASGI development server
- **python-dotenv** — local environment variable loading
- **pytest** — automated tests

Pinned dependency versions are listed in `requirements.txt`.

## Architecture

The later branches organise the application into layers:

```text
HTTP request
    |
    v
app/api/             FastAPI routes and HTTP concerns
    |
    v
app/services/        Business rules and validation
    |
    v
app/repositories/    Database access
    |
    v
app/models/          SQLAlchemy ORM models
    |
    v
PostgreSQL
```

Pydantic request and response schemas live in `app/schemas/`. Database setup is in `app/db/`, migrations are in `alembic/`, exception handlers are in `app/exceptions/`, and request logging middleware is in `app/middleware/`.

## Project structure (Task 10)

```text
todo-api/
├── alembic/
│   ├── versions/                 # Versioned database migrations
│   └── env.py
├── app/
│   ├── api/
│   │   ├── health.py
│   │   └── todo.py
│   ├── db/
│   │   └── database.py
│   ├── exceptions/
│   │   └── handlers.py
│   ├── middleware/
│   │   └── logging.py
│   ├── models/
│   │   ├── todo.py
│   │   └── user.py
│   ├── repositories/
│   │   ├── todo_repository.py
│   │   └── user_repository.py
│   ├── schemas/
│   │   ├── todo.py
│   │   └── user.py
│   └── services/
│       ├── todo_service.py
│       └── user_service.py
├── tests/
│   ├── test_health.py
│   └── test_todos.py
├── alembic.ini
├── main.py
└── requirements.txt
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/IRONMINDX/todo-api.git
cd todo-api
```

### 2. Check out the complete feature branch

```bash
git switch feature/task-10-testing_automation
```

### 3. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\\venv\\Scripts\\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Configure PostgreSQL

Create a PostgreSQL database, then add a `.env` file in the repository root:

```env
DATABASE_URL=postgresql://<username>:<password>@localhost:5432/<database_name>
```

Replace the placeholders with your local PostgreSQL credentials. Do not commit the `.env` file.

The application database module reads `DATABASE_URL` from the environment. The checked-in Alembic configuration also contains a database URL in `alembic.ini`; make sure it points to your intended development database before running migrations.

### 6. Apply database migrations

After configuring the database URL for Alembic:

```bash
alembic upgrade head
```

### 7. Start the API

```bash
uvicorn main:app --reload
```

The development server runs at `http://127.0.0.1:8000`.

- Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

## API reference

The endpoints below describe the Task 10 Todo API routes.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/todos/` | Create a todo |
| GET | `/todos/` | List todos, with optional filters and pagination |
| GET | `/todos/{todo_id}` | Retrieve a todo by UUID |
| PUT | `/todos/{todo_id}` | Update a todo |
| DELETE | `/todos/{todo_id}` | Delete a todo |

### Create a todo

`POST /todos/`

Example request:

```json
{
  "title": "Finish the API README",
  "description": "Document the project branches",
  "status": "pending",
  "priority": "high",
  "due_date": null,
  "user_id": "85dc421f-d43c-46d5-a76e-054b13494ebd"
}
```

The `user_id` must refer to an existing user because each todo is associated with a user.

### List, search, filter, and paginate todos

`GET /todos/`

Supported query parameters:

| Parameter | Description |
|---|---|
| `page` | Page number (defaults to `1`) |
| `page_size` | Number of records per page (defaults to `10`) |
| `search` | Case-insensitive match against the todo title |
| `status` | Exact status filter |
| `priority` | Exact priority filter |

Example:

```http
GET /todos/?page=1&page_size=10&search=README&status=pending&priority=high
```

### Retrieve, update, and delete

Use the todo UUID in the path:

```http
GET    /todos/{todo_id}
PUT    /todos/{todo_id}
DELETE /todos/{todo_id}
```

Example update body:

```json
{
  "title": "README completed",
  "status": "completed",
  "priority": "low"
}
```

## Running tests

On the Task 10 branch:

```bash
pytest
```

The repository includes tests for the health endpoint and Todo API operations. The test suite is an initial implementation; configure a test database and review test data/fixtures before treating it as a fully isolated CI test suite.

## Development notes and known limitations

- The ten branches document the development progression; they are not ten separate deployable services.
- The default branch remains Task 01. Task 10 is the branch containing the most complete implementation in this sequence.
- The current Todo API associates todos with a user ID, but user registration, login, and authentication endpoints are not present in the documented routes.
- Configure both the application's `DATABASE_URL` and Alembic's database URL for the same local database before running migrations.
- The tests are present, but their existence alone does not imply that the suite currently passes in every environment.
- No license has been specified in the repository.

## License

No license has been specified yet.
