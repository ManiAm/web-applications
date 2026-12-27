# Database Integration

The earlier topics in this series used in-memory data structures — dictionaries for user stores, variables for session data. Those disappear when the server restarts. You could write data to flat files, but files become slow and unwieldy as the amount of data and the number of concurrent readers and writers grow. A **database** is a system designed specifically for persistent, structured, queryable storage.

> This series uses **relational databases**, which organize data into tables with rows and columns and use **SQL** (Structured Query Language) for queries. Relational database concepts — tables, schemas, SQL syntax, indexes, and transactions — are covered in a [separate project](https://github.com/ManiAm/relational-databases).

Real web applications store everything that matters — user accounts, posts, settings — in a database. This topic introduces database access in Flask using **SQLite** (a lightweight relational database) and **Flask-SQLAlchemy** (an ORM that maps Python classes to database tables).

## SQLite

SQLite is a lightweight relational database that stores everything in a single file. It requires no separate server process. For small to medium applications and for learning, SQLite is the simplest starting point.

<img src="../pics/sqlite.png" alt="SQLite architecture" width="800">

Python's standard library includes the `sqlite3` module, so you can create a database and define a table with no extra installation:

```python
import sqlite3

conn = sqlite3.connect('app.db')
cursor = conn.cursor()

cursor.execute('''
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT NOT NULL UNIQUE,
        password TEXT NOT NULL
    )
''')

conn.commit()
conn.close()
```

`sqlite3.connect('app.db')` opens (or creates) a database file called `app.db`. The `CREATE TABLE` statement defines a `users` table with an auto-incrementing `id`, a unique `username`, and a `password` column. `conn.commit()` saves the change, and `conn.close()` releases the connection.

The resulting table looks like this:

| id | username | password |
|----|----------|----------|
| 1  | alice    | hashed_password_here |
| 2  | bob      | hashed_password_here |
| 3  | charlie  | hashed_password_here |

## Raw Queries in Flask

A Flask route can query the database directly using Python's `sqlite3` module:

```python
import sqlite3
from flask import Flask, request

app = Flask(__name__)

def get_db():
    conn = sqlite3.connect('app.db')
    conn.row_factory = sqlite3.Row
    return conn

@app.route('/user/<username>')
def get_user(username):
    db = get_db()
    try:
        user = db.execute(
            'SELECT * FROM users WHERE username = ?', (username,)
        ).fetchone()
    finally:
        db.close()

    if user is None:
        return 'User not found', 404
    return f'User: {user["username"]}'
```

Notice the `?` in the query. This is a **placeholder** — it marks where a value will go. The actual value is passed as a separate argument, so the database always treats it as data, never as part of the SQL command. This technique is called a **parameterized query**, and it prevents **SQL injection** — an attack where malicious input alters the query itself. The [SQL Injection](16_sql_injection.md) topic covers this in detail, and the [Parameterized Queries](https://github.com/ManiAm/relational-databases/blob/master/docs/26_python_database_access.md#parameterized-queries) chapter in the relational databases series explains the concept in depth, including how placeholder syntax varies across database drivers.

## Flask-SQLAlchemy

Writing raw SQL works, but as an application grows it becomes tedious. Every query is a hand-written string, and the results come back as generic rows — not Python objects you can work with naturally.

An **ORM** (Object-Relational Mapper) sits between your Python code and the database. You define a Python class for each table, and the ORM handles the translation:

| You write (Python)                               | The ORM generates (SQL) |
|--------------------------------------------------|-------------------------|
| `User.query.filter_by(username='alice').first()` | `SELECT * FROM users WHERE username = 'alice' LIMIT 1` |
| `db.session.add(user)`                           | `INSERT INTO users ...` |
| `db.session.delete(user)`                        | `DELETE FROM users WHERE ...` |

Instead of thinking in SQL strings, you work with Python objects — the ORM converts between the two worlds for you.

**Flask-SQLAlchemy** integrates SQLAlchemy, Python's most widely used ORM, with Flask.

<img src="../pics/SQLAlchemy.png" alt="SQLAlchemy ORM layer" width="600">

Install it:

```bash
pip install flask-sqlalchemy
```

### Defining a Model

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///app.db'
db = SQLAlchemy(app)

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    password = db.Column(db.String(120), nullable=False)

with app.app_context():
    db.create_all()
```

`SQLALCHEMY_DATABASE_URI` tells Flask-SQLAlchemy where the database lives. `db.create_all()` creates any tables that do not already exist, but it will not modify a table that is already in the database — if you add a column to the model later, `db.create_all()` will not add it. Managing changes to an existing schema requires database migrations, covered in the next topic ([Flask-Migrate](10_flask_migrate.md)).

> **Note:** The raw `sqlite3` examples and the Flask-SQLAlchemy examples above are independent. They use different connection methods and may create the database file in different locations — `sqlite3.connect('app.db')` resolves relative to the current working directory, while Flask-SQLAlchemy resolves a relative `sqlite:///` URI from the application's instance folder. The default table name also differs: the raw SQL creates `users`, while `User(db.Model)` produces a table called `user` (lowercase, no plural). To set an explicit table name, add `__tablename__ = 'users'` inside the model class.

### CRUD Operations

> **Terminology:** `db.session` here is a *SQLAlchemy session* — it tracks pending database operations and commits them as a transaction. It has nothing to do with Flask's `session` object from the [previous topic](08_sessions.md), which stores per-user state in a cookie. Same word, completely different concept.

**Create** — add a new user:

```python
new_user = User(username='alice', password='hashed_password_here')
db.session.add(new_user)
db.session.commit()
```

**Read** — query users:

```python
user = User.query.filter_by(username='alice').first()
all_users = User.query.all()
```

**Update** — change a field:

```python
user = User.query.filter_by(username='alice').first()
if user is not None:
    user.password = 'new_hashed_password'
    db.session.commit()
```

**Delete** — remove a user:

```python
user = User.query.filter_by(username='alice').first()
if user is not None:
    db.session.delete(user)
    db.session.commit()
```

### Using the ORM in a Route

```python
@app.route('/user/<username>')
def get_user(username):
    user = User.query.filter_by(username=username).first()
    if user is None:
        return 'User not found', 404
    return f'User: {user.username}'
```

SQLAlchemy automatically uses parameterized queries for values supplied through its standard query interface, protecting those queries against SQL injection. However, SQL injection is still possible if you bypass the ORM and build raw SQL strings by concatenating user input. The [SQL Injection](16_sql_injection.md) topic covers this in detail.

---

[← Previous: Sessions](08_sessions.md) | [Next: Flask-Migrate →](10_flask_migrate.md)
