# Open Redirect

An open redirect occurs when a web application takes a URL from user input and redirects the browser to it without checking where it leads. This lets an attacker craft a link that starts with a trusted domain but silently sends the user to a malicious site — making it a powerful tool for phishing.

## How It Works

Many applications redirect users after login — for example, back to the page they originally requested. This is usually done with a `next` parameter in the URL:

```text
https://example.com/login?next=/dashboard
```

After a successful login, the server reads `next` and redirects to `/dashboard`. If the server does not validate this parameter, an attacker can replace it with any URL:

```text
https://example.com/login?next=https://evil.com/phishing
```

Here is what happens when a victim clicks that link:

<img src="../pics/http-redirect.png" alt="Open redirect flow: the legitimate site returns a 302 with Location pointing to evil.com, and the browser follows it" width="550">

1. **The victim clicks the link**. The link starts with a trusted domain, so the victim has no reason to suspect it.
2. **The legitimate site returns the login page** — everything looks normal.
3. **The victim logs in.** Authentication succeeds.
4. **The server redirects to the attacker's URL.** It responds with `302 Found` and a `Location` header pointing to `evil.com`. Because the server never checked `next`, it redirects wherever the parameter says — this is the open redirect.
5. **The browser follows the redirect automatically** and loads the attacker's page. The victim has no chance to intervene.
6. **The attacker serves a fake login page** ("Session expired — please log in again"), tricking the victim into entering their credentials a second time — this time on the attacker's server.

The redirect itself does not expose the victim's password or session cookie — the danger is what the attacker's page does next.

## Flask Example — The Vulnerability

```python
from flask import Flask, request, redirect, url_for, session

app = Flask(__name__)
app.secret_key = 'your-secret-key'

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        # ... verify credentials ...
        session['user_id'] = user.id

        next_url = request.args.get('next')
        if next_url:
            return redirect(next_url)      # UNSAFE — no validation
        return redirect(url_for('dashboard'))

    return render_template('login.html')
```

The `next` parameter is passed directly to `redirect()` without any checks. An attacker can set it to any URL.

Open redirects are dangerous beyond simple phishing:

- **OAuth and authentication flows.** Some OAuth implementations redirect to a URL provided by the client. An open redirect on the OAuth server can leak authorization codes to an attacker.
- **Chaining with other attacks.** Open redirects can be combined with other vulnerabilities — for example, redirecting a user to a page that exploits an [XSS](15_xss.md) flaw.

## Defense: Validate Redirect URLs

The simplest and most reliable fix is to only allow redirects to paths within your own application. Reject anything that looks like an external URL.

### Flask Example — The Fix

```python
from urllib.parse import urlsplit

def is_safe_redirect(url):
    """Return True if the URL is a safe local path."""
    if not url or not url.startswith('/'):
        return False                      # must be a root-relative path
    if url.startswith('//') or '\\' in url:
        return False                      # reject //evil.com and /\evil.com
    parsed = urlsplit(url)
    return parsed.scheme == '' and parsed.netloc == ''

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        # ... verify credentials ...
        session['user_id'] = user.id

        next_url = request.args.get('next', '')
        if next_url and is_safe_redirect(next_url):
            return redirect(next_url)
        return redirect(url_for('dashboard'))

    return render_template('login.html')
```

The function applies three layers of validation:

1. **Must start with `/`** — rejects empty strings, relative paths, and URLs with schemes like `https://evil.com`.
2. **Reject `//` and `\`** — `//evil.com` is a protocol-relative URL that redirects externally. Some browsers normalize `\` to `/`, so `/\evil.com` can become `//evil.com`. Both are blocked before parsing.
3. **`urlsplit` check** — as a final safeguard, the parsed URL must have no scheme and no network location.

| Input | Result | Why |
|---|---|---|
| `/dashboard` | ✓ Safe | Root-relative local path |
| `https://evil.com` | ✗ Rejected | Does not start with `/` |
| `//evil.com` | ✗ Rejected | Starts with `//` — protocol-relative URL |
| `/\evil.com` | ✗ Rejected | Contains `\` — browsers may interpret as `//evil.com` |
| `///evil.com` | ✗ Rejected | Starts with `//` |
| `javascript:alert(1)` | ✗ Rejected | Does not start with `/` |

> **Why not rely on `urlsplit` alone?** Python's URL parser and web browsers do not always interpret ambiguous URLs the same way. For example, `urlsplit('///evil.com')` returns an empty scheme and empty netloc — which looks safe — but the behavior in a browser's `Location` header can be unpredictable. The explicit prefix checks catch these edge cases before the parser sees them.

### Alternative: Allowlist Known Destinations

If the application only redirects to a small set of known pages, an even simpler approach is to map identifiers to predefined paths instead of accepting raw URLs:

```python
ALLOWED_DESTINATIONS = {
    'dashboard': '/dashboard',
    'settings': '/settings',
    'profile': '/profile',
}

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        # ... verify credentials ...
        session['user_id'] = user.id

        dest = request.args.get('dest', 'dashboard')
        next_url = ALLOWED_DESTINATIONS.get(dest, '/dashboard')
        return redirect(next_url)

    return render_template('login.html')
```

The user-controlled value is a key (`dashboard`, `settings`), not a URL. The server maps it to a known path. Anything not in the dictionary falls back to `/dashboard`. This is the safest approach when the set of destinations is known in advance — no URL parsing is needed, so there are no edge cases to worry about.

## Other Defenses

| Defense | How it helps |
| --- | --- |
| **Validate scheme and domain** | If full URLs are required, verify that the scheme is `https` and the domain is on a trusted list. |
| **Warn before redirecting** | Display an interstitial page ("You are leaving our site…") before redirecting to external URLs. |
| **Reject backslashes** | Browsers may normalize `\` to `/` in URLs, while server-side parsers may not. These parsing differences can cause unsafe URLs to pass validation on the server but redirect externally in the browser. The `is_safe_redirect` function above already includes this check. |

---

[← Previous: Clickjacking](19_clickjacking.md) | [Next: Flask-WTF →](21_flask_wtf.md)
