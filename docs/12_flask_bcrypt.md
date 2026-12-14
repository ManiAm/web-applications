# Password Hashing

The [previous chapter](11_flask_login.md) introduced authentication with Flask-Login — keeping track of who is logged in. But Flask-Login deliberately does not handle *how passwords are stored or verified*. The login example in that chapter compared passwords in plain text:

```python
if users[username]['password'] == password:
```

This is fine for a demonstration, but storing passwords as plain text is one of the most dangerous things a web application can do. If an attacker gains access to the database, every user's password is immediately exposed. Users who reuse passwords across sites (most people do) are now compromised everywhere.

## Why Hash Passwords?

The solution is to **hash** the password — convert it into a fixed-length string using a one-way function — and store the hash instead. When a user logs in, the server hashes the submitted password and compares it to the stored hash. The actual password is never saved.

However, not all hash functions are suitable for passwords. Cryptographic hash functions like SHA-256 are designed to be fast — they are built for tasks like digital signatures and data integrity, where speed is a benefit. For password hashing, that speed is a liability: an attacker can try billions of guesses per second. Password hashing requires three properties:

- **Slowness by design** — the hash function must be deliberately slow, so brute-force takes impractically long. This is called **key stretching**.

- **Salting** — a unique random value is supplied to the hashing function for each password, so two users with the same password produce different hashes. This defeats precomputed rainbow table attacks. The salt does not need to be secret — it is stored alongside the hash.

- **Adjustable cost** — the work factor can be increased over time as hardware gets faster.

The choice of hash function, the role of salting, and the importance of key stretching are covered in detail in [Password Authentication](https://github.com/ManiAm/primer-security/blob/master/docs/12-entity-authentication.md#password-authentication) in the Security Primer.

## Password Hashing Algorithms

Several algorithms are designed specifically for password hashing. Each builds on the idea of being deliberately slow and including a salt, but they differ in what resource they make expensive — CPU time, memory, or both:

| Feature | bcrypt | PBKDF2 | scrypt | Argon2id |
|---|---|---|---|---|
| **Year introduced** | 1999 | 2000 | 2009 | 2015 |
| **Type** | CPU-bound (adaptive) | CPU-bound | Memory-hard | Memory-hard |
| **GPU/ASIC resistance** | Moderate | Low | High | Very high |
| **Memory usage** | Low, fixed (~4 KiB) | Very low | Adjustable (usually high) | Adjustable (recommended high) |
| **Cost parameters** | Work factor | Iteration count | CPU/memory cost, block size, parallelization | Time, memory, parallelism |
| **Typical usage** | Widely used across frameworks | Django default, FIPS environments | Modern alternative | Preferred for new applications (OWASP) |

For new applications, **Argon2id** is the preferred choice, with **scrypt** as a strong alternative. **bcrypt** remains a mature and widely supported algorithm — it is easy to use correctly and has decades of real-world deployment, though its limited memory usage and 72-byte password limit (discussed in [Cost Factor](#cost-factor)) make it less attractive for new systems. **PBKDF2** remains relevant primarily in environments that require FIPS compliance.

## Flask Password Hashing Libraries

Flask does not require a specific extension for password hashing. Several options are available:

| Library | Algorithm | Installation | Notes |
|---|---|---|---|
| [Flask-Bcrypt](https://pypi.org/project/Flask-Bcrypt/) | bcrypt | `pip install flask-bcrypt` | Flask-specific extension. Provides `generate_password_hash` and `check_password_hash` methods on a `Bcrypt` object. |
| [Werkzeug](https://werkzeug.palletsprojects.com/) | scrypt, PBKDF2 | Included with Flask | No extra installation — Flask depends on Werkzeug. Uses scrypt by default. Provides `generate_password_hash()` and `check_password_hash()` as standalone functions. |
| [argon2-cffi](https://pypi.org/project/argon2-cffi/) | Argon2id | `pip install argon2-cffi` | Not Flask-specific — provides a `PasswordHasher` class that works in any Python application. |

Werkzeug's built-in `generate_password_hash` and `check_password_hash` functions are the simplest option — they require no additional dependencies since Werkzeug ships with Flask. For the strongest current algorithm, `argon2-cffi` provides Argon2id support.

This document uses **Flask-Bcrypt** because bcrypt is straightforward to demonstrate and widely encountered in existing Flask applications.

## Flask-Bcrypt

Flask-Bcrypt is a Flask extension that provides bcrypt hashing utilities for the application.

### Installation

```bash
pip install flask-bcrypt
```

### Basic Usage

Flask-Bcrypt provides two key functions: one to hash a password and one to check a password against a hash.

```python
from flask import Flask
from flask_bcrypt import Bcrypt

app = Flask(__name__)
bcrypt = Bcrypt(app)

password = 'mysecretpassword'

password_hash = bcrypt.generate_password_hash(password).decode('utf-8')
print(password_hash)
# $2b$12$LJ3m4ysK1Q...
```

`generate_password_hash` returns bytes, so `.decode('utf-8')` converts it to a string suitable for storage in a database. The resulting string contains everything needed to verify the password later — the algorithm version, cost factor, salt, and hash — all in one value:

<img src="../pics/password-hash.png" alt="bcrypt hash string structure" width="500">

Because bcrypt generates a random salt automatically, hashing the same password twice produces a different string each time. You do not need to generate, store, or manage the salt yourself — it is embedded in the hash.

To verify a password:

```python
bcrypt.check_password_hash(password_hash, 'mysecretpassword')   # True
bcrypt.check_password_hash(password_hash, 'wrongpassword')      # False
```

`check_password_hash` extracts the salt and cost factor from the stored hash, re-hashes the submitted password with those same parameters, and compares the results. If they match, the password is correct.

### Registration and Login Flow

Password hashing is involved at two points in an application's life — **registration** and **login**:

**Registration** — the user creates an account:

1. The user submits a password (e.g. `secret123`).
2. Bcrypt generates a new random salt and uses the configured cost factor.
3. Bcrypt produces a hash string (e.g. `$2b$12$LQv3...`).
4. The application stores this hash string in the database. The plain-text password is never saved.

**Login** — the user returns later:

1. The user submits a password.
2. The application retrieves the stored hash from the database.
3. Bcrypt extracts the salt and cost factor from the stored hash, then re-hashes the submitted password with those same parameters.
4. If the newly computed hash matches the stored hash, the password is correct and login succeeds.

The diagram below shows the two flows side by side:

<img src="../pics/bcrypt-flow.png" alt="bcrypt registration vs login flow" width="500">

Notice the dashed arrow — the stored hash from registration is reused at login so bcrypt can apply the same salt and cost factor. This is why `check_password_hash` only needs two inputs: the stored hash and the candidate password.

### Integrating with Flask-Login

Below is the login example from [Flask-Login](11_flask_login.md), updated to use hashed passwords. The only changes are in how the password is stored and how it is verified:

```python
from flask import Flask, render_template_string, redirect, url_for, request
from flask_bcrypt import Bcrypt
from flask_login import LoginManager, UserMixin, login_user, logout_user, login_required, current_user

app = Flask(__name__)
app.secret_key = 'your-secret-key'

bcrypt = Bcrypt(app)

login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'

users = {
    'alice': {
        'password_hash': bcrypt.generate_password_hash('secret123').decode('utf-8')
    }
}

class User(UserMixin):
    def __init__(self, username):
        self.id = username

@login_manager.user_loader
def load_user(user_id):
    if user_id in users:
        return User(user_id)
    return None

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        if username in users and bcrypt.check_password_hash(users[username]['password_hash'], password):
            login_user(User(username))
            return redirect(url_for('dashboard'))
        return 'Invalid credentials', 401
    return render_template_string('''
        <form method="post">
            <input name="username" placeholder="Username">
            <input name="password" type="password" placeholder="Password">
            <button type="submit">Log in</button>
        </form>
    ''')

@app.route('/dashboard')
@login_required
def dashboard():
    return render_template_string('<h1>Hello, {{ name }}!</h1>', name=current_user.id)

@app.route('/logout', methods=['POST'])
@login_required
def logout():
    logout_user()
    return redirect(url_for('login'))
```

The only differences from the original:

| Before (plain text) | After (bcrypt) |
|---------------------|----------------|
| `'password': 'secret123'` | `'password_hash': bcrypt.generate_password_hash('secret123').decode('utf-8')` |
| `users[username]['password'] == password` | `bcrypt.check_password_hash(users[username]['password_hash'], password)` |

The rest of the application — routes, templates, session handling — stays exactly the same.

### Cost Factor

The cost factor (the `rounds` parameter in code) controls how much work bcrypt does. It is **logarithmic** — a cost factor of 12 means 2¹² = 4,096 iterations of bcrypt's internal key setup. Each increment doubles the computation time:

| Cost factor | Iterations | Relative time |
|---|---|---|
| 10 | 1,024 | 1× |
| 12 | 4,096 | 4× |
| 14 | 16,384 | 16× |

Flask-Bcrypt defaults to a cost factor of 12. To increase it:

```python
bcrypt.generate_password_hash(password, rounds=14)
```

A higher cost factor makes hashing slower for both the server and an attacker. The trade-off is that your login route takes longer to respond. A good rule of thumb: choose the highest cost factor that keeps login response time under a few hundred milliseconds.

> **Note:** Bcrypt has a maximum input length of **72 bytes** — not 72 characters. ASCII characters use one byte each, but UTF-8 characters can use up to four bytes, so a password with accented or non-Latin characters may hit the limit sooner than expected. Most passwords are well within this limit. If your application allows very long passwords, be aware that bytes beyond 72 are silently ignored by some bcrypt implementations, while others (including Python's `bcrypt` 5.0.0+) raise an error.

---

[← Previous: Flask-Login](11_flask_login.md) | [Next: Flask-Mail →](13_flask_mail.md)
