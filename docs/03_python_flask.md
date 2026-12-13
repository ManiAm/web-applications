# Python Flask

Flask is a lightweight web framework for Python that provides URL routing, request handling, and templating out of the box while keeping the core minimal. This section covers the basics of creating and running a Flask application.

Install Flask:

```bash
pip install flask
```

## A Simple Application

Create a file called `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return """
    <!DOCTYPE html>
    <html>
    <head>
        <title>Simple Flask Web App</title>
    </head>
    <body>
        <h1>Welcome to My Flask Web Application</h1>
        <p>This is a basic web page served by Flask.</p>
    </body>
    </html>
    """

if __name__ == '__main__':
    app.run()
```

Here is what each part does:

- **`Flask(__name__)`** creates the application instance. The `__name__` argument tells Flask the name of the current module, which it uses to locate resources such as templates and static files.

- **`@app.route('/')`** is a **decorator** — a function that modifies the behavior of the function defined below it. This decorator maps the URL path `/` to the `home()` function. When a user visits the root URL, Flask calls `home()` and returns its result as the HTTP response.

- **`if __name__ == '__main__'`** ensures that `app.run()` is called only when the script is executed directly, not when it is imported as a module by another file.

- **`app.run()`** starts Flask's built-in development server.

In this example, the `home()` function returns an HTML string. Flask converts the returned string into an HTTP response with a `200 OK` status and a `Content-Type: text/html` header. The browser then renders the HTML.

Run the application:

```bash
python3 app.py
```

When the server starts, Flask displays a warning:

```text
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
```

This is expected. The built-in server is meant for local development and testing. Production deployment with a WSGI server like Gunicorn is covered in [Deployment](02_deployment.md).

Open `http://127.0.0.1:5000/` in a browser to see the rendered HTML page.

## Host and Port

The `app.run()` function accepts `host` and `port` parameters that control how the development server is accessible.

### Port

The `port` parameter specifies which TCP port the server listens on. The default is `5000`. On Unix-like systems, ports below 1024 typically require elevated privileges. For local development, use an unprivileged port such as 5000 or 8080.

```python
app.run(port=8080)
```

### Host

The `host` parameter defines which network interfaces the server listens on.

| Value | Behavior |
|---|---|
| Not specified | Defaults to `127.0.0.1` — only the local machine can access the server. |
| `'127.0.0.1'` | Listens on the IPv4 loopback address. |
| `'localhost'` | Binds to a loopback address. The exact behavior depends on hostname resolution and may involve IPv6 (`::1`). |
| `'0.0.0.0'` | Listens on all local IPv4 addresses, allowing remote access if routing and firewall rules permit. |
| `'::'` | Listens on all local IPv6 addresses. IPv4 support depends on the system's dual-stack configuration. |
| `'::1'` | Listens on the IPv6 loopback address. |
| `'192.168.1.10'` | Binds to a specific local IPv4 address. |

<img src="../pics/flask-host.png" alt="segment" width="600">

Note that `0.0.0.0` is a listening address, not a destination address — remote clients connect using the server's actual IP address.

```python
app.run(host='0.0.0.0', port=8080)
```

## Debug Mode

The development server supports a **debug mode** that enables two features useful during development:

- **Automatic reloading** — the server restarts automatically whenever a source file is modified, so changes take effect without manually stopping and restarting the application.

- **Interactive debugger** — when an unhandled exception occurs, Flask displays a detailed error page with a full traceback. The debugger also provides an interactive console that can execute Python code at each frame in the traceback.

Debug mode is off by default. To enable it, pass `debug=True` to `app.run()`:

```python
if __name__ == '__main__':
    app.run(debug=True)
```

The interactive debugger can execute arbitrary Python code on the server. Never enable debug mode in a production deployment or expose it to untrusted users.

## Routes

A **route** maps a URL path and one or more HTTP methods to a Python function, called a **view function**. Routes are commonly defined using the `@app.route()` decorator. When a matching request arrives, Flask calls the corresponding view function and converts its return value into an HTTP response.

By default, `@app.route()` matches `GET` requests (and automatically handles `HEAD` and `OPTIONS`).

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to the Homepage!"

@app.route('/about')
def about():
    return "This is the About page."

if __name__ == '__main__':
    app.run()
```

Visit:

- `http://127.0.0.1:5000/` — calls `home()`
- `http://127.0.0.1:5000/about` — calls `about()`

## Error Handling

Flask provides built-in support for returning HTTP errors and defining custom error pages.

### Returning Errors

The `abort()` function raises an HTTP exception, stopping normal execution of the current view function. Flask catches the exception and generates the corresponding HTTP error response:

```python
from flask import Flask, abort

app = Flask(__name__)

@app.route('/secret')
def secret():
    abort(403)  # Raises HTTP 403 Forbidden

if __name__ == '__main__':
    app.run()
```

Visiting `http://127.0.0.1:5000/secret` returns a `403 Forbidden` response.

You can include a custom message:

```python
abort(403, description="You are not authorized to access this page.")
```

### Custom Error Pages

Use the `@app.errorhandler()` decorator to define custom responses for specific HTTP error codes:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to the Homepage!"

@app.errorhandler(404)
def page_not_found(error):
    return "Oops! This page does not exist.", 404

if __name__ == '__main__':
    app.run()
```

Visiting a non-existent URL (for example, `/nonexistent`) returns a `404 Not Found` response with the message:

```text
Oops! This page does not exist.
```

The `error` parameter passed to the handler contains details about the error, including any custom description set via `abort()`. The second value in the return tuple (`404`) sets the HTTP status code on the response — without it, Flask would return status `200 OK` even though the page was not found.

## Flask CLI

In addition to `app.run()`, Flask provides a command-line interface (CLI) for starting the development server:

```bash
flask --app app run
```

The `--app` option identifies the Python module containing the Flask application. If the application is defined in a file named `app.py` with an instance named `app`, Flask can discover it automatically:

```bash
flask run
```

By default, the server listens on `127.0.0.1:5000`. Use `--host` and `--port` to change these values:

```bash
flask --app app run --host=0.0.0.0 --port=8080
```

Debug mode, described earlier in this section, can also be enabled from the CLI with `--debug`:

```bash
flask --app app run --debug
```

Both `app.run()` and `flask run` start the same Werkzeug development server. However, the Flask CLI is the recommended approach because it provides convenient command-line configuration, application discovery, and more robust error handling during automatic reloading.

Throughout this series, examples use `app.run()` for simplicity, allowing each example to be executed directly as a Python script.

## Threaded Mode

By default, Flask's development server handles requests in **threaded mode** — each incoming request runs in its own thread. This allows multiple clients to be served concurrently.

```python
from flask import Flask
import time

app = Flask(__name__)

@app.route("/")
def home():
    time.sleep(30)  # Simulates a slow response
    return "Hello, World!"

if __name__ == "__main__":
    app.run(threaded=True)
```

With `threaded=True` (the default), multiple users can access `/` at the same time without waiting for earlier requests to finish. With `threaded=False`, each request blocks until the previous one completes.

<img src="../pics/flask-thread.png" alt="segment" width="600">

You can verify this with concurrent requests using `curl`:

```bash
time (
    curl -s http://127.0.0.1:5000/ &
    curl -s http://127.0.0.1:5000/ &
    curl -s http://127.0.0.1:5000/ &
    wait
)
```

| Configuration | Expected total time |
|---|---|
| `threaded=True` (default) | ~30 seconds |
| `threaded=False` | ~90 seconds |

Threading is particularly effective for I/O-bound operations — network calls, database queries, and `time.sleep()`. For CPU-bound work, Python's Global Interpreter Lock (GIL) limits true parallel execution within a single process.

> When deploying with a production WSGI server like Gunicorn, `app.run()` is not called. Gunicorn imports the Flask application and manages concurrency through its own worker model, independently of Flask's development server settings.

---

[← Previous: Deployment](02_deployment.md) | [Next: Jinja2 Templating →](04_templates.md)
