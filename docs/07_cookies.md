# Cookies in Flask

Cookies are how the browser carries state across HTTP requests. The protocol details — `Set-Cookie`, `Cookie`, attributes like `HttpOnly`, `Secure`, `SameSite`, and the difference between session and persistent cookies — are covered in [HTTP Cookies](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/13-http-cookies.md). Configuring cookies at the server level (for example, with Nginx) is covered in [Nginx HTTP Cookies](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/27-nginx-http-cookies.md).

This topic covers how Flask sets and reads cookies at the application level.

## Setting and Reading Cookies

When Flask handles a request, it can attach a `Set-Cookie` header to the response. The browser stores the cookie automatically and sends it back on future requests. In the example below, visiting the home page sets a cookie that remembers the user's preferred theme. A second route reads that cookie back.

Save the following as `app.py`:

```python
from flask import Flask, make_response, request

app = Flask(__name__)


@app.route("/")
def index():
    resp = make_response("<h1>Welcome</h1><p>Your theme cookie has been set.</p>")

    resp.set_cookie(
        "theme",
        "dark",
        httponly=True,
        secure=False,         # True in production (HTTPS)
        samesite="Strict",
        max_age=3600          # 1 hour — persistent cookie
    )

    return resp


@app.route("/profile")
def profile():
    theme = request.cookies.get("theme", "light")
    return f"<h1>Profile</h1><p>Current theme: {theme}</p>"


if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)
```

When the user visits `/`, Flask builds the HTML response and attaches a `theme=dark` cookie to it. The user does not see this happen — the browser stores it silently. When the user later visits `/profile`, the browser automatically includes the cookie, and Flask reads it with `request.cookies.get()`.

A few things to note:

- `make_response` creates a response object that you can modify before sending it back to the browser.
- `set_cookie` adds a `Set-Cookie` header to that response. The browser stores the cookie when it receives the response.
- `request.cookies` is a dictionary of all cookies the browser sent with the current request. Use `.get()` to read a specific one.

The parameters passed to `set_cookie` map directly to the cookie attributes the browser enforces:

| Parameter | What the browser does |
|-----------|----------------------|
| `httponly=True` | Blocks JavaScript from reading the cookie — only the server can access it |
| `secure=True` | Sends the cookie only over HTTPS, never plain HTTP |
| `samesite="Strict"` | Does not send the cookie on requests that come from a different site |
| `max_age=3600` | **Persistent cookie** — keeps the cookie for 3600 seconds (1 hour), even if the browser is closed and reopened |
| *(omit `max_age`)* | **Session cookie** — deleted when the browser closes |

> For local development on `http://localhost`, set `secure=False`. In production over HTTPS, always set `secure=True`.

## Testing with curl

Start the application:

```bash
python3 app.py
```

Request the home page:

```bash
curl -v http://localhost:5000/
```

The response includes the `Set-Cookie` header:

```text
< Set-Cookie: theme=dark; Expires=...; Max-Age=3600; HttpOnly; Path=/; SameSite=Strict
```

curl displays the header but does not store cookies automatically. To persist and resend cookies, use a cookie jar:

```bash
curl -c cookies.txt http://localhost:5000/
curl -b cookies.txt http://localhost:5000/profile
```

The `-c` flag saves cookies to a file. The `-b` flag sends them back on the next request.

## Testing in the Browser

A browser handles cookie storage, expiration, and deletion automatically — no extra flags are needed.

Open `http://localhost:5000/`. The browser stores the `theme` cookie silently. Navigate to `/profile` — the browser sends the cookie along, and Flask reads it back.

## Client-Side Access with JavaScript

Browsers also expose cookies to JavaScript through `document.cookie`, but only when the cookie is **not** marked `HttpOnly`:

```javascript
document.cookie = "theme=dark; path=/";
```

This is used for non-sensitive data such as UI preferences or analytics identifiers. Session identifiers and credentials should always be set by the server with `HttpOnly` so that page scripts cannot read them.

---

[← Previous: Flask Extensions](06_flask_extensions.md) | [Next: Sessions →](08_sessions.md)
