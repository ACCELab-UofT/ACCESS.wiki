
# ACCESS Stack

This document provides an overview of the software stack used in the project, detailing each component's role, integration points, syntax examples, and links to official documentation. 

## Main Stack

### Language: Python 3.11^
Python is a high-level, interpreted programming language with dynamic semantics, used as the primary language for our application.

#### Integration:
Python serves as the foundation of our application, with other components such as FastAPI, Uvicorn, and Pydantic being based on it.

#### Syntax Example:
```python
print("Hello, World!")
```

#### Documentation:
[Python Docs](https://docs.python.org/3/)

---

### Primary Framework: FastAPI
FastAPI is a modern, fast web framework for building APIs with Python 3.7+ based on standard Python type hints.

#### Integration:
FastAPI is used to define our RESTful API endpoints and integrates with Uvicorn for serving the application. It utilizes Pydantic for request and response validation.

#### Syntax Example:
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}
```

#### Documentation:
[FastAPI Docs](https://fastapi.tiangolo.com/)

---

### ASGI: Uvicorn
Uvicorn is an ASGI web server implementation for Python. It's a lightning-fast ASGI server that runs asynchronous Python web code.

#### Integration:
Uvicorn serves our FastAPI application and is capable of handling asynchronous requests, making our API scalable and efficient.

#### Syntax Example:
```bash
uvicorn main:app --reload
```

#### Documentation:
[Uvicorn Docs](https://www.uvicorn.org/)

---

### Database: PostgreSQL
PostgreSQL is a powerful, open-source object-relational database system that uses and extends the SQL language.

#### Integration:
PostgreSQL stores the data for our application and is accessed via Prisma as the ORM layer, which handles database operations in our code.

#### Syntax Example:
```sql
SELECT * FROM users WHERE id = 1;
```

#### Documentation:
[PostgreSQL Docs](https://www.postgresql.org/docs/)

---

### ORM: Prisma
Prisma is an open-source database toolkit. It replaces traditional ORMs and makes database access easy with an auto-generated query builder for TypeScript & Node.js.

#### Integration:
Prisma integrates with PostgreSQL to provide type-safe database access and migrations. It is used within the Python codebase to interact with the database.

#### Syntax Example:
```prisma
model User {
  id    Int     @id @default(autoincrement())
  name  String
  email String  @unique
}
```

#### Documentation:
[Prisma Docs](https://www.prisma.io/docs/)

---

### API Typing: Pydantic
Pydantic is a data validation and settings management using Python type annotations.

#### Integration:
Pydantic is used within FastAPI to define data models and validate API request and response payloads against these models.

#### Syntax Example:
```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    email: str
```

#### Documentation:
[Pydantic Docs](https://pydantic-docs.helpmanual.io/)

---

### Auth: FastAPI Security API Key Header
FastAPI Security is a set of utilities for securing APIs with FastAPI, including support for API key header authentication.

#### Integration:
It integrates directly into FastAPI routes to provide secure access to API endpoints, using API keys sent in request headers.

#### Syntax Example:
```python
from fastapi import Security, FastAPI
from fastapi.security.api_key import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-KEY")
app = FastAPI()

@app.get("/items/")
async def read_items(api_key: str = Security(api_key_header)):
    return {"item": "Foo"}
```

#### Documentation:
[FastAPI Security Docs](https://fastapi.tiangolo.com/advanced/security/api-key/)

---

## Production and Hosting

### Hosting: Railway
Railway is a platform for deploying, managing, and scaling applications quickly. It provides infrastructure for applications and supports services like PostgreSQL.

#### Integration:
Railway hosts both the FastAPI server and the PostgreSQL database, offering a seamless environment for running the application in production.

#### Documentation:
[Railway Docs](https://docs.railway.app/)

---

## Environment Management

### Environment Variables: Railway Environment + Railway CLI
Railway provides environment variable management as part of its hosting solution, which can be managed through the Railway CLI.

#### Integration:
Environment variables are used to securely store and manage sensitive information such as database credentials, API keys, and

 other configurations.

#### Documentation:
[Railway Environment Docs](https://docs.railway.app/develop/environment-variables)
[Railway CLI Docs](https://docs.railway.app/develop/cli)

### Package Management: Python Poetry
Poetry is a tool for dependency management and packaging in Python.

#### Integration:
Poetry is used to manage the project's dependencies and handle packaging, ensuring consistent environments for development, testing, and production.

#### Syntax Example:
```bash
poetry add fastapi
```

#### Documentation:
[Poetry Docs](https://python-poetry.org/docs/)

---

## Testing

### PyTest
PyTest is a framework that makes it easy to write simple tests, yet scales to support complex functional testing.

#### Integration:
PyTest integrates with our FastAPI application for writing and running unit tests to ensure code quality and reliability.

#### Syntax Example:
```python
def test_example():
    assert 1 + 1 == 2
```

#### Documentation:
[PyTest Docs](https://docs.pytest.org/en/stable/)

### Hypothesis
Hypothesis is a property-based testing framework for Python.

#### Integration:
It integrates with PyTest to provide a powerful and flexible approach to generating test cases for our code automatically.

#### Syntax Example:
```python
from hypothesis import given
import hypothesis.strategies as st

@given(st.integers())
def test_integers_are_commutative(x):
    assert x == x
```

#### Documentation:
[Hypothesis Docs](https://hypothesis.readthedocs.io/en/latest/)

### FastAPI Testing
FastAPI includes a test client that allows for sending test requests directly to the application and checking the responses.

#### Integration:
This integrates closely with FastAPI for end-to-end API testing and simulating API requests.

#### Syntax Example:
```python
from fastapi.testclient import TestClient

client = TestClient(app)

def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
```

#### Documentation:
[FastAPI TestClient Docs](https://fastapi.tiangolo.com/tutorial/testing/)

---

## Code Style and Checks

### CI/CD: Git Hooks + GitHub Actions
Git hooks and GitHub Actions are used for automating code style checks, tests, and deployment processes.

#### Integration:
They integrate with the Git repository and GitHub platform to run workflows on various triggers like push, pull requests, and releases.

#### Documentation:
[GitHub Actions Docs](https://docs.github.com/en/actions)

### Formatting: Ruff running black format rules
Ruff is a rapid type-checker and code formatter for Python, and when running with Black format rules, it ensures consistent code style.

#### Integration:
Ruff is integrated into the development workflow to automatically format code to meet our styling guidelines.

#### Syntax Example:
```bash
ruff src --apply --rules "black"
```

#### Documentation:
[Ruff Docs](https://ruff.io/)

### Linting: Ruff
Ruff is also used for linting to identify and fix maintainability, stylistic, and logical errors in Python code.

#### Integration:
It's integrated into the CI/CD pipeline and local development setups for continuous code quality checks.

#### Documentation:
[Ruff Docs](https://ruff.io/)

### Type-checking: Pyright
Pyright is a fast type checker meant for large Python source bases, which can be used to enforce type annotations and catch errors.

#### Integration:
Pyright is integrated into the development workflow to perform static type checking on the codebase.

#### Syntax Example:
```bash
pyright
```

#### Documentation:
[Pyright Docs](https://github.com/microsoft/pyright)
```

This Markdown README guide should be placed in your project repository to assist developers in understanding and working with the project's software stack effectively.