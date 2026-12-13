# SQL Injection

## Overview

Web applications often need to look up, insert, or update data in a database. They do this by sending SQL statements — commands that tell the database what to do. SQL injection happens when an attacker's input becomes part of that command, changing what the database does.

Depending on the query, database engine, and the database account's permissions, an attacker can:

- Read data they should not have access to — including data from other tables.
- Modify or delete records.
- Bypass authentication — for example, logging in without a valid password.
- Execute administrative operations on the database.

The core problem is mixing untrusted data with SQL command text. Untrusted data does not only mean user input from a form. It can come from URL parameters, HTTP headers, cookies, uploaded files, external APIs, or even values previously stored in the database. Storing a value in a database does not make it safe to insert into a SQL statement.

## How SQL Injection Works

Consider a login form that checks a username and password against the database. The application builds the query like this:

```python
# Unsafe: user input is concatenated into the SQL text.
query = f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
```

If a user submits `alice` and `secret123`, the resulting SQL is:

```sql
SELECT * FROM users WHERE username = 'alice' AND password = 'secret123'
```

That query works as intended. But if the attacker submits `' OR '1'='1` as the password, the query becomes:

```sql
SELECT * FROM users WHERE username = 'alice' AND password = '' OR '1'='1'
```

The condition `'1'='1'` is always true, so the query returns all rows in the `users` table. If the application treats any returned row as proof of successful authentication, the attacker logs in without a valid password. The single quote in the input closed the password string early, and the rest was interpreted as SQL code.

> **Note:** This example uses plaintext passwords only to illustrate SQL injection. A real application should retrieve the user's password hash using a parameterized query and verify the submitted password with a hashing library such as [bcrypt](12_flask_bcrypt.md).

## Defense: Parameterized Queries

The primary defense against SQL injection is to never build a SQL statement by concatenating data into the query text. Instead, the application defines the SQL structure with placeholders and passes each value separately through the database API. The database treats those values strictly as data — they cannot close a quote, add a clause, or change the query in any way.

This is the vulnerable shape — the name is part of the statement text:

```python
# Unsafe: user input is concatenated into the SQL text.
query = f"SELECT * FROM users WHERE name = '{name}'"
db.execute(query)
```

This is the same lookup with the value kept outside the statement:

```python
# Safe: the placeholder is part of the statement. The name is a bound parameter.
db.execute("SELECT * FROM users WHERE name = ?", (name,))
```

<img src="../pics/sql-injection-defence.png" alt="segment" width="600">

Placeholders belong in every statement that includes dynamic data — `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. The `?` placeholder is used by SQLite. Other database drivers may use `%s` (MySQL, PostgreSQL with psycopg2), `:name` (Oracle), or `$1` (PostgreSQL with asyncpg). The principle is the same regardless of syntax.

> **Note:** Some database drivers implement parameterization on the client side rather than sending the query and values separately over the wire. The essential guarantee is the logical separation — the driver ensures the values cannot alter the SQL structure, regardless of how they are transmitted.

### Flask Example

The following Flask application stores comments in SQLite. Both the insert and the lookup use `?` placeholders — that is the SQL injection defense. The length check before storing is input validation — it enforces an application rule but is not what makes the queries safe.

```python
import sqlite3
from flask import Flask, request, g

app = Flask(__name__)
DATABASE = "comments.db"


def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(DATABASE)
    return g.db


@app.teardown_appcontext
def close_db(exception):
    db = g.pop("db", None)
    if db is not None:
        db.close()


@app.route("/comments", methods=["POST"])
def add_comment():
    author = request.form.get("author", "")
    body = request.form.get("body", "")

    # Validation: reject input that does not meet the application's rules.
    if not author.strip() or not body.strip() or len(author) > 40 or len(body) > 500:
        return "Author and comment are required, within the size limits.", 400

    db = get_db()
    db.execute(
        "INSERT INTO comments (author, body) VALUES (?, ?)",
        (author, body),
    )
    db.commit()
    return "Saved", 201


@app.route("/comments/<author>")
def list_comments(author):
    db = get_db()
    rows = db.execute(
        "SELECT body FROM comments WHERE author = ?",
        (author,),
    ).fetchall()
    return {"comments": [row[0] for row in rows]}


if __name__ == "__main__":
    app.run(debug=False)
```

Create the table once before the first request:

```bash
sqlite3 comments.db "CREATE TABLE comments (author TEXT, body TEXT);"
```

```bash
python3 app.py
```

ORM query APIs (SQLAlchemy, Django's ORM, and similar) bind parameters the same way, as long as you do not drop to a raw statement and format it yourself. If a library offers a "text" or "raw" query helper, placeholders still apply. An ORM does not automatically make every database operation safe — dynamic SQL constructed inside raw queries or stored procedures must also use parameterized placeholders.

> **Note:** This example uses a file-based SQLite database for demonstration. A production application would choose a database engine appropriate for its requirements and add authentication, authorization, and [CSRF protection](18_csrf.md).

## Other Defenses

Parameterized queries are the primary defense. The measures below address cases that placeholders cannot cover, or limit the damage if a vulnerability exists.

### Allow-List for Identifiers

Placeholders protect data values, but they cannot be used for SQL identifiers — table names, column names, or keywords like `ASC` and `DESC`. These are part of the query structure, not data.

If the application lets the user choose a sort column, map the user's choice to an application-controlled value:

```python
ALLOWED_SORT = {
    "name": "name",
    "price": "price",
    "created": "created",
}

sort = request.args.get("sort", "name")
if sort not in ALLOWED_SORT:
    return "Invalid sort column.", 400

column = ALLOWED_SORT[sort]

# Safe: column is always an application-defined value, never raw user input.
db.execute(f"SELECT * FROM products ORDER BY {column}")
```

The user's input selects one of the predefined keys. Only the corresponding application-controlled value is placed in the query — the raw input never reaches the SQL text.

### Validate Input

Validation checks that a value meets the application's rules and rejects it when it does not. The value is not rewritten:

- **Type** — an amount is an integer, not an arbitrary string.
- **Range** — the integer is between 1 and the account balance.
- **Format** — a date matches `YYYY-MM-DD`, a product code matches a fixed pattern.

Validation is useful, but it is not an SQL injection defense on its own. For example, the name `O'Connor` is a perfectly valid name, but the apostrophe breaks an unparameterized query. Parameterized queries handle it correctly without modifying the name.

### Avoid Manual Escaping

The traditional approach of escaping special characters — replacing `'` with `''`, for example — is fragile and not recommended. Databases do not all use the same escaping rules, the character encoding of the connection matters, and a value escaped for one SQL context (a string literal) may not be safe in another (an identifier or a numeric position). Parameterized queries eliminate this entire class of error.

### Enforce Least Privilege

The database account used by a web application should have only the permissions necessary for its intended operations. For example, an application that only displays product information should not have permission to modify user accounts or delete tables.

Least privilege does not prevent SQL injection, but it limits the damage an attacker can cause if a vulnerability exists. For SQLite, access control depends on operating system file permissions rather than database-level user accounts.

---

[← Previous: Cross-Site Scripting](15_xss.md) | [Next: Session Attacks →](17_session_attacks.md)
