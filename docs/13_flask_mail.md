# Flask-Mail

The previous chapters set up login with [Flask-Login](11_flask_login.md) and password hashing with [Flask-Bcrypt](12_flask_bcrypt.md). But what happens when a user forgets their password? Or when you need to confirm that a new user actually owns the email address they signed up with?

The standard solution is to send an email with a special link — one that expires after a short time and can only be used once. The user clicks it to prove they have access to that inbox. You see this pattern everywhere: password resets and email verification.

**Flask-Mail** is an extension that lets a Flask application send emails. Under the hood, it connects to an **SMTP server** (the internet's standard system for delivering email) and submits your message. Flask-Mail handles composing and sending the email — everything else (generating tokens, looking up users, resetting passwords) is up to your application code.

## Installation

```bash
pip install Flask-Mail
```

## Configuration

Flask-Mail reads its settings from `app.config`. You specify the SMTP server address, port, encryption method, and authentication credentials:

```python
from flask import Flask
from flask_mail import Mail

app = Flask(__name__)

app.config['MAIL_SERVER'] = 'smtp.example.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'you@example.com'
app.config['MAIL_PASSWORD'] = 'your-email-password'
app.config['MAIL_DEFAULT_SENDER'] = 'you@example.com'

mail = Mail(app)
```

> These values — especially `MAIL_PASSWORD` — are secrets. Store them in environment variables or a `.env` file, not in source code. See [Flask Configuration](05_flask_configuration.md) for how to manage secrets. Note that some email providers require an app-specific password or dedicated SMTP credential rather than your normal account password.

All configuration must be set **before** calling `Mail(app)` or `mail.init_app(app)`.

The common configuration options:

| Setting | Description |
|---------|-------------|
| `MAIL_SERVER` | SMTP server hostname |
| `MAIL_PORT` | SMTP port (typically 587 for STARTTLS, 465 for implicit TLS) |
| `MAIL_USE_TLS` | Upgrade the connection to TLS using STARTTLS |
| `MAIL_USE_SSL` | Establish a TLS-encrypted connection from the start |
| `MAIL_USERNAME` | SMTP authentication username |
| `MAIL_PASSWORD` | SMTP password or provider-issued credential |
| `MAIL_DEFAULT_SENDER` | Default "From" address |
| `MAIL_SUPPRESS_SEND` | Suppress actual email transmission (useful for testing) |

Despite its name, `MAIL_USE_SSL` uses modern TLS rather than the obsolete SSL protocol. Do not enable both `MAIL_USE_TLS` and `MAIL_USE_SSL` — they are mutually exclusive.

## Sending an Email

```python
from flask_mail import Message

@app.route('/contact', methods=['POST'])
def contact():
    msg = Message(
        subject='Hello from Flask',
        recipients=['user@example.com'],
        body='This is a plain-text email sent from a Flask application.'
    )
    mail.send(msg)
    return 'Email sent!'
```

A `Message` takes a subject, a list of recipients, and either a plain-text `body` or an `html` body (or both). `mail.send(msg)` connects to the configured SMTP server and submits the email for delivery.

<img src="../pics/mail-send.png" alt="segment" width="600">

> A successful `mail.send()` means the SMTP server accepted the message. It does not guarantee the email reaches the recipient's inbox — it could still bounce, be rejected, or land in spam.

## HTML Emails

Most application emails — verification links, password reset instructions — use HTML for formatting. It is good practice to include both a plain-text and an HTML version so email clients that cannot display HTML still show something readable:

```python
msg = Message('Verify your account', recipients=['user@example.com'])

msg.body = '''
Welcome!
Verify your email address by visiting:
https://example.com/verify?token=abc123
'''

msg.html = '''
    <h2>Welcome!</h2>
    <p>Click the link below to verify your email address:</p>
    <p><a href="https://example.com/verify?token=abc123">Verify Email</a></p>
'''

mail.send(msg)
```

## Password Reset Flow

A password reset is one of the most common reasons a web application sends email. The flow works like this:

1. The user clicks "Forgot password?" and submits their email address.
2. The server creates a unique, temporary code — called a **token** — tied to that user.
3. The server emails a link containing the token.
4. The user clicks the link, which sends the token back to the server.
5. The server checks that the token is genuine and has not expired.
6. The server identifies which user the token belongs to and looks them up in the database.
7. The server shows a "set new password" form and the user submits a new password.
8. The server stores the new password securely using [password hashing](12_flask_bcrypt.md) and updates the database.

### How Tokens Work

But how does the server create a token that it can later verify is genuine and has not been tampered with?

The token is built from three inputs:

1. **User data** — something that identifies the user (e.g. their ID or email).
2. **Timestamp** — when the token was created, so the server can reject expired ones.
3. **Secret key** — a key that only the server knows, used to produce a cryptographic signature.

A serializer combines these three inputs into a single URL-safe string:

<img src="../pics/token-generation.png" alt="token generation flow" width="600">

For example, a token for a user with ID 42 as user data might look like:

```text
NDI.ZxY3NA.hVw8Rk3GOMT1mRfxDnS7QZ2F0kQ
 │    │              │
 │    │              └─ Signature (HMAC)
 │    └─ Timestamp (when the token was created)
 └─ User data (user ID 42)
```

The three dot-separated sections are each base64-encoded: the user data (`NDI` decodes to `42`), the creation timestamp, and the cryptographic signature (HMAC). The signature is what makes the token trustworthy — if anyone changes the user data or timestamp, the signature will not match and the server will reject it. And because the secret key never leaves the server, no one else can forge a valid token.

> **Signed, not encrypted.** Anyone who has the token can decode its payload (e.g. the user ID). But they cannot modify it without invalidating the signature. The token proves authenticity, not secrecy.

### Generating and Verifying Tokens

Python's `itsdangerous` library (which Flask already depends on) provides exactly this mechanism through `URLSafeTimedSerializer`:

```python
from itsdangerous import URLSafeTimedSerializer, BadData

app.secret_key = 'your-secret-key'

serializer = URLSafeTimedSerializer(app.secret_key)

def generate_reset_token(user_id):
    return serializer.dumps(user_id, salt='password-reset')

def verify_reset_token(token, max_age=3600):
    try:
        return serializer.loads(token, salt='password-reset', max_age=max_age)
    except BadData:
        return None
```

`generate_reset_token` calls `dumps` to produce a signed token string. `verify_reset_token` calls `loads` to validate it — if the signature is invalid or the token is older than `max_age` seconds (default: one hour), it returns `None`. `BadData` is the base exception from `itsdangerous` that covers both a bad signature and an expired token.

Two additional details:

- **Salt.** The `'password-reset'` salt separates these tokens from other token types your application might create (e.g. email verification). A token signed with one salt cannot be verified with a different salt. The salt does not need to be secret.

- **Expiration.** The timestamp is embedded automatically. You only choose how long the token should remain valid by setting `max_age`.

### Requesting a Reset

When the user clicks "Forgot password?" and submits their email address, this route generates a token and emails the reset link:

```python
@app.route('/forgot', methods=['GET', 'POST'])
def forgot_password():
    if request.method == 'POST':
        email = request.form['email'].strip()
        user = User.query.filter_by(email=email).first()

        if user:
            token = generate_reset_token(user.id)
            reset_url = url_for('reset_password', token=token, _external=True)

            msg = Message('Password Reset', recipients=[user.email])
            msg.body = f'Click the link to reset your password: {reset_url}'
            mail.send(msg)

        return 'If that email is registered, a reset link has been sent.'
    return render_template_string('''
        <form method="post">
            <input name="email" type="email" placeholder="Your email">
            <button type="submit">Send reset link</button>
        </form>
    ''')
```

Two things to notice:

1. **The user must exist.** The code only generates a token and sends an email if a matching user is found in the database. Without this check, the endpoint would send emails to arbitrary addresses.

2. **The response is always the same.** Whether the email exists or not, the user sees the same message. This prevents attackers from using the form to discover which email addresses have accounts.

### Resetting the Password

When the user clicks the link in the email, the browser sends the token back to the server, which handles it in this route:

```python
from flask_bcrypt import Bcrypt
bcrypt = Bcrypt(app)

@app.route('/reset/<token>', methods=['GET', 'POST'])
def reset_password(token):
    user_id = verify_reset_token(token)
    if user_id is None:
        return 'Invalid or expired token.', 400

    user = User.query.get(user_id)
    if user is None:
        return 'Invalid or expired token.', 400

    if request.method == 'POST':
        new_password = request.form['password']
        user.password_hash = bcrypt.generate_password_hash(new_password).decode('utf-8')
        db.session.commit()
        return redirect(url_for('login'))

    return render_template_string('''
        <form method="post">
            <input name="password" type="password" placeholder="New password">
            <button type="submit">Reset password</button>
        </form>
    ''')
```

The password is hashed with [Flask-Bcrypt](12_flask_bcrypt.md) before being stored — never in plain text.

### Invalidating Tokens After Use

In this example, the token remains valid until it expires (one hour), even after the password has been changed. This means someone who intercepts the link could reuse it within that window.

<img src="../pics/single-use.png" alt="segment" width="600">

A production application should invalidate the token after use — for example, by embedding a password version counter in the token and rejecting tokens that reference an old version.


## Testing Without a Real Mail Server

During development, you do not need a real email provider. Flask-Mail offers a built-in suppression mode, and you can also run a local SMTP debugging server.

### Suppressing Sends

```python
app.config['MAIL_SUPPRESS_SEND'] = True
```

This prevents Flask-Mail from connecting to any SMTP server. No email is transmitted, but the `Message` object is still created normally. To inspect the suppressed messages in tests, use `record_messages()`:

```python
with mail.record_messages() as outbox:
    msg = Message('Test', recipients=['user@example.com'], body='Hello')
    mail.send(msg)

    print(outbox[0].subject)   # Test
    print(outbox[0].body)      # Hello
```

### Local SMTP Debugging Server

For integration testing where you want to see the full SMTP exchange, run a local debugging server that prints every received email to the console. The `aiosmtpd` package replaces Python's older `smtpd` module (removed in Python 3.12):

```bash
pip install aiosmtpd
python -m aiosmtpd -n -l localhost:1025
```

Then point Flask-Mail at it:

```python
app.config['MAIL_SERVER'] = 'localhost'
app.config['MAIL_PORT'] = 1025
app.config['MAIL_USE_TLS'] = False
```

This lets you develop and test the full email flow — including SMTP submission — without sending real emails.

| Approach | Sends over SMTP | Shows email content | Best for |
|----------|----------------|-------------------|----------|
| `MAIL_SUPPRESS_SEND` | No | Via `record_messages()` | Unit tests |
| `aiosmtpd` | Yes (locally) | Printed to console | Integration testing |

---

[← Previous: Flask-Bcrypt](12_flask_bcrypt.md) | [Next: Same-Origin Policy and CORS →](14_same_origin_policy.md)
