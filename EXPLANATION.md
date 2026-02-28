# FastAPI Todo App - End-to-End Flow

## Project Structure

```
fastapi_todo/
├── .env              ← Database credentials
├── .gitignore        ← Ignores venv, __pycache__, .env
├── requirements.txt  ← Python dependencies
├── database.py       ← DB connection setup
├── models.py         ← SQLAlchemy table model
├── schemas.py        ← Pydantic request/response schemas
├── main.py           ← FastAPI app with CRUD routes
└── venv/             ← Virtual environment (dependencies only)
```

## Request Flow

```
Client (Browser/Postman) → Uvicorn → FastAPI → Route Handler → Database → Response
```

---

## File-by-File Breakdown

### 1. `database.py` - Database Connection Layer

```
.env (DATABASE_URL) → load_dotenv() → create_engine() → SessionLocal → Base
```

- Reads `DATABASE_URL` from `.env` using `python-dotenv`
- `create_engine()` creates a **connection pool** to PostgreSQL
- `SessionLocal` is a **session factory** — each call to `SessionLocal()` creates a new database session
- `Base` is the base class all models inherit from (for table mapping)

### 2. `models.py` - SQLAlchemy ORM Model

```
Base → Todo class → maps to "todos" table in PostgreSQL
```

- Defines the `todos` table structure: `id`, `title`, `description`, `completed`
- SQLAlchemy uses this to generate SQL (CREATE TABLE, SELECT, INSERT, etc.)
- Each row in the `todos` table becomes a `Todo` Python object

### 3. `schemas.py` - Pydantic Schemas (Request/Response Validation)

```
TodoBase (shared fields) → TodoCreate (for input) → Todo (for output, includes id)
```

- **`TodoBase`** — common fields shared by all schemas (`title`, `description`, `completed`)
- **`TodoCreate`** — used for validating incoming JSON request bodies (POST/PUT)
- **`Todo`** — used for shaping JSON responses, includes `id` from the database
- `from_attributes = True` tells Pydantic to read data from SQLAlchemy model attributes (ORM mode)

### 4. `main.py` - FastAPI App & Route Handlers

```
Request → get_db() dependency → route handler → SQLAlchemy query → Response
```

- `Base.metadata.create_all(bind=engine)` — auto-creates the `todos` table on startup if it doesn't exist
- `get_db()` — a **dependency** that creates a DB session per request and closes it after

---

## Example Flow: `POST /todos`

1. Client sends `{"title": "Buy milk", "description": "From the store"}`
2. FastAPI validates the JSON body against `TodoCreate` schema
3. `get_db()` dependency creates a new DB session
4. Handler creates a `Todo` ORM object from the validated data
5. `db.add(db_todo)` — stages the new row
6. `db.commit()` — writes to PostgreSQL
7. `db.refresh(db_todo)` — reloads the object to get the auto-generated `id`
8. FastAPI serializes the response using the `Todo` schema and returns JSON
9. `finally: db.close()` — closes the DB session

---

## API Endpoints

| Method   | URL             | Action            |
| -------- | --------------- | ----------------- |
| `POST`   | `/todos`        | Create a new todo |
| `GET`    | `/todos`        | Get all todos     |
| `GET`    | `/todos/{id}`   | Get one todo      |
| `PUT`    | `/todos/{id}`   | Update a todo     |
| `DELETE` | `/todos/{id}`   | Delete a todo     |

---

## How to Run

```bash
cd fastapi_todo
python -m venv venv
source venv/Scripts/activate   # Windows Git Bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** for the interactive Swagger UI.

---

## In-Depth End-to-End Flow: `POST /todos`

### The Big Picture

```
Client                    FastAPI                     PostgreSQL
(Postman/Browser)         (Python Server)             (Database)
      │                        │                          │
      │  POST /todos           │                          │
      │  {"title":"Buy milk"}  │                          │
      │───────────────────────>│                          │
      │                        │                          │
      │                   1. Validate JSON (schemas.py)   │
      │                   2. Open DB session (database.py)│
      │                   3. Create ORM object (models.py)│
      │                        │                          │
      │                        │  INSERT INTO todos...    │
      │                        │─────────────────────────>│
      │                        │                          │
      │                        │  returns row with id=1   │
      │                        │<─────────────────────────│
      │                        │                          │
      │                   4. Close DB session              │
      │                   5. Serialize response (schemas.py)
      │                        │                          │
      │  {"id":1,"title":...}  │                          │
      │<───────────────────────│                          │
```

### Step 0 — Server starts (`main.py:1-8`)

```python
from database import engine, SessionLocal        # loads DB connection
from models import Base, Todo                     # loads table definition

Base.metadata.create_all(bind=engine)             # creates "todos" table if not exists
app = FastAPI()                                   # creates the app
```

On startup:
```
.env loaded → DATABASE_URL read → engine connects to PostgreSQL → table created
```

### Step 1 — Client sends request

```bash
curl -X POST http://127.0.0.1:8000/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy milk", "description": "From store"}'
```

Uvicorn receives this HTTP request and hands it to FastAPI.

### Step 2 — FastAPI matches the route (`main.py:23-24`)

```python
@app.post("/todos", response_model=TodoSchema)
def create_todo(todo: TodoCreate, db: Session = Depends(get_db)):
```

FastAPI sees `POST /todos` and matches this handler. Before calling it, two things happen:

**A) Validate the request body** → `todo: TodoCreate`

```python
# schemas.py
class TodoCreate(TodoBase):
    pass

class TodoBase(BaseModel):
    title: str                      # ← required
    description: str | None = None  # ← optional, defaults to None
    completed: bool = False         # ← optional, defaults to False
```

FastAPI takes the raw JSON `{"title": "Buy milk", "description": "From store"}` and:
- Checks `title` exists and is a string
- Checks `description` is a string or null
- `completed` not sent → defaults to `False`

If validation fails (e.g., no `title`), FastAPI immediately returns `422 Validation Error` — the handler never runs.

**B) Resolve the dependency** → `db: Session = Depends(get_db)`

```python
# main.py:14-19
def get_db():
    db = SessionLocal()    # ← opens a new DB connection
    try:
        yield db           # ← gives it to the handler
    finally:
        db.close()         # ← closes it after handler finishes
```

`Depends(get_db)` means: "Before running this handler, call `get_db()`, and pass the result as `db`."

### Step 3 — Handler executes (`main.py:25-30`)

```python
def create_todo(todo: TodoCreate, db: Session = Depends(get_db)):
    db_todo = Todo(**todo.model_dump())
    db.add(db_todo)
    db.commit()
    db.refresh(db_todo)
    return db_todo
```

Line by line:

**`Todo(**todo.model_dump())`**
```python
todo.model_dump()  →  {"title": "Buy milk", "description": "From store", "completed": False}
Todo(**{...})      →  Todo(title="Buy milk", description="From store", completed=False)
```
Creates a SQLAlchemy ORM object (a Python object that maps to a DB row).

**`db.add(db_todo)`**
```
Stages the object → "I want to insert this row, but don't send to DB yet"
```

**`db.commit()`**
```sql
INSERT INTO todos (title, description, completed) VALUES ('Buy milk', 'From store', False);
-- PostgreSQL generates id = 1 and saves the row
```

**`db.refresh(db_todo)`**
```sql
SELECT * FROM todos WHERE id = 1;
-- Fills db_todo.id = 1 (which was auto-generated by PostgreSQL)
```

**`return db_todo`**
```
Returns the ORM object to FastAPI for serialization.
```

### Step 4 — FastAPI serializes the response

```python
@app.post("/todos", response_model=TodoSchema)
```

`response_model=TodoSchema` tells FastAPI to convert the ORM object using:

```python
# schemas.py
class Todo(TodoBase):
    id: int                    # ← includes the DB-generated id
    class Config:
        from_attributes = True # ← reads from ORM object attributes
```

FastAPI reads:
```python
db_todo.id          → 1
db_todo.title       → "Buy milk"
db_todo.description → "From store"
db_todo.completed   → False
```

Produces JSON:
```json
{"id": 1, "title": "Buy milk", "description": "From store", "completed": false}
```

### Step 5 — Cleanup

After the handler returns, `get_db()` runs the `finally` block:

```python
finally:
    db.close()    # ← connection returned to the pool
```

### Step 6 — Response sent to client

Uvicorn sends back:
```
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 1, "title": "Buy milk", "description": "From store", "completed": false}
```

---

## Summary: One request, four files

```
main.py          ─── Route handler, app setup, dependency injection
  │
  ├── schemas.py ─── Validates INPUT json, shapes OUTPUT json
  │
  ├── models.py  ─── Defines the database table as a Python class
  │
  └── database.py ── Connects to PostgreSQL, provides session factory
```

| Step | File | What happens |
|------|------|-------------|
| 1 | `schemas.py` | Validate incoming JSON against `TodoCreate` |
| 2 | `database.py` | `SessionLocal()` opens a DB session |
| 3 | `models.py` | `Todo(...)` creates an ORM object |
| 4 | `main.py` | `db.add()` → `db.commit()` → `db.refresh()` |
| 5 | `schemas.py` | `TodoSchema` serializes ORM object → JSON response |
| 6 | `database.py` | `db.close()` returns connection to pool |

---

## Key Concepts

### Why `models.Todo` vs `schemas.Todo`?

| | `models.Todo` (SQLAlchemy) | `schemas.Todo` (Pydantic) |
|---|---|---|
| **Purpose** | Maps to DB table | Validates JSON request/response |
| **Used for** | `db.query(Todo)`, `db.add(Todo(...))` | FastAPI `response_model` |
| **Lives in** | PostgreSQL rows | HTTP request/response bodies |

That's why `main.py` aliases the schema:
```python
from schemas import TodoCreate, Todo as TodoSchema  # ← renamed to avoid clash
from models import Base, Todo                        # ← this is the DB model
```

### What is `Base.metadata.create_all()`?

`Base` keeps a registry of every model class that inherits from it. When you write `class Todo(Base)`, SQLAlchemy registers the `todos` table inside `Base.metadata`. `create_all()` generates the CREATE TABLE SQL for all registered models.

---

## Bugs That Were Fixed

| File         | Bug                                      | Fix                                        |
| ------------ | ---------------------------------------- | ------------------------------------------ |
| `main.py`    | `db = SessionLocal` (not called)         | `db = SessionLocal()`                      |
| `main.py`    | `ToDo` (wrong case)                      | `Todo`                                     |
| `main.py`    | `todo.dict()` (deprecated in Pydantic v2)| `todo.model_dump()`                        |
| `main.py`    | `db.refresh()` (missing argument)        | `db.refresh(db_todo)`                      |
| `schemas.py` | `class config:` (lowercase)              | `class Config:` with `from_attributes = True` |
| `database.py`| Unnecessary semicolons, missing `autocommit=False` | Cleaned up                      |
