# Authentication

Many web pages are public — anyone can view them. But some pages should only be accessible to specific users: an account dashboard, an admin panel, or a personal profile. Before the server can decide whether to allow access, it needs to know *who* is making the request. This verification process is called **authentication** — proving that a user is who they claim to be.

## HTTP Authentication

The HTTP protocol itself defines two built-in authentication schemes: **Basic** and **Digest**. In both, the browser prompts the user with a native dialog box, collects a username and password, and sends the credentials in an `Authorization` header. The server validates them and either grants or denies access. These schemes are covered in detail in [HTTP Authentication](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/14-http-authentication.md).

Both are part of the HTTP specification. However, modern web applications rarely use either one for user-facing login. The browser's native login dialog offers no customization — no branded login page, no "remember me" checkbox, no password reset link. There is no built-in logout mechanism, and there is no way to add features like multi-factor authentication or account lockout. Basic authentication is still used for machine-to-machine communication (such as internal APIs), but always over HTTPS.

## Form-Based Authentication

Modern web applications use **form-based authentication** instead. This approach is not defined in the HTTP specification — it is an application-level pattern built on top of standard HTTP features: HTML forms, cookies, and [sessions](08_sessions.md).

Here is how the flow works:

1. The user visits a login page and submits a username and password through an HTML form.
2. The server checks the credentials. If they are correct, it creates a session and sends back a session cookie.
3. The browser automatically includes that cookie with every subsequent request.
4. The server sees the cookie, finds the session, and knows who the user is — without asking for the password again.

<img src="../pics/login.png" alt="form-based authentication flow" width="550">

This continues until the session expires or the user logs out.

Because the login page is a regular HTML page, the application has full control over the experience — custom design, error messages, "remember me" options, password reset links, and multi-factor authentication. This is why virtually every website you log into today uses form-based authentication rather than HTTP Basic or Digest.

## Flask-Login

Flask-Login is an extension that handles the "who is logged in" part of a web application. It stores the logged-in user's ID in the session, loads the user object on each request, protects routes from unauthenticated access, and provides a `current_user` variable available in any route and template.

Flask-Login uses whatever session backend Flask is configured with — by default, Flask's [client-side session](08_sessions.md) (signed cookie). If you switch to server-side sessions with Flask-Session, Flask-Login uses those automatically.

It does not handle registration, password hashing, or database storage — you still choose how users are stored and how passwords are verified.

### Installation

```bash
pip install Flask-Login
```

### Setup

The following sections build a complete login example, piece by piece. All the code belongs in a single `app.py` file.

Flask-Login needs three things to work:

1. A `LoginManager` instance, attached to the app.
2. A **user class** that represents a logged-in user.
3. A **user loader** function that retrieves a user given their ID.

Start with the imports and app setup:

```python
from flask import Flask, render_template_string, redirect, url_for, request
from flask_login import (
    LoginManager,    # manages the login system
    UserMixin,       # provides default user properties
    login_user,      # logs a user in (stores their ID in the session)
    logout_user,     # logs a user out (removes their ID from the session)
    login_required,  # decorator that protects a route
    current_user     # the currently logged-in user, available in any route
)

app = Flask(__name__)
app.secret_key = 'your-secret-key'

login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'
```

`login_manager.login_view` tells Flask-Login which route to redirect to when an unauthenticated user tries to access a protected page.

### The User Class

This example assumes that a user named `alice` has already registered and her credentials are stored. In a real application, registration would be a separate step where the user signs up and the server saves their information to a database. Here, we skip that and hardcode one user in a dictionary:

```python
users = {'alice': {'password': 'secret123'}}
```

This dictionary is a simple stand-in for a database. In a real application, users would be stored using Flask-SQLAlchemy, and passwords would be hashed, not stored in plain text (covered in the [next topic](12_flask_bcrypt.md)).

Next, define a `User` class that tells Flask-Login what a user object looks like. Flask-Login requires a few specific properties — most importantly, `get_id()` to identify the user. Rather than writing them yourself, inherit from `UserMixin`, which provides sensible defaults:

```python
class User(UserMixin):
    def __init__(self, username):
        self.id = username
```

### Login

The login route shows a form on GET and checks credentials on POST. If the username and password match, `login_user()` stores the user's ID in the session and redirects to the dashboard:

```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        if username in users and users[username]['password'] == password:
            user = User(username)
            login_user(user)
            return redirect(url_for('dashboard'))
        return 'Invalid credentials', 401
    return render_template_string('''
        <form method="post">
            <input name="username" placeholder="Username">
            <input name="password" type="password" placeholder="Password">
            <button type="submit">Log in</button>
        </form>
    ''')
```

After `login_user(user)` runs, the user's ID is stored in the session. On every subsequent request, Flask-Login needs to turn that ID back into a `User` object — that is what the user loader does.

### The User Loader

The session only stores the user's ID (a small string), not the full user object. Flask-Login calls this function to reconstruct the `User` object from the stored ID:

```python
@login_manager.user_loader
def load_user(user_id):
    if user_id in users:
        return User(user_id)
    return None
```

Together, `login_user()` and `load_user()` form two halves of the same process: `login_user()` puts the ID into the session, and `load_user()` gets it back out.

### Protecting Routes

The `@login_required` decorator ensures only logged-in users can access a route. Anyone else is redirected to the login page:

```python
@app.route('/dashboard')
@login_required
def dashboard():
    return render_template_string('<h1>Hello, {{ name }}!</h1>', name=current_user.id)
```

`current_user` is a proxy provided by Flask-Login that always points to the logged-in user (or an anonymous user object if no one is logged in).

> **Note:** `@login_required` checks whether *someone* is logged in — it does not check *who* they are or what they are allowed to do. Restricting access by role or permission (authorization) is a separate concern that the application must handle itself.

### Logout

```python
@app.route('/logout', methods=['POST'])
@login_required
def logout():
    logout_user()
    return redirect(url_for('login'))
```

`logout_user()` clears the user's ID from the session, and the redirect sends them back to the login form. Logout uses POST because it changes state (ending the session). A GET logout would be vulnerable to CSRF — a malicious page could embed `<img src="/logout">` to silently log users out. To trigger it from a page, use a small form instead of a plain link:

```html
<form method="post" action="/logout">
    <button type="submit">Log out</button>
</form>
```

### Remember Me

To keep users logged in across browser sessions, pass `remember=True`:

```python
login_user(user, remember=True)
```

Flask-Login sets a separate persistent cookie so the user does not have to log in again after closing the browser.

<img src="../pics/remember-me.png" alt="login flow" width="500">

However, a login restored from a remember-me cookie is considered **non-fresh** — the user did not just type their password. For sensitive operations like changing a password, you can require a fresh login:

```python
from flask_login import fresh_login_required

@app.route('/change-password')
@fresh_login_required
def change_password():
    ...
```

### Running the Example

Save all the code snippets above into a single `app.py` and run it:

```bash
flask --app app run
```

Open `http://127.0.0.1:5000/dashboard`. Flask-Login redirects you to `/login` because you are not authenticated. Log in with username `alice` and password `secret123`. After submitting, you are redirected to the dashboard and see a welcome message.

---

[← Previous: Flask-Migrate](10_flask_migrate.md) | [Next: Flask-Bcrypt →](12_flask_bcrypt.md)
