# Flask-Migrate

[Database Integration](09_database.md) introduced Flask-SQLAlchemy for defining models and querying a database. But what happens when you need to change the database after it already has data — adding a column, renaming a table, or changing a data type?

Dropping and recreating the database works during development, but in production that destroys all existing data. **Database migrations** solve this by applying incremental, version-controlled changes to the schema — existing data is generally preserved, although destructive operations like dropping a column or table will still lose the data in those structures.

Flask-Migrate is an extension that integrates **Alembic** (SQLAlchemy's migration tool) with Flask. It adds a `flask db` command that lets you generate, review, and apply migrations.

## Installation

```bash
pip install Flask-Migrate
```

## Setup

Flask-Migrate wraps around Flask-SQLAlchemy. Add it after the database is configured:

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///app.db'

db = SQLAlchemy(app)
migrate = Migrate(app, db)
```

## Defining a Model

Start with a simple model:

```python
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
```

## Initializing Migrations

Run this once to create a `migrations/` directory in your project:

```bash
flask db init
```

This creates the folder structure Alembic uses to store migration scripts:

```text
project/
├── app.py
├── migrations/
│   ├── alembic.ini
│   ├── env.py
│   ├── versions/
│   └── ...
└── ...
```

## Creating a Migration

After defining or changing a model, generate a migration script:

```bash
flask db migrate -m "create user table"
```

Alembic compares the current models in your code to the current state of the database and generates a Python script in `migrations/versions/` that describes the difference. The `-m` flag adds a human-readable message.

Always **review the generated script** before applying it. Alembic detects most changes automatically, but it cannot infer intent behind every change. In particular, renaming a column or table is detected as a drop followed by an add — which loses the data in that column unless you manually edit the script to use a rename operation instead.

For the `create user table` migration above, the generated script in `migrations/versions/` looks something like this (metadata omitted):

```python
from alembic import op
import sqlalchemy as sa

def upgrade():
    op.create_table('user',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('username', sa.String(80), nullable=False),
        sa.Column('email', sa.String(120), nullable=False),
        sa.UniqueConstraint('username'),
        sa.UniqueConstraint('email')
    )

def downgrade():
    op.drop_table('user')
```

Each script has an `upgrade()` function that applies the change and a `downgrade()` function that reverses it. At this point, `flask db migrate` has only generated the script — the database has not been touched yet.

## Applying a Migration

```bash
flask db upgrade
```

This runs the migration script's `upgrade()` function and updates the database schema. Existing data in other tables is not affected.

## The Typical Workflow

1. **Change your model** — add a column, create a new table, change a type.
2. **Generate a migration** — `flask db migrate -m "describe the change"`.
3. **Review the script** — check the generated file in `migrations/versions/`.
4. **Apply it** — `flask db upgrade`.

For example, adding an `age` column to the `User` model:

```python
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    age = db.Column(db.Integer)  # new column
```

```bash
flask db migrate -m "add age column to user"
flask db upgrade
```

The existing rows get the new `age` column with a `NULL` value. No data is lost.

## Rolling Back

If a migration causes a problem, you can revert the schema change:

```bash
flask db downgrade
```

This runs the most recent migration's `downgrade()` function to reverse the schema change. However, downgrading does not restore data that was lost during the upgrade. For example, if the upgrade dropped a column, the downgrade recreates it — but the original values are gone. A migration is not a database backup.

## Common Commands

| Command | What it does |
|---------|-------------|
| `flask db init` | Create the migrations directory (once) |
| `flask db migrate -m "msg"` | Generate a new migration script |
| `flask db upgrade` | Apply pending migrations |
| `flask db downgrade` | Revert the most recent migration |
| `flask db history` | Show migration history |
| `flask db current` | Show the current migration version |

## Why Not Just Drop and Recreate?

| Feature | `db.create_all()` | Flask-Migrate |
|---------|-------------------|---------------|
| Create new tables | Yes | Yes |
| Modify existing tables | No | Yes |
| Add or remove columns | No | Yes |
| Schema version history | No | Yes |
| Schema rollback | No | Yes, via `downgrade()` |

`db.create_all()` creates tables that do not exist yet, but it never modifies or drops existing tables — it simply ignores them. To start over with `db.create_all()`, you would need to call `db.drop_all()` first, which destroys all tables and their data. Flask-Migrate avoids that by applying targeted changes.

For learning and prototyping, `db.create_all()` is fine. For any application that stores real data, Flask-Migrate is strongly recommended.

> **Tip:** Commit the entire `migrations/` directory to version control. Migration scripts are generated and reviewed during development, then applied in production with `flask db upgrade` — you do not run `flask db migrate` in production.

The diagram below shows how these two environments connect. The dashed arrow is the deployment step — the committed migration scripts travel from development to production, where they are applied against the live database.

<img src="../pics/migration-flow.png" alt="migration workflow" width="600">

---

[← Previous: Database Integration](09_database.md) | [Next: Flask-Login →](11_flask_login.md)
