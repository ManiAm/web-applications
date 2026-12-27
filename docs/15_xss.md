# Cross-Site Scripting (XSS)

## Overview

Cross-site scripting (XSS) is a vulnerability that lets an attacker inject and run script inside a page that the victim trusts. Once the script executes, it runs with the same permissions as the page's own JavaScript — it can:

- Read and modify the page content (the [DOM](appendix_dom.md)).
- Read cookies accessible to JavaScript (those without the `HttpOnly` flag).
- Read data from `localStorage` and `sessionStorage` belonging to the page's origin.
- Make authenticated requests to the vulnerable website on behalf of the user — the browser automatically attaches session cookies, so the attacker does not need to steal the cookie to abuse the session.
- Send stolen information to the attacker's server.

The core problem is that the browser cannot tell the difference between legitimate scripts written by the developer and malicious scripts injected by an attacker. If untrusted data is inserted into an executable context — such as an HTML element, an event-handler attribute, or a JavaScript string — without appropriate protection, the browser may interpret it as code rather than data.

> **Note:** The name "cross-site scripting" uses the word *site* loosely. Here, a "site" simply means a website — a web application you interact with through a browser. Despite the name, XSS does not require two different websites. It happens when attacker-controlled content runs as script inside a trusted website's security context, so the browser treats it as though it were part of that site's own legitimate code.

## Types of XSS

There are three main forms. Each injects script through a different path.

### 1. Stored (Persistent) XSS

The attacker submits malicious input — for example, a comment containing a `<script>` tag — and the server stores it in the database. Every time another user loads the page, the server includes that stored input in the HTML. The browser parses it and runs the script.

The following diagram shows how a stored XSS attack unfolds:

<img src="../pics/xss-example.png" alt="XSS attack flow: attacker submits script, site stores it, victim's browser executes it" width="700">

1. **Attacker submits malicious input.** The attacker posts a comment containing a `<script>` tag. The script is designed to send the victim's cookies to the attacker's server.

2. **The site stores the input.** The application saves the comment to the database without encoding the special characters. The raw `<script>` tag becomes part of the stored data.

3. **A victim views the page.** Another user opens the comments page. The server retrieves the stored comment and includes it in the HTML response.

4. **The script runs in the trusted page.** The malicious code now executes inside `example.com` with the same permissions as the site's own JavaScript. It reads the victim's cookies and sends them to `evil.com`. From there, the attacker can use the stolen session cookie to impersonate the victim.

Stored XSS is particularly dangerous because the malicious content persists and can affect every visitor who views the page, without the attacker needing to send each victim a specially crafted link.

### 2. Reflected XSS

The attacker builds a URL that contains malicious script in a query parameter — the part of a URL after `?`. When the victim clicks that link, the server reads the parameter and includes it in the response page without encoding it. The browser then executes the script.

Consider a search page that displays "Results for `<user input>`" in the HTML. If the server does not encode the input, the attacker can put a script tag in the search query:

```text
https://example.com/search?q=<script>alert(1)</script>
```

When the victim clicks this link, the server builds an HTML page containing `Results for <script>alert(1)</script>`. The browser sees the `<script>` tag and runs it — just as if the developer had written it.

The key difference from stored XSS is that the malicious input is not saved anywhere. It lives only in the URL. This means the attacker must deliver the crafted link to each victim individually — for example, through a phishing email or a post on another site.

### 3. DOM-Based XSS

In stored and reflected XSS, the server is the problem — it includes untrusted input in the HTML it sends back. DOM-based XSS is different. The HTML the server sends is fine, but the page's own JavaScript reads untrusted data and writes it into the page in an unsafe way.

A URL fragment is the part of a URL after the `#` symbol (for example, `https://example.com/page#hello`). The browser does not send the fragment to the server — it stays in the browser. This means the server never sees the malicious input, and server-side encoding cannot help.

Consider JavaScript that reads the URL fragment and writes it into the page as HTML:

```javascript
// Unsafe: untrusted input is parsed as HTML
document.getElementById("output").innerHTML = decodeURIComponent(window.location.hash.substring(1));
```

If the attacker sends a victim a link like `https://example.com/page#<img src=x onerror="alert(1)">`, the JavaScript reads the fragment, and `innerHTML` inserts it as HTML. The browser sees the `<img>` tag, tries to load a nonexistent image, fails, and runs the `onerror` handler — executing the attacker's script.

> **Note:** Modern browsers do not execute `<script>` tags inserted via `innerHTML`. However, other constructs such as event-handler attributes still work — the `<img src=x onerror="...">` example above is one such construct.

## Flask Example: A Vulnerable App

Before discussing defenses, it helps to see XSS happen in real code. The following Flask app is vulnerable to **stored XSS** — it saves each comment in a list and builds the HTML with an f-string, pasting the user's input directly into the page without any encoding:

```python
from flask import Flask, request

app = Flask(__name__)
comments = []


@app.route("/", methods=["GET", "POST"])
def index():
    if request.method == "POST":
        body = request.form.get("body", "")
        if body:
            comments.append(body)

    items = ""
    for comment in comments:
        items += f"<li>{comment}</li>"

    return f"""
    <!DOCTYPE html>
    <html>
    <body>
      <h1>Comments</h1>
      <form method="POST">
        <input name="body" required>
        <button type="submit">Post</button>
      </form>
      <ul>{items}</ul>
    </body>
    </html>
    """


if __name__ == "__main__":
    app.run(debug=False)
```

Start it and open `http://127.0.0.1:5000`:

```bash
python3 app.py
```

Post a normal comment like `hello` — it appears on the page as expected. Now post `<script>alert("XSS")</script>`. Instead of showing those characters as text, the browser runs the script and an alert box pops up. That is XSS.

The f-string on line `items += f"<li>{comment}</li>"` is the problem. Python's f-strings know nothing about HTML — they paste the value as-is. The resulting HTML contains a real `<script>` tag, so the browser executes it like any other script on the page.

## Defense: Encode Output

The primary defense against XSS is **encoding** (also called **escaping**). It replaces special characters with safe substitutes so the browser displays them as text instead of treating them as markup. For example, in an HTML body:

- `<` becomes `&lt;`
- `>` becomes `&gt;`
- `&` becomes `&amp;`

If a comment contains `<script>alert(1)</script>`, encoding turns it into `&lt;script&gt;alert(1)&lt;/script&gt;`. The visitor still sees the characters `<script>alert(1)</script>` on the page, but the browser's HTML parser does not start a script element — it treats the whole thing as plain text.

Encoding must match the context where the value appears:

| Context | What to use | Example |
| --- | --- | --- |
| HTML body or attribute | HTML encoding | `<` → `&lt;`, `"` → `&quot;` |
| Inside a `<script>` block | JavaScript string encoding | `'` → `\'`, `"` → `\"`, `</` → `<\/` |
| Inside a URL query parameter | URL (percent) encoding | space → `%20`, `&` → `%26` |

Using the wrong type of encoding does not help. For example, HTML-encoding a value and then inserting it into a `<script>` block leaves the JavaScript parser in charge — the HTML entities mean nothing inside JavaScript.

**URL contexts need special attention.** URL encoding alone does not make an arbitrary URL safe. A user-supplied URL like `javascript:alert(1)` placed in an `href` attribute would still execute even after HTML escaping. Applications should validate user-supplied URLs against permitted schemes (`http`, `https`).

### Encoding in Flask / Jinja2

Flask configures Jinja2 to automatically HTML-encode all interpolated values in HTML templates by default (`.html`, `.htm`, `.xml`, `.xhtml`, and `.svg` files). Given a comment whose text is `<script>alert(1)</script>`, this template shows the tags as plain text:

```html
<p>{{ comment }}</p>
```

The generated HTML contains `&lt;script&gt;`, and the browser does not run it. This is the same encoding described above — Jinja2 applies it automatically so you do not have to do it by hand.

**`|safe` and `Markup` bypass encoding.** They tell Jinja that a value is already safe HTML, so it should be inserted without encoding. Use them only for trusted content or content that has already been sanitized. Never apply them to raw, untrusted input:

```html
{# Unsafe when comment is untrusted — the tags are inserted as real HTML. #}
<p>{{ comment|safe }}</p>
```

The same risk applies outside templates. Building a page with a Python f-string and returning it from a view pastes the value into the HTML without encoding — exactly the bug shown in the vulnerable example above. Always prefer `render_template` and let `{{ ... }}` handle the encoding.

**Always quote HTML attributes.** Even with Jinja's encoding, an unquoted attribute can be exploited because the attacker's value can break out of the attribute:

```html
<!-- Unsafe: unquoted attribute -->
<input value={{ username }}>

<!-- Safe: quoted attribute -->
<input value="{{ username }}">
```

**Use `tojson` for JavaScript contexts.** Jinja's HTML encoding is designed for HTML, not JavaScript. When passing data into a `<script>` block, use the `tojson` filter. It serializes the value as a JSON string with proper JavaScript escaping:

```html
<script>
    const username = {{ username | tojson }};
</script>
```

### Flask Example: The Fix

Here is the vulnerable comment app rewritten safely. Instead of an f-string, it uses `render_template_string` with `{{ comment }}`. Jinja2 automatically encodes every value, so the browser displays tags as text rather than executing them:

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)
comments = []

PAGE = """
<!DOCTYPE html>
<html>
<body>
  <h1>Comments</h1>
  <form method="POST">
    <input name="body" required>
    <button type="submit">Post</button>
  </form>
  <ul>
    {% for comment in comments %}
      <li>{{ comment }}</li>
    {% endfor %}
  </ul>
</body>
</html>
"""


@app.route("/", methods=["GET", "POST"])
def index():
    if request.method == "POST":
        body = request.form.get("body", "")
        if not body or len(body) > 500:
            return "Comment is required and must be at most 500 characters.", 400
        comments.append(body)
    return render_template_string(PAGE, comments=comments)


if __name__ == "__main__":
    app.run(debug=False)
```

Start it and open `http://127.0.0.1:5000`:

```bash
python3 app.py
```

Try the same inputs that broke the vulnerable version. Post a normal comment like `hello` — it appears on the page as expected. Now post `<script>alert("XSS")</script>`. This time, no alert box appears. The page shows the literal characters `<script>alert("XSS")</script>` as plain text. Try `<b>hello</b>` as well — the page shows `<b>hello</b>` rather than bold text.

The difference is `{{ comment }}`. Jinja2 automatically encodes the special characters before inserting them into the HTML, so the browser treats them as text, not markup. Replacing `{{ comment }}` with `{{ comment|safe }}` would skip that encoding and render the tags as real HTML — reintroducing the same XSS bug from the vulnerable version.

> **Note:** `render_template_string` is safe here because `PAGE` is a developer-controlled template and the comments are passed separately as data. Never construct the template source itself from untrusted input. The in-memory list is used for demonstration only — a real application would store comments in a database and add [CSRF protection](18_csrf.md).

## Other Defenses

Encoding is the primary defense. The measures below play supporting roles — they either reduce the attack surface or limit the damage if an encoding bug slips through.

### Validate Input

Validation checks that a value is acceptable and rejects it when it is not. The value is not rewritten.

A comment form might require a non-empty body of at most 500 characters. A display name might be limited to letters, digits, and spaces. A failed check means the request is rejected.

Validation is useful, but it is not an XSS defense on its own. A comment can satisfy the length rule and still contain a `<script>` tag. The browser decides what is code when it parses HTML — a check you run before storing the comment does not change that.

### Sanitize HTML

Sometimes an application needs to let users write *some* HTML — for example, a rich-text editor that allows `<p>`, `<strong>`, and `<em>` for formatting, but must block dangerous tags like `<script>`. Encoding would destroy the formatting by turning all tags into visible text, and validation would reject the input entirely. Sanitization solves this.

A sanitizer parses the HTML and keeps only the tags and attributes that appear on an **allow-list** — everything else is removed. For example, given this input:

```html
<p>Great post!</p><script>alert("XSS")</script>
```

A sanitizer configured to allow only `<p>` would produce:

```html
<p>Great post!</p>
```

The `<script>` tag is stripped, but the `<p>` tag is preserved as real HTML.

**Do not build your own sanitizer** with a regular expression or a simple search for `<script>`. Attackers have many ways to bypass naive filters — event-handler attributes like `onerror` and `onload`, unusual character encodings, and deeply nested markup can all slip through. Use a maintained HTML sanitizer library (such as [nh3](https://github.com/messense/nh3) for Python) and allow only the tags and attributes the application actually needs.

> **Note:** Sanitizing HTML does not make a value safe to concatenate into a SQL statement. That problem is [SQL injection](16_sql_injection.md), and the fix there is a parameterized query.

### Content Security Policy (CSP)

CSP is a response header that tells the browser which scripts it is allowed to run. A strict CSP can block unauthorized inline scripts, so even if an attacker injects a `<script>` tag, the browser refuses to execute it. CSP can also selectively allow specific inline scripts through nonces or hashes. CSP is covered in detail in [Flask-Talisman](22_flask_talisman.md).

### `HttpOnly` Cookies

Setting the `HttpOnly` flag on a session cookie prevents JavaScript from reading its value through `document.cookie`. This reduces the risk of session cookie theft through XSS. However, it does not fully neutralize XSS — malicious JavaScript can still make authenticated requests on behalf of the user because the browser automatically attaches session cookies to those requests. This flag is covered in [Cookies](07_cookies.md) and in [HTTP Cookies](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/13-http-cookies.md#4-secure-and-httponly).

None of these measures replaces encoding. They are defense-in-depth layers — additional walls behind the primary defense.

## Client-Side Considerations

On the client side, `innerHTML` has the same effect as Jinja's `|safe` — it inserts a string as HTML, and the browser parses any markup in it:

```javascript
// Unsafe: untrusted input is parsed as HTML,
// potentially allowing malicious JavaScript execution
element.innerHTML = userInput;
```

Use `textContent` instead — it inserts the string as plain text, and the browser does not parse tags:

```javascript
// Safe: tags are displayed as text, not executed
element.textContent = userInput;
```

The parallel between server-side rendering (Jinja2) and client-side rendering (JavaScript) is straightforward:

| Server-side (Jinja2) | Client-side (JavaScript) | Effect |
| --- | --- | --- |
| `{{ comment }}` | `element.textContent = comment` | Escapes HTML — text is displayed, not executed |
| `{{ comment\|safe }}` | `element.innerHTML = comment` | HTML is parsed — untrusted input can introduce XSS |

---

[← Previous: Same-Origin Policy and CORS](14_same_origin_policy.md) | [Next: SQL Injection →](16_sql_injection.md)
