# Cross-Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is an attack where a malicious site tricks the victim's browser into performing an unintended action on a website where the victim is already logged in. This chapter demonstrates the vulnerability with a small Flask application, then shows how to defend against it.

## How the Attack Works

<img src="../pics/CSRF.png" alt="CSRF attack sequence: attacker tricks the victim's browser into sending a forged request to the bank" width="500">

1. **The victim logs in to the bank.** The browser sends the user's credentials to `bank.com`.

2. **The bank authenticates the user** and responds with a `Set-Cookie` header containing a session cookie. The browser stores this cookie automatically.

3. **The victim visits a malicious page** — for example, by clicking a link in a phishing email. The victim is still logged in to the bank in the same browser.

4. **The malicious page triggers a forged request.** A hidden form or script on the attacker's page sends a POST to `bank.com/transfer` without the victim's knowledge.

5. **The browser attaches the bank's session cookie** to the forged request. By default, the browser includes cookies on requests to `bank.com` regardless of which page initiated the request. (The `SameSite` cookie attribute can change this behavior — see [Other Defenses](#other-defenses) below.)

6. **The bank processes the request** because it sees a valid session cookie and a valid POST. Without CSRF protection, the server does not verify whether the request was legitimately initiated by its own page — it only checks that the user is authenticated.

The attacker never sees the session cookie. They do not need to — the browser sends it on their behalf. That is what makes CSRF different from [session hijacking](17_session_attacks.md), where the attacker steals the cookie directly.

CSRF targets **state-changing** operations — actions that modify something on the server, such as transferring money, changing a password, or updating account settings. Read-only requests (like viewing a page) are generally not useful to the attacker, because the [Same-Origin Policy](14_same_origin_policy.md) prevents the attacker's script from reading the response. However, the Same-Origin Policy does not stop a cross-origin HTML form from *sending* a POST request. For a state-changing operation, sending the request is all it takes — the damage is done whether or not the attacker sees the response.

## Flask Example — The Vulnerability

The project layout:

    ├── app.py
    └── templates/
        ├── login.html
        ├── home.html
        └── transfer_done.html

`app.py`:

```python
from flask import Flask, request, session, redirect, url_for, render_template

app = Flask(__name__)
app.secret_key = "CHANGE_ME_TO_A_SECURE_RANDOM_STRING"   # required for sessions

# ---- Simple demo user store ----
USERS = {
    "mani": "password123",
    "alice": "wonderland"
}

# ---- Fake bank balances ----
BALANCES = {
    "mani": 1000,
    "alice": 800
}


@app.route("/")
def home():

    if "username" not in session:
        return redirect(url_for("login"))

    user = session["username"]
    balance = BALANCES[user]

    return render_template("home.html", user=user, balance=balance)


@app.route("/login", methods=["GET", "POST"])
def login():

    if request.method == "GET":
        return render_template("login.html", message="")

    username = request.form.get("username")
    password = request.form.get("password")

    # Step 1: Authenticate
    if username in USERS and USERS[username] == password:
        # Step 2: Save identity in session cookie
        session["username"] = username
        return redirect(url_for("home"))

    return render_template("login.html", message="Invalid username or password.")


@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))


# -------------------------------
#  CSRF-VULNERABLE TRANSFER ENDPOINT
# -------------------------------
@app.route("/transfer", methods=["POST"])
def transfer():

    if "username" not in session:
        return "Unauthorized", 401

    user = session["username"]

    try:
        amount = int(request.form.get("amount", 0))
    except ValueError:
        return "Invalid amount", 400

    # Deduct money (no CSRF protection!)
    BALANCES[user] -= amount

    return render_template("transfer_done.html",
                           user=user,
                           amount=amount,
                           new_balance=BALANCES[user])


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
```

`templates/home.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Bank Home</title>
</head>
<body>
    <h1>Welcome, {{ user }}</h1>

    <p><strong>Current Balance:</strong> ${{ balance }}</p>

    <h2>Transfer Money</h2>
    <!-- VULNERABLE: no CSRF token -->
    <form method="POST" action="/transfer">
        <input type="number" name="amount" value="100" min="1">
        <button type="submit">Transfer</button>
    </form>

    <br>
    <a href="/logout">Logout</a>
</body>
</html>
```

`templates/login.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
</head>
<body>
    <h1>Bank Login</h1>

    <form method="POST">
        <label>Username:</label>
        <input name="username">

        <label>Password:</label>
        <input name="password" type="password">

        <button type="submit">Login</button>
    </form>

    <p style="color: red;">{{ message }}</p>
</body>
</html>
```

`templates/transfer_done.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Transferred</title>
</head>
<body>
    <h1>Transfer Successful</h1>

    <p>User: <strong>{{ user }}</strong></p>
    <p>Amount Transferred: <strong>${{ amount }}</strong></p>
    <p>New Balance: <strong>${{ new_balance }}</strong></p>

    <a href="/">Back to Home</a>
</body>
</html>
```

Start the application:

    $ python3 app.py

Open `http://localhost:5000`. No session exists yet, so Flask redirects to the login page. After entering valid credentials, the home page shows the user and the account balance:

<img src="../pics/csrf_1.png" alt="Bank home page showing the signed-in user and current balance" width="250">

Enter an amount (for example, 100) and click Transfer. The application processes the POST and shows the confirmation:

<img src="../pics/csrf_2.png" alt="Transfer confirmation with the amount and new balance" width="250">

Click "Back to Home". The balance reflects the completed transfer:

<img src="../pics/csrf_3.png" alt="Home page after the transfer, with the updated balance" width="250">

### The Attack

Now suppose the user, still logged in, opens an HTML file that the attacker sent them:

```html
<!-- attack.html -->
<!DOCTYPE html>
<html>
<body>

<h1>You won a free gift! Click below</h1>

<form id="f" action="http://localhost:5000/transfer" method="POST">
    <input type="hidden" name="amount" value="500">
</form>

<script>
    document.getElementById("f").submit();
</script>

</body>
</html>
```

The page contains a hidden form that points to `http://localhost:5000/transfer` with `amount=500`. JavaScript submits it immediately. Because the user is still logged in, the browser attaches their session cookie. The transfer endpoint does not verify that the submission came from its own page — it only checks for a valid session — so it processes the transfer. That is the core CSRF flaw.

> **Will this attack work in my browser?** It depends. Modern browsers like Chrome and Edge now block cookies on cross-site POST requests by default (a policy called `SameSite=Lax`). Flask does not set a `SameSite` value on its session cookie, so the browser applies its own default — which is usually `Lax`. This means the browser may refuse to attach the session cookie to the attacker's forged POST, and the attack fails silently.
>
> There is one exception: Chromium-based browsers allow cross-site cookies for about two minutes after the cookie is created. So the attack may work right after login but stop working shortly after.
>
> The attack still demonstrates a real vulnerability. Applications that explicitly set `SameSite=None`, older browsers that do not enforce `Lax` by default, and misconfigured cookie settings remain fully exposed. CSRF tokens are the reliable defense regardless of browser behavior.

## Defense: CSRF Tokens

The browser cannot tell a deliberate form submission from a malicious trigger, so the server must verify that each state-changing request actually came from its own page.

The standard defense is a **CSRF token** — a secret, unpredictable value that the server generates and embeds in its forms. When the form is submitted, the server checks that the token in the request matches the token it issued. An attacker's page cannot read tokens from a different origin (the [Same-Origin Policy](14_same_origin_policy.md) prevents it), so the attacker cannot include a valid token in the forged request.

### How It Works

<img src="../pics/CSRF-token.png" alt="CSRF token exchange: the server embeds a token in the form, and the browser sends it back with the POST" width="500">

1. **The browser requests the page** (`GET /`). The server generates a random token, stores it in the user's session, and returns the HTML form with the token embedded as a hidden field. The session — including the token — is sent back as a signed cookie in the `Set-Cookie` header. (With Flask's default client-side sessions, the token lives inside this signed cookie, not in a server-side database.)

2. **The user submits the form** (`POST /transfer`). The browser sends two things: the session cookie (attached automatically) and the form body (which includes both the `amount` and the hidden `csrf_token` field).

3. **The server verifies both.** It checks the session signature to confirm the session is valid, then compares the `csrf_token` from the form body with the token stored in the session. If they match, the request is legitimate.

4. **If the tokens do not match — or if the token is missing — the server rejects the request** with a 403 Forbidden error.

The defense works because the browser sends the session cookie automatically, but it does **not** automatically add the hidden `csrf_token` form field. When the attacker's page submits a forged form, the form body has no token — the attacker cannot read it from a different origin. The server sees the missing token and rejects the request.

### Flask Example — The Fix

The vulnerable application can be fixed by adding a CSRF token. The changes are small — generate the token, embed it in the form, and verify it on submission:

```python
import secrets
from flask import Flask, request, session, redirect, url_for, render_template, abort

app = Flask(__name__)
app.secret_key = "CHANGE_ME_TO_A_SECURE_RANDOM_STRING"

USERS = {
    "mani": "password123",
    "alice": "wonderland"
}

BALANCES = {
    "mani": 1000,
    "alice": 800
}


def generate_csrf_token():
    """Return the CSRF token for the current session, creating one if needed."""
    if "csrf_token" not in session:
        session["csrf_token"] = secrets.token_hex(32)
    return session["csrf_token"]


# Make the token available in all templates as {{ csrf_token() }}
app.jinja_env.globals["csrf_token"] = generate_csrf_token


@app.route("/")
def home():
    if "username" not in session:
        return redirect(url_for("login"))
    user = session["username"]
    return render_template("home.html", user=user, balance=BALANCES[user])


@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "GET":
        return render_template("login.html", message="")
    username = request.form.get("username")
    password = request.form.get("password")
    if username in USERS and USERS[username] == password:
        session["username"] = username
        return redirect(url_for("home"))
    return render_template("login.html", message="Invalid username or password.")


@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("login"))


@app.route("/transfer", methods=["POST"])
def transfer():
    if "username" not in session:
        return "Unauthorized", 401

    # --- CSRF check ---
    token = session.get("csrf_token")            # copy stored in the session
    submitted = request.form.get("csrf_token")   # copy submitted with the form
    if not token or not submitted or token != submitted:
        abort(403)   # reject the request — no valid token

    user = session["username"]
    try:
        amount = int(request.form.get("amount", 0))
    except ValueError:
        return "Invalid amount", 400

    BALANCES[user] -= amount
    return render_template("transfer_done.html",
                           user=user,
                           amount=amount,
                           new_balance=BALANCES[user])


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
```

The form template now includes the token as a hidden field:

```html
<!-- templates/home.html -->
<h2>Transfer Money</h2>
<form method="POST" action="/transfer">
    <input type="hidden" name="csrf_token" value="{{ csrf_token() }}">
    <input type="number" name="amount" value="100" min="1">
    <button type="submit">Transfer</button>
</form>
```

When the user submits this form, the browser sends the hidden `csrf_token` field along with the amount. The server checks the submitted token against the one stored in the session. Because the token matches, the transfer goes through.

When the attacker's page submits the hidden form, it cannot include the token — the attacker has no way to read it from the bank's page. The server sees that the token is missing and rejects the request with a 403 Forbidden error.

> **Note:** This manual implementation demonstrates the concept. Production Flask applications use [Flask-WTF](21_flask_wtf.md), which handles CSRF token generation and validation. With `CSRFProtect(app)`, Flask-WTF validates tokens on every state-changing request — but the developer must still include the token field in each template. Django, Spring Security, and Rails provide similar built-in CSRF protection.

## Other Defenses

### SameSite Cookies

The `SameSite` cookie attribute controls when the browser attaches cookies to cross-site requests:

| Value | Behavior |
| --- | --- |
| **Strict** | Cookies are sent only in same-site contexts. Cross-site requests never include the cookie. |
| **Lax** | Cookies are sent in same-site contexts and on cross-site top-level navigations using safe methods (e.g. clicking a link triggers a GET). Cross-site POST requests — which CSRF attacks typically use — do not include the cookie. |
| **None** | Cookies are sent on all requests, including cross-site. Requires the `Secure` flag (HTTPS only). |
| **Not specified** | The attribute is omitted from the cookie. Most modern browsers treat this as `Lax`, though some Chromium-based browsers grant a brief exception for newly created cookies. This is Flask's default behavior. |

`SameSite=Lax` stops most CSRF attacks on its own, but it should be used **together** with a CSRF token, not as a replacement. `Lax` still allows cookies on top-level GET navigations — a problem if the application performs state changes on GET requests (which it should not, but defense in depth accounts for mistakes). Browser implementations can also vary.

The behavior of each `SameSite` value is covered in detail in [HTTP Cookies — SameSite](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/13-http-cookies.md#5-samesite).

> **Note:** Same-site is not the same as same-origin. Two subdomains like `bank.example.com` and `blog.example.com` are different *origins* but the same *site*. `SameSite` cookies are therefore still sent between subdomains — a compromised sibling subdomain could still perform CSRF. This is another reason to use CSRF tokens alongside `SameSite`. The distinction between origin and site is covered in [Same-Origin Policy and CORS](14_same_origin_policy.md).

### Additional Measures

| Defense | Purpose |
| --- | --- |
| **Use safe HTTP methods correctly** | Never perform state-changing operations on GET requests. `GET` should only read data. If a GET endpoint modifies state, even `SameSite=Lax` does not help. |
| **Origin / Referer header validation** | The server can check the `Origin` or `Referer` header to verify that a request came from its own site. This is a useful supplementary check, but these headers can be absent in some cases. |
| **Reauthentication for sensitive actions** | Require the user to re-enter their password before high-risk operations like money transfers or email changes. |

Note that HTTPS and `HttpOnly` cookies do not prevent CSRF. The attacker does not need to intercept or read the session cookie — the browser sends it on their behalf.

> **Important:** [Cross-site scripting (XSS)](15_xss.md) can defeat CSRF token protection. If an attacker can run script inside the trusted origin, that script can read the CSRF token from the page and include it in a forged request. CSRF tokens protect against cross-*site* attacks, not against scripts already running within the same origin. Preventing XSS is therefore a prerequisite for effective CSRF defense.

---

[← Previous: Session Attacks](17_session_attacks.md) | [Next: Clickjacking →](19_clickjacking.md)
