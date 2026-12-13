# Sessions

HTTP is a **stateless** protocol — the server treats every request as a completely independent conversation. When a user logs in on one page and then visits another page, the server has no built-in way to know these two requests came from the same person. But web applications need to remember things about their users: who is logged in, what is in a shopping cart, which language they prefer.

<img src="../pics/session-example.png" alt="segment" width="500">

A **session** solves this problem. It is a collection of application state associated with a particular client across multiple HTTP requests. Conceptually, you can think of a session as a Python dictionary that follows a user around:

```python
{
    "user_id": 42,
    "username": "Alice",
    "cart": ["laptop", "mouse"],
    "theme": "dark"
}
```

You want this dictionary to remain available as the user navigates between pages. The question is: how do you make that work when every HTTP request starts from scratch?

## Cookies Already Seem to Cover This

In the [previous topic](07_cookies.md), you learned that cookies let the browser carry data back to the server on every matching request. So a natural thought is:

> "Can't I just store what I need in a cookie? The browser sends it back automatically — problem solved!"

And for many cases, that works. For example, remembering a user's preferred theme:

```python
response.set_cookie("theme", "dark")
```

On the next request, the server reads `theme=dark` from the cookie, and the user sees their preferred theme. If the user changes it from `dark` to `light` using developer tools, that is fine — no security concern. **For non-sensitive data, plain cookies are the right tool.**

You could even try this for login tracking:

```http
Set-Cookie: user-id=42
```

The browser now sends `user-id=42` on every request, and the server uses it to identify the user. It seems to work — so why do we need anything more?

<img src="../pics/session-cookie-example.png" alt="segment" width="500">

For sensitive data like user identity, plain cookies have a critical problem: **the user can change them**.

Cookies are stored on the user's computer. If you set `user-id=42` after login, the user can open developer tools, change it to `user-id=1` (maybe the admin account), and impersonate someone else. The server has no way to tell the difference — it trusts whatever the cookie says.

The cookie mechanism itself is fine — it reliably carries data back and forth. The problem is that **the server trusts information that the client can manipulate**. What if the server could detect when someone has tampered with a cookie? That is exactly what a client-side session does.

## Client-Side Sessions

Flask uses client-side sessions by default. It stores the session data **inside a cookie on the browser** — the same cookie mechanism you already know — but **signs** the cookie using the application's `SECRET_KEY` to prevent tampering.

### How It Works

When you write `session["username"] = "Alice"`, Flask:

1. Serializes the session dictionary into JSON.
2. Encodes the data in Base64.
3. Cryptographically **signs** it using your `SECRET_KEY`.
4. Stores the result in a cookie called `session`.

On subsequent requests, the browser sends this cookie back. Flask:

1. Reads the cookie.
2. Recalculates the signature and compares it to the one in the cookie.
3. If they match, reconstructs the session dictionary — your data is available again.
4. If they do not match (someone tampered with the data), Flask throws out the session and starts fresh.

The browser does not know the server's secret key, so it cannot produce a valid signature for modified data. This is how client-side sessions solve the tampering problem.

<img src="../pics/client-session.png" alt="segment" width="500">

> Signing is not encryption. The user can still **read** the session contents (the data is only Base64-encoded, not hidden) — they just cannot **modify** them and produce a valid signature without the secret key.

### Try It: A Visitor Counter

Let's start with the simplest possible session example — a page visit counter. To use sessions in Flask, you need two things:

1. **Import `session`** from Flask — this gives you a dictionary-like object to read and write session data.
2. **Set `app.secret_key`** — Flask uses this key to sign the cookie. Without it, Flask raises an error.

Save the following as `counter.py`:

```python
from flask import Flask, session

app = Flask(__name__)
app.secret_key = "super-secret-key"  # Required for signing session cookies


@app.route("/")
def home():
    session["visits"] = session.get("visits", 0) + 1
    return f"You have visited this page {session['visits']} times."


@app.route("/reset")
def reset():
    session.clear()
    return "Session cleared. <a href='/'>Go back</a>"


if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)
```

Start the application:

```bash
python3 counter.py
```

Open `http://localhost:5000` and refresh the page several times. The counter increases because Flask stores it in the session cookie and reads it back on each request.

Try opening the same URL in an incognito window — it starts at 1 because incognito windows have a separate cookie store.

The session data lives entirely in the cookie — nothing else is needed.

### Try It: Client-Side Sessions with User Input

Now let's build a slightly more interactive example. Save the following as `client_side.py`:

```python
from flask import Flask, session, redirect, url_for, request, render_template_string

app = Flask(__name__)
app.secret_key = "super-secret-key"


@app.route("/")
def index():
    username = session.get("username", "Guest")
    return render_template_string("""
        <h1>Hello, {{ username }}!</h1>
        <p><a href="{{ url_for('set_user') }}">Set username</a></p>
        <p><a href="{{ url_for('clear_user') }}">Clear session</a></p>
    """, username=username)


@app.route("/set", methods=["GET", "POST"])
def set_user():
    if request.method == "POST":
        session["username"] = request.form["username"]
        return redirect(url_for("index"))

    return """
        <form method="POST">
            <input name="username" placeholder="Enter username">
            <button type="submit">Save</button>
        </form>
    """


@app.route("/clear")
def clear_user():
    session.clear()
    return redirect(url_for("index"))


if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)
```

Start the application:

```bash
python3 client_side.py
```

Open `http://localhost:5000` in your browser.

### What Happens Step by Step

1. **First visit** — You go to `/`. Flask looks for `"username"` in the session. The session is empty, so it falls back to `"Guest"` and shows "Hello, Guest!".

2. **Set a username** — Click "Set username". A form appears. Type a name like `mani` and click Save.

3. **Behind the scenes** — The browser sends a POST request to `/set`. Flask:
   - Stores the submitted username in `session["username"]`.
   - Redirects you back to `/`.
   - Because the session changed, sends a `Set-Cookie` header — this creates (or updates) a cookie named `session` in your browser.

4. **On every future request** — The browser automatically includes this session cookie, and Flask reads the stored username from it. You see "Hello, mani!" without having to type your name again.

<img src="../pics/flask-session-client.png" alt="Browser request and the Set-Cookie header for a Flask client-side session" width="800">

### Inside a Flask Session Cookie

If you look at the actual cookie value in your browser's developer tools, you will see something like this:

```text
session=eyJ1c2VybmFtZSI6Im1hbmkifQ.aRjTAw.FdfyCbjY8N0F4fXT8SP67_FDuCQ; HttpOnly; Path=/
```

It has three parts, separated by dots:

```text
<payload>.<timestamp>.<signature>
```

| Part | Example | What it is |
|---|---|---|
| **Payload** | `eyJ1c2VybmFtZSI6Im1hbmkifQ` | Your session data, encoded in Base64. You can decode it to see the JSON: `{"username": "mani"}` |
| **Timestamp** | `aRjTAw` | When the cookie was signed, encoded in Base64. Flask uses this to expire old sessions. |
| **Signature** | `FdfyCbjY8N0F4fXT8SP67_FDuCQ` | A cryptographic signature (HMAC-SHA1) that covers both the payload and the timestamp. If either is changed, the signature will not match and Flask will reject the session. |

The signature is calculated like this:

```text
signing_key = HMAC_SHA1(secret_key, "cookie-session")
signature   = HMAC_SHA1(signing_key, payload + "." + timestamp)
```

> You might have heard that SHA-1 is outdated. That is true for some uses, but when SHA-1 is used inside HMAC (as it is here), the known weaknesses do not apply. It is still considered safe for this purpose.

> Notice the `HttpOnly` flag in the cookie value above. Flask sets this by default to prevent JavaScript from reading the cookie. See [A Note on Security](#a-note-on-security) at the end of this document for a full list of cookie protections.

### Limitations of Client-Side Sessions

Client-side sessions are simple to set up and require no server-side infrastructure. But they have three significant limitations:

**1. The user can read the session data.** Since the cookie is only signed and not encrypted, anyone can decode the Base64 payload and see the contents. For a username or a visit counter, this is harmless. For sensitive data like internal user roles or access tokens, this is a problem.

**2. Cookies have a size limit of about 4 KB.** The entire session — data, timestamp, and signature — must fit inside a single cookie. This is enough for a few simple values, but not for a shopping cart, multi-step form progress, or other complex application state.

**3. The server cannot revoke a single session.** Once a signed cookie is in the user's browser, the server has no way to invalidate just that one session. The only option is to change the `SECRET_KEY`, which invalidates *every* session for *every* user.

If any of these limitations matter for your application, you need server-side sessions.



## Server-Side Sessions

With a server-side session, the server **does not put your data in the cookie**. Instead, it:

1. Generates a random, unique **session ID**.
2. Stores your session data on the server (in memory, a file, a database, or a cache like Redis).
3. Sends **only the session ID** to the browser in a cookie.

On every future request, the browser sends back the session ID, and the server looks up your data using that ID.

<img src="../pics/server-session.png" alt="segment" width="500">

This approach addresses the three client-side limitations directly:

- The user **never sees** the session data — it stays on the server.
- You can store large or complex data (not constrained by the ~4 KB cookie size limit, though storage backends have their own limits).
- You can **instantly revoke** a session by deleting its record from the server.

The trade-off is additional infrastructure:

- You need storage on the server (files, a database, Redis, etc.).
- If you have multiple servers, they all need access to the same session storage.
- More setup compared to client-side sessions.

### Try It: Server-Side Sessions in Flask

Flask does not include server-side sessions out of the box, but the **Flask-Session** extension adds this feature. It stores session data on the server while the browser only gets a session ID cookie.

Save the following as `server_side.py`:

```python
from flask import Flask, session, request, redirect, url_for, render_template_string
from flask_session import Session
from cachelib.file import FileSystemCache

app = Flask(__name__)

# Configure server-side session storage
app.config["SESSION_TYPE"] = "cachelib"
app.config["SESSION_CACHELIB"] = FileSystemCache(cache_dir="flask_session", threshold=500)
app.config["SESSION_PERMANENT"] = False
app.config["SECRET_KEY"] = "server-side-secret"

Session(app)  # Enable server-side sessions


@app.route("/")
def index():
    username = session.get("username", "Guest")
    return render_template_string("""
        <h1>Hello, {{ username }}!</h1>
        <p>
            <a href="{{ url_for('set_user') }}">Set username</a> |
            <a href="{{ url_for('clear_user') }}">Clear session</a>
        </p>
    """, username=username)


@app.route("/set", methods=["GET", "POST"])
def set_user():
    if request.method == "POST":
        session["username"] = request.form["username"]  # Stored on the server
        return redirect(url_for("index"))

    return """
        <form method="POST">
            <input name="username" placeholder="Enter username">
            <button type="submit">Save</button>
        </form>
    """


@app.route("/clear")
def clear_user():
    session.clear()
    return redirect(url_for("index"))


if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)
```

Install the required packages and start the application:

```bash
pip install Flask-Session cachelib
python3 server_side.py
```

Open `http://localhost:5000` in your browser.

### What Is Different This Time?

From the user's point of view, the experience is exactly the same — you visit `/`, set a username, and it persists across requests. The Flask code is also nearly identical — you use `session["key"]` in both approaches. This is one of the major benefits of Flask's session abstraction.

But behind the scenes, the difference is significant:

- Flask writes the session data (like `{"username": "mani"}`) to a **file on the server** instead of packing it into the cookie.
- The cookie that the browser receives contains **only a session ID** — a long random string — not your actual data.

<img src="../pics/flask-session-server.png" alt="Browser request and the session ID cookie for a Flask server-side session" width="800">

On every future request, the browser sends back the session ID cookie, and the server uses that ID to look up your data from its storage.



## A Note on Security

Whether you use client-side or server-side sessions, the session cookie is the key to the user's identity. Because the cookie is a bearer token — whoever holds it is treated as the logged-in user — it is a valuable target for attackers. Two common attacks focus on the session cookie:

- **Session hijacking** — the attacker steals a valid session cookie after the user logs in.
- **Session fixation** — the attacker plants a known session ID before the user logs in.

Both attacks, along with their defenses and Flask-specific mitigations, are covered in [Session Attacks](17_session_attacks.md).



## Quick Recap

| Feature | Client-Side Session | Server-Side Session |
|---|---|---|
| Used by default in Flask | Yes | No (requires Flask-Session) |
| Cookie contains | Signed session data | Random session ID |
| Session data stored in | Browser (inside the cookie) | Server-side storage |
| User can read session data | Yes (signed, not encrypted) | No |
| Tampering protection | Cryptographic signature | Unguessable session ID + server-side lookup |
| Size limit | ~4 KB (cookie limit) | Depends on storage backend |
| Revoke a single session | Difficult | Yes — delete the server-side record |
| Extra infrastructure | None | Storage backend (files, Redis, database) |
| Flask API | `session["key"]` | `session["key"]` (identical) |

Both approaches are valid. Client-side sessions are simpler and work well for small, non-sensitive data. Server-side sessions are better when you need to store large amounts of data, or when you need the ability to revoke individual sessions on demand.

---

[← Previous: Cookies](07_cookies.md) | [Next: Database Integration →](09_database.md)
