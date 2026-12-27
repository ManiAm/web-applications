# Flask-Talisman

Flask-Talisman is a Flask extension that adds **security headers** to every HTTP response. Security headers tell the browser to enforce protections that application code alone cannot — like blocking mixed HTTP/HTTPS content, preventing [clickjacking](19_clickjacking.md), and restricting which scripts are allowed to run.

Earlier chapters defend against attacks in application code (auto-escaping for [XSS](15_xss.md), tokens for [CSRF](18_csrf.md), parameterized queries for [SQL injection](16_sql_injection.md)). Security headers add a second layer: even if the application code has a bug, the browser can still block the attack.

## Installation

```bash
pip install flask-talisman
```

## Basic Setup

```python
from flask import Flask
from flask_talisman import Talisman

app = Flask(__name__)
talisman = Talisman(app)
```

With this single line, Flask-Talisman:

- Forces **HTTPS** by redirecting HTTP requests to HTTPS.
- Sets a **Content Security Policy** (CSP) that restricts which resources the browser can load.
- Adds several other security headers.

## What Headers Does It Set?

| Header | What it does |
|--------|-------------|
| `Strict-Transport-Security` | Tells the browser to only use HTTPS for this site, even if the user types `http://`. Prevents downgrade attacks. |
| `Content-Security-Policy` | Controls which scripts, styles, images, and other resources the browser is allowed to load. A strong defense against XSS — even if an attacker injects a `<script>` tag, the browser will refuse to run it if the script source is not allowed by the policy. |
| `X-Content-Type-Options` | Prevents the browser from guessing (sniffing) the content type of a response. Set to `nosniff`. |
| `X-Frame-Options` | Prevents the page from being embedded in an `<iframe>` on another site — the main defense against [clickjacking](19_clickjacking.md). |
| `Referrer-Policy` | Controls how much URL information is sent in the `Referer` header when navigating to another page. |

## Content Security Policy (CSP)

CSP is the most powerful of these headers. It defines a whitelist of allowed sources for different resource types. The default policy that Flask-Talisman sets is very strict:

```text
default-src 'self'
```

This means: only load resources (scripts, styles, images, fonts, etc.) from the **same origin** as the page. External CDNs, inline scripts, and inline styles are all blocked.

### Customizing the CSP

Most applications need to relax the default policy. For example, to allow styles from a CDN and inline styles:

```python
csp = {
    'default-src': '\'self\'',
    'style-src': '\'self\' \'unsafe-inline\' https://cdn.example.com',
    'script-src': '\'self\'',
    'img-src': '\'self\' data:',
}

talisman = Talisman(app, content_security_policy=csp)
```

Each key is a **directive** that controls a specific resource type:

| Directive | Controls |
|-----------|---------|
| `default-src` | Fallback for any resource type not explicitly listed |
| `script-src` | JavaScript files and inline scripts |
| `style-src` | CSS files and inline styles |
| `img-src` | Images |
| `font-src` | Fonts |
| `connect-src` | AJAX requests, WebSockets, fetch calls |
| `frame-src` | Which origins this page can load inside an `<iframe>` |
| `frame-ancestors` | Which origins can embed this page in an `<iframe>` — the CSP-based [clickjacking](19_clickjacking.md) defense. Does **not** fall back to `default-src`; must be set explicitly. |

### During Development

The strict default CSP can break things during development (for example, Flask-DebugToolbar uses inline scripts). You can disable it temporarily:

```python
talisman = Talisman(app, content_security_policy=False)
```

Or set `force_https=False` if you are developing over HTTP:

```python
talisman = Talisman(app, force_https=False)
```

## A Practical Example

```python
from flask import Flask, render_template_string
from flask_talisman import Talisman

app = Flask(__name__)

csp = {
    'default-src': '\'self\'',
    'script-src': '\'self\'',
    'style-src': '\'self\' \'unsafe-inline\'',
}

talisman = Talisman(app, content_security_policy=csp)

@app.route('/')
def home():
    return render_template_string('''
        <h1>Secure Page</h1>
        <p style="color: green;">This inline style works because of unsafe-inline.</p>
    ''')
```

If you inspect the response headers in the browser's developer tools, you will see the security headers that Flask-Talisman added.

## How It Fits into the Security Picture

| Defense | Protects against | Where covered |
|---------|-----------------|---------------|
| Auto-escaping (Jinja2) | XSS — prevents malicious HTML from rendering | [Cross-Site Scripting](15_xss.md) |
| CSRF tokens | CSRF — prevents forged form submissions | [Cross-Site Request Forgery](18_csrf.md) |
| Bound parameters | SQL injection — prevents query manipulation | [SQL Injection](16_sql_injection.md) |
| **Security headers (Talisman)** | **XSS, clickjacking, HTTPS downgrade — browser-enforced rules** | **This page** |

Security headers are a **defense-in-depth** layer. They do not replace the other defenses — they complement them. With Flask-Talisman, adding all of these headers takes a single line of setup.

---

[← Previous: Flask-WTF](21_flask_wtf.md) | [Next: Flask-Limiter →](23_flask_limiter.md)
