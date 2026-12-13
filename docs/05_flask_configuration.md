# Flask Configuration

A Flask application needs configuration values — a secret key for signing sessions, a database connection string, a flag to enable debug mode. This section covers how Flask manages configuration and how to keep sensitive values out of source code.

## `app.config`

Flask stores all configuration in `app.config`, a dictionary-like object on the application instance. Values are set by assigning keys directly:

```python
from flask import Flask

app = Flask(__name__)

app.config['SECRET_KEY'] = 'my-secret-key'
app.config['DEBUG'] = True
```

A few configuration keys have dedicated shortcuts. For example, `app.secret_key` is equivalent to `app.config['SECRET_KEY']`:

```python
app.secret_key = 'my-secret-key'
```

Configuration keys are conventionally written in uppercase. Flask's configuration loaders, such as `from_pyfile()` and `from_object()`, only import uppercase names.

### Common Configuration Keys

| Key | Purpose | Default |
|-----|---------|---------|
| `SECRET_KEY` | Signs session cookies and can support other security-related operations | `None` |
| `DEBUG` | Enables debug mode | `False` |
| `TESTING` | Enables testing behavior, including exception propagation by default | `False` |
| `SERVER_NAME` | Specifies the application hostname and optional port for URL generation and subdomain matching | `None` |
| `SESSION_COOKIE_NAME` | Specifies the session cookie name | `'session'` |

Extensions add their own keys. For example, Flask-SQLAlchemy uses `SQLALCHEMY_DATABASE_URI` and Flask-Session uses `SESSION_TYPE`.

## Why Not Hardcode Everything?

The examples above set configuration directly in the source code. This works for learning, but it has two problems in practice:

- **Security** — secrets are visible to anyone who can read the source code or version control history.
- **Inflexibility** — different environments (development, staging, production) need different values.

The rest of this section covers different ways to load configuration from outside the source code:

| Method                     | How it works |
|----------------------------|--------------|
| Environment variables      | Set values in the shell with `export`; read them in Python with `os.environ` |
| `.env` files               | Store application secrets in a file that is loaded into the environment automatically |
| `.flaskenv` files          | Store public Flask CLI settings (`FLASK_APP`, `FLASK_DEBUG`) in a version-controlled file |
| Python configuration files | Define settings in a `.py` file or class and load them with `from_pyfile()` or `from_object()` |



## Environment Variables

In a shell, you can create variables that only the current shell can see. When you **`export`** a variable, it becomes an **environment variable** — a copy is passed to every child process (subshells, scripts, applications) launched from that shell. This is how configuration reaches your Flask application: the shell sets an environment variable, and Flask reads it when it starts.

```bash
export SECRET_KEY='a-strong-random-value'
python3 app.py
```

Inside the application, read the variable with `os.environ.get()`:

```python
import os
from flask import Flask

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', 'dev-fallback-key')
```

If `SECRET_KEY` is set in the environment, Flask uses that value. If not, it falls back to `'dev-fallback-key'`. This keeps the real secret out of the source code while still allowing the application to start during development.

The examples in this series use hardcoded values for clarity. In any application beyond a tutorial, load secrets from the environment.



## `.env` Files

Typing `export` commands every time you open a terminal is tedious and error-prone. A `.env` file stores the variables in a file so they are loaded into the environment automatically.

Install the `python-dotenv` package:

```bash
pip install python-dotenv
```

Create a `.env` file in the project root:

```text
SECRET_KEY=a-strong-random-value
DATABASE_URL=sqlite:///app.db
```

When `python-dotenv` is installed, the Flask CLI (`flask run`) loads `.env` automatically before starting the application. The variables then become available through `os.environ`, just as if you had typed `export` for each one:

```python
import os
from flask import Flask

app = Flask(__name__)

app.secret_key = os.environ.get('SECRET_KEY')
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL')
```

No `export` commands needed — the values come from the `.env` file.

> Because the `.env` file often contains secrets like API keys and database passwords, it should **never** be committed to version control. Add `.env` to your `.gitignore` file so it stays on your machine only. A common practice is to maintain a `.env.example` file alongside it that lists the required variable names without real values. This example file **is** committed to version control so that other developers can see which variables they need to set up on their own machines.



## `.flaskenv`

Flask also supports a second dotenv file called `.flaskenv`. This file is specifically for **Flask CLI settings** — variables that control how `flask run` behaves, not application secrets.

A typical `.flaskenv`:

```text
FLASK_APP=app.py
FLASK_DEBUG=1
```

These variables tell the Flask CLI which file contains the application and whether to enable debug mode. They are not sensitive, so `.flaskenv` is safe to commit to version control. Like `.env`, it requires `python-dotenv` to be installed.

### `.flaskenv` vs `.env`

|                                   | `.flaskenv`                                     | `.env` |
|-----------------------------------|-------------------------------------------------|--------|
| **Purpose**                       | Flask CLI settings (`FLASK_APP`, `FLASK_DEBUG`) | Application secrets and configuration (`SECRET_KEY`, `DATABASE_URL`) |
| **Contains secrets?**             | No                                              | Yes |
| **Committed to version control?** | Yes                                             | No — add to `.gitignore` |
| **Typical contents**              | How to run the app                              | How to configure the app |

When both files exist, `.flaskenv` is loaded first, then `.env`. If the same variable appears in both files, the value in `.env` wins. Existing environment variables (set via `export`, Docker, systemd, etc.) take precedence over both files.

For example, if `.flaskenv` sets `FLASK_DEBUG=0` but `.env` sets `FLASK_DEBUG=1`, the application runs in debug mode. And if the shell already has `export FLASK_DEBUG=0`, that overrides both files.

<img src="../pics/order.png" alt="segment" width="300">



## Configuration from Python Files

For applications with many settings, Flask can load configuration from a Python file. Create a file called `config.py`:

```python
import os

SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-fallback-key')
SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL', 'sqlite:///app.db')
DEBUG = False
```

Load it with `from_pyfile`:

```python
app.config.from_pyfile('config.py')
```

### Configuration Classes

Configuration classes take this further by letting you define settings for different environments in one file:

```python
import os

class Config:
    TESTING = False
    DEBUG = False
    SECRET_KEY = os.environ.get('SECRET_KEY')

class DevelopmentConfig(Config):
    DEBUG = True
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-fallback-key')
    SQLALCHEMY_DATABASE_URI = 'sqlite:///app.db'

class ProductionConfig(Config):
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL')
```

`DevelopmentConfig` allows a fallback secret key for convenience. `ProductionConfig` does not — if `SECRET_KEY` is missing from the environment, it remains `None`, and the application should refuse to start.

> **Order matters.** Class attributes like `SECRET_KEY = os.environ.get('SECRET_KEY')` are evaluated the moment Python imports the module — not when Flask reads the config later. This means your environment variables (from `.env` or the shell) must already be loaded *before* you import the configuration class, otherwise those `os.environ.get(...)` calls will return `None`.

Load the appropriate class with `from_object`:

```python
import os
from flask import Flask

app = Flask(__name__)

config_class = os.environ.get('APP_CONFIG', 'config.DevelopmentConfig')
app.config.from_object(config_class)
```

In production, set the environment variable to select the production configuration:

```bash
export APP_CONFIG=config.ProductionConfig
```

## Additional Details

### Secret Key Security

The `os.environ.get('SECRET_KEY', 'dev-fallback-key')` pattern is acceptable during development. In production, if the environment variable is accidentally missing, Flask silently uses the publicly known fallback — meaning an attacker could forge signed session cookies.

For production, use `os.environ['SECRET_KEY']` (without a fallback) so that the application raises a `KeyError` and refuses to start if the variable is not set.

Generate a strong secret key with:

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

The key should remain consistent across application restarts and workers so that existing sessions remain valid.

### `from_prefixed_env()`

Instead of reading environment variables one at a time with `os.environ.get()`, Flask provides `from_prefixed_env()` to load all matching variables into `app.config` at once. By default, it looks for variables beginning with `FLASK_`, removes the prefix, and stores them:

```bash
export FLASK_SECRET_KEY='a-strong-random-value'
export FLASK_SQLALCHEMY_DATABASE_URI='sqlite:///app.db'
```

```python
app.config.from_prefixed_env()
```

`FLASK_SECRET_KEY` becomes `app.config['SECRET_KEY']`. Unlike `os.environ`, `from_prefixed_env()` attempts JSON decoding, so values like `true`, `123`, or `["a","b"]` are converted into Python booleans, integers, and lists rather than remaining strings.

### Dotenv Loading and Timing

Both the Flask CLI (`flask run`) and `app.run()` automatically load `.env` and `.flaskenv` when `python-dotenv` is installed. However, the Flask CLI loads these files **before** importing the application, whereas `app.run()` loads them **when the method is called**. If the application reads environment variables before calling `app.run()`, those values may not yet be available.

<img src="../pics/flask-environment.png" alt="segment" width="600">

To avoid this, explicitly call `load_dotenv()` at the top of your script:

```python
from dotenv import load_dotenv
load_dotenv()

import os
from flask import Flask

app = Flask(__name__)
app.secret_key = os.environ.get('SECRET_KEY', 'dev-fallback-key')
```

---

[← Previous: Jinja2 Templating](04_templates.md) | [Next: Flask Extensions →](06_flask_extensions.md)
