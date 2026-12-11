# Clickjacking

Clickjacking (also called **UI redressing**) tricks a user into clicking something they did not intend to. The attacker creates a decoy page and overlays it with an invisible `<iframe>` that loads the target site. When the user clicks what looks like a harmless button, they are actually clicking a real button on the hidden target — such as "Transfer funds" or "Delete account."

Unlike [CSRF](18_csrf.md), where the attacker forges a request behind the scenes, clickjacking makes the **user perform the action themselves** — they just do not realize it. The click is real, the browser treats it as intentional, and the target site processes it normally.

## How It Works

1. The attacker creates a web page with a visible button ("Click here for a free gift!").
2. The page also embeds the target site (e.g. `bank.com`) inside a transparent `<iframe>`.
3. Using CSS, the attacker positions the invisible iframe so the target's real button sits directly over the decoy button.
4. The user clicks the decoy → the browser delivers the click to the invisible iframe → the authenticated action runs.

```html
<!-- Attacker's page -->
<button>Click here for a free gift!</button>
<iframe src="https://bank.com/transfer"
        style="opacity: 0; position: absolute; top: 0; z-index: 10;">
</iframe>
```

The user sees only the decoy. The click lands on `bank.com`, and if the browser permits the session cookie to be sent in the iframe context (see [Other Defenses](#other-defenses) for how `SameSite` affects this), the target site processes the action under the user's authenticated session.

> **Note:** [CSRF tokens](18_csrf.md) do not prevent clickjacking. The victim interacts with the *real* target page, which already contains a valid CSRF token in its form. The click submits the genuine form with the genuine token — the server has no reason to reject it. Framing headers are the primary defense.

## Flask Example — The Vulnerability

By default, any website can embed any other website in an `<iframe>`. A Flask application that does not set framing headers is therefore vulnerable to clickjacking:

```python
from flask import Flask, session, redirect, url_for, request, render_template_string

app = Flask(__name__)
app.secret_key = 'your-secret-key'

TRANSFER_PAGE = """
<h1>Transfer Money</h1>
<form method="POST" action="/transfer">
    <input name="to" placeholder="Recipient">
    <input name="amount" type="number" value="100">
    <button type="submit">Transfer</button>
</form>
"""

@app.route('/transfer', methods=['GET', 'POST'])
def transfer():
    if 'user_id' not in session:
        return redirect(url_for('login'))

    if request.method == 'GET':
        return render_template_string(TRANSFER_PAGE)

    to = request.form['to']
    amount = request.form['amount']
    # ... process transfer ...
    return f'Transferred ${amount} to {to}'
```

The transfer page renders a form with a visible "Transfer" button. An attacker can load this page inside an invisible iframe, position it so the "Transfer" button sits over their decoy, and trick the user into clicking it.

The [Same-Origin Policy](14_same_origin_policy.md) does not prevent this. It blocks the attacker's JavaScript from *reading* the contents of the cross-origin iframe, but it does not prevent the iframe from loading or the user from interacting with it. Clickjacking does not require the attacker to access the target page's [DOM](appendix_dom.md) — it only requires the user to click.

## Defense: Framing Headers

The fix is to tell browsers not to frame your site. There are two headers that do this:

**`Content-Security-Policy: frame-ancestors`** is the modern standard. It controls which origins are allowed to embed your page in an `<iframe>`:

| Value | Effect |
|-------|--------|
| `'none'` | No site can frame this page |
| `'self'` | Only the same origin can frame this page |
| `https://trusted.com` | Only the specified origin can frame this page |

**`X-Frame-Options`** is an older header that serves the same purpose. It is still useful for browsers that do not support `frame-ancestors`:

| Value | Effect |
|-------|--------|
| `DENY` | No site can frame this page |
| `SAMEORIGIN` | Only the same origin can frame this page |

Set both headers for the widest browser coverage. In modern browsers, `frame-ancestors` takes precedence when both are present.

### Flask Example — The Fix

```python
@app.after_request
def set_security_headers(response):
    response.headers['Content-Security-Policy'] = "frame-ancestors 'none'"
    response.headers['X-Frame-Options'] = 'DENY'
    return response
```

With these headers, the browser refuses to render the page inside an `<iframe>`. The attacker's invisible overlay remains empty, and the clickjacking attack fails.

> **Note:** `frame-ancestors` does **not** fall back to `default-src`. A policy of `default-src 'self'` with no `frame-ancestors` directive leaves the page open to framing by anyone. Always set `frame-ancestors` explicitly. Additionally, `frame-ancestors` must be delivered as an HTTP response header — it is ignored inside an HTML `<meta>` tag.

## Other Defenses

| Defense | How it helps |
| --- | --- |
| **`SameSite` cookies** | Setting `SameSite=Lax` or `Strict` prevents session cookies from being sent in cross-site iframe requests, so the embedded page will not recognize the user as logged in. |
| **Re-authentication for sensitive actions** | Requiring a password or second factor for high-risk operations limits the damage even if a click is hijacked. |

## Using Flask-Talisman

[Flask-Talisman](22_flask_talisman.md) centralizes security header configuration. By default, it sets `X-Frame-Options: SAMEORIGIN` and a Content Security Policy of `default-src 'self'`. However, because `frame-ancestors` does not fall back to `default-src`, it must be added to the CSP explicitly:

```python
from flask_talisman import Talisman

talisman = Talisman(
    app,
    frame_options='DENY',
    content_security_policy={
        'default-src': "'self'",
        'frame-ancestors': "'none'",
    },
)
```

This produces both `X-Frame-Options: DENY` and `Content-Security-Policy: default-src 'self'; frame-ancestors 'none'`, providing framing protection across all browsers.

---

[← Previous: Cross-Site Request Forgery](18_csrf.md) | [Next: Open Redirect →](20_open_redirect.md)
