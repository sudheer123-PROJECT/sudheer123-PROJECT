<h1 align="center">Putti Sudheer</h1>
<p align="center"><strong>Python Backend Developer</strong> · MCA 2026 · Bengaluru, India</p>

I build REST APIs with **Python, FastAPI, and SQL**. My projects cover authentication, database migrations, and API testing. I’m open to entry-level backend roles in Bengaluru.

## Technical skills

- **Backend:** Python, FastAPI, REST APIs, Pydantic
- **Data:** SQL, MySQL, SQLite, SQLAlchemy, Alembic
- **Authentication and testing:** JWT, Argon2, pytest

## Featured work

### [StyleHub · E-commerce](https://github.com/sudheer123-PROJECT/e-commerce-)

Built a FastAPI and MySQL backend for a fashion storefront with inventory management, order tracking, and mock checkout. Customer and admin accounts use role-based access.

**Verification:** The [local release checklist](https://github.com/sudheer123-PROJECT/e-commerce-/blob/main/docs/RELEASE_CHECKLIST.md) records 155 passing backend, frontend, and browser tests. See the [API contract](https://github.com/sudheer123-PROJECT/e-commerce-/blob/main/docs/API_CONTRACT.md) for endpoints and request flows.

[![StyleHub storefront design preview](https://raw.githubusercontent.com/sudheer123-PROJECT/e-commerce-/main/docs/references/StyleHub%20E-Commerce%20UI%20Showcase.png)](https://github.com/sudheer123-PROJECT/e-commerce-)

### [Laptop Service Center](https://github.com/sudheer123-PROJECT/laptop-service-center)

Built a Windows-oriented app that helps repair staff find customer records, track repairs, and record laptop and charger handovers. It uses FastAPI, React, and Excel storage.

```mermaid
flowchart LR
    Intake[Record customer and device] --> Repair[Track repair]
    Repair --> Handover[Record device return]
    Intake --> Records[(Excel records)]
    Handover --> Records
```

### [JWT Authentication API](https://github.com/sudheer123-PROJECT/hashingpassword-jwt-techniques)

Built registration, login, and protected profile endpoints with FastAPI and SQLite. The demo uses Argon2 for password hashing and signed JWTs for access.
