# Jinja2 Templating

## What Is Templating?

A web application needs to display different content for different users — a dashboard shows each person's data, a product page shows whichever item was requested. Generating these pages requires combining a fixed HTML structure with variable data. This is what a **template engine** does.

A **template** is a text file — typically HTML — with placeholders where dynamic values will be inserted. The template engine reads the file, substitutes data into the placeholders, and produces the final HTML that is sent to the browser. For example, a template containing `Hello, {{ name }}!` processed with the value `name='Alice'` produces `Hello, Alice!`.

Without a template engine, HTML must be built as strings directly in Python code:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    title = "My Page"
    items = ["Apple", "Banana", "Cherry"]

    html = "<html><head><title>" + title + "</title></head><body>"
    html += "<h1>Welcome to " + title + "</h1>"
    html += "<ul>"
    for item in items:
        html += "<li>" + item + "</li>"
    html += "</ul>"
    html += "</body></html>"

    return html
```

That approach works for simple pages but has clear limitations:

- **No separation of concerns** — HTML markup is mixed with Python logic, making both harder to read and maintain.
- **No reuse** — shared elements like headers and footers must be duplicated in every route.
- **No structured dynamic data** — inserting variables requires string concatenation or f-strings, which becomes error-prone as pages grow.
- **No automatic escaping** — user-supplied data must be manually escaped to prevent security vulnerabilities like [cross-site scripting (XSS)](15_xss.md).

A template engine addresses all of these by providing a structured, safe way to combine HTML with dynamic data — typically by placing templates in separate files.

## Python Template Engines

Python has several template engines, each with a different design:

- **Django Templates** (2005) — a deliberately restricted tag-and-filter language built into Django. Extensible through custom template tags.

- **Mako** (2006) — compiles templates into Python modules and allows embedded Python code. Can be integrated with Pyramid through the `pyramid_mako` package.

- **Chameleon** (2008) — uses HTML/XML attribute-based syntax (TAL). Associated with Pyramid and Zope.

- **Jinja2** (2008) — supports Python-like expressions, template inheritance, macros, filters, and compiled output. Created by Armin Ronacher and inspired by Django Templates.

Despite their syntactic differences, all template engines follow the same general pattern: the application gathers data, passes it to the engine along with a template, and the engine produces the final HTML before the response is sent to the browser.

Flask uses **Jinja2** as its default template engine, and that is what this section covers.

## Inline Templates

Before moving to template files, Flask provides `render_template_string`, which processes an HTML string through Jinja2 directly in Python code:

```python
from flask import Flask, render_template_string

app = Flask(__name__)

@app.route('/')
def home():
    return render_template_string('<h1>Hello, {{ name }}!</h1>', name='Alice')
```

This is more powerful than returning a raw HTML string because Jinja2 supports placeholders, loops, and conditionals. However, embedding HTML inside Python code becomes unmanageable as pages grow. Real web applications separate HTML into **template files** — standalone `.html` files that the application loads and renders with data.

> **Security note:** Never insert user input directly into the template string itself — for example, by using string concatenation or f-strings to build the template. If you do, an attacker can craft input that Jinja2 interprets as template code, allowing them to execute arbitrary commands on the server. This is called **Server-Side Template Injection (SSTI)**, and auto-escaping does not prevent it.
>
> ```python
> # Dangerous — user input becomes part of the template source
> return render_template_string('<h1>Hello, ' + name + '!</h1>')
>
> # Safe — user input is passed as a variable, not as template code
> return render_template_string('<h1>Hello, {{ name }}!</h1>', name=name)
> ```
>
> The safe version keeps user input separate from the template. Jinja2 treats `name` as data to display, never as instructions to execute.

## Template Files

By default, Flask looks for templates in a `templates/` directory under the application's root path. For a single-file application, this is the directory containing `app.py`:

```text
project/
├── app.py
└── templates/
    └── home.html
```

`templates/home.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ heading }}</h1>
    <p>Welcome, {{ name }}.</p>
</body>
</html>
```

`app.py`:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('home.html', title='Home', heading='Dashboard', name='Alice')
```

`render_template` loads the file from `templates/`, replaces the `{{ }}` placeholders with the values passed as keyword arguments, and returns the resulting HTML string.

<img src="../pics/template.png" alt="segment" width="600">

## Variables

Jinja2 uses double curly braces to output a value:

```html
<p>Hello, {{ username }}.</p>
```

The value is typically supplied through keyword arguments passed to `render_template`. If a directly referenced variable is not provided, Jinja2 renders an empty string by default. However, accessing an attribute or key on an undefined variable (such as `{{ x.name }}` when `x` was not passed) raises an error.

You can access attributes and dictionary keys with dot notation:

```html
<p>{{ user.name }}</p>
<p>{{ user.email }}</p>
```

## Control Structures

Jinja2 uses `{% %}` tags for logic such as conditionals and loops. These tags control which parts of the template are rendered and how many times.

### Conditionals

The `{% if %}` tag checks a condition and renders the enclosed HTML only when it is true. The `{% else %}` block provides fallback content when the condition is false:

```html
{% if user %}
    <p>Logged in as {{ user.name }}.</p>
{% else %}
    <p>Not logged in.</p>
{% endif %}
```

### Loops

The `{% for %}` tag repeats a block of HTML once for each item in a list. Here, every element in `items` becomes an `<li>`:

```html
<ul>
{% for item in items %}
    <li>{{ item }}</li>
{% endfor %}
</ul>
```

Jinja2 provides a special `loop` variable inside `{% for %}` blocks. For example, `loop.index` gives the current iteration number, starting at 1:

```html
<ul>
{% for product in products %}
    <li>{{ loop.index }}. {{ product.name }} — ${{ product.price }}</li>
{% endfor %}
</ul>
```

## Filters

Filters transform a value before it is rendered. They are applied with the pipe (`|`) character:

```html
<p>{{ username|upper }}</p>
<p>{{ description|truncate(100) }}</p>
<p>{{ price|round(2) }}</p>
```

Common built-in filters:

| Filter | Effect |
|--------|--------|
| `upper` | Converts to uppercase |
| `lower` | Converts to lowercase |
| `title` | Capitalizes each word |
| `trim` | Removes leading and trailing whitespace |
| `truncate(n)` | Shortens long strings to approximately `n` characters, appending an ellipsis |
| `default(value)` | Uses `value` if the variable is undefined |
| `length` | Returns the number of items |
| `safe` | Marks the value as safe HTML (disables auto-escaping for that value) |

The `safe` filter is discussed further in the Auto-Escaping section below and in [Cross-Site Scripting (XSS)](15_xss.md).

## Template Inheritance

Most pages on a site share the same header, navigation, and footer. Copying this shared markup into every template would create duplication. Template inheritance solves this by letting you define a **base template** with the shared layout and **named blocks** (`{% block name %}...{% endblock %}`) that mark the sections each page can customize. A **child template** extends the base and overrides only the blocks it needs.

`templates/base.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My App{% endblock %}</title>
</head>
<body>
    <nav>
        <a href="/">Home</a> |
        <a href="/about">About</a>
    </nav>
    <main>
        {% block content %}{% endblock %}
    </main>
    <footer>
        <p>&copy; 2025 My App</p>
    </footer>
</body>
</html>
```

`templates/home.html`:

```html
{% extends "base.html" %}

{% block title %}Home{% endblock %}

{% block content %}
    <h1>Welcome</h1>
    <p>This is the home page.</p>
{% endblock %}
```

`templates/about.html`:

```html
{% extends "base.html" %}

{% block title %}About{% endblock %}

{% block content %}
    <h1>About</h1>
    <p>This is a Flask application.</p>
{% endblock %}
```

`{% extends "base.html" %}` tells Jinja2 to start from the base template. Each `{% block %}` in the child replaces the corresponding block in the base. Everything outside the blocks — the `<nav>`, the `<footer>` — is inherited unchanged.

## Auto-Escaping

When a user submits data — such as a comment or a username — that data might contain characters that have special meaning in HTML. For example, `<` and `>` are used to create HTML tags. If a malicious user submits `<script>alert('xss')</script>` as their name, the browser could execute that JavaScript code instead of displaying it as text. This type of attack is called **[cross-site scripting (XSS)](15_xss.md)**.

**Auto-escaping** is Jinja2's built-in defense against this. It automatically converts special characters into harmless text before inserting them into the page:

| Character | Escaped as |
|-----------|-----------|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&#34;` |
| `'` | `&#39;` |

So if someone submits `<script>alert('xss')</script>`, Jinja2 turns it into:

```html
<p>&lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt;</p>
```

The browser now displays the text literally — it sees escaped characters, not a real `<script>` tag, so nothing gets executed.

Flask enables auto-escaping by default for templates ending in `.html`, `.htm`, `.xml`, `.xhtml`, and `.svg`, as well as for `render_template_string()`. You do not need to do anything to turn it on.

> **Note:** Auto-escaping protects against the most common form of XSS, but it does not cover every case — for example, placing dynamic values inside JavaScript, URLs, or CSS requires additional precautions. See [Cross-Site Scripting (XSS)](15_xss.md) for the full picture.

### The `|safe` filter

Sometimes you *want* to insert actual HTML — for example, content from a rich text editor that you have already validated. The `|safe` filter tells Jinja2 to skip escaping for that value:

```html
{{ trusted_html|safe }}
```

**Be careful:** `|safe` does not check or clean the HTML — it simply passes it through unchanged. If you mark untrusted input as `safe`, you are turning off the protection and opening the door to [XSS](15_xss.md). Only use `|safe` on content you fully control or have already sanitized.

---

[← Previous: Python Flask](03_python_flask.md) | [Next: Flask Configuration →](05_flask_configuration.md)
