# Flask-WTF

Flask-WTF is a Flask extension for building and processing HTML forms. It wraps **WTForms** — a standalone Python form library — and adds Flask-specific features like session-based CSRF protection.

Instead of writing raw HTML `<input>` tags, reading `request.form`, and validating each field by hand, you define a Python class that describes the form once. Flask-WTF uses that class to render the HTML, validate the submitted data, and protect against [CSRF](18_csrf.md) — all automatically.

It provides:

- **Form classes** that define fields and validation rules in Python.
- **Server-side validation** with clear error messages.
- **Automatic CSRF protection** on every form — the same defense built manually in [chapter 18](18_csrf.md), but handled for you.

## Installation

```bash
pip install Flask-WTF
```

Flask-WTF requires a secret key (which Flask already needs for sessions):

```python
app.secret_key = 'your-secret-key'
```

## Defining a Form

A form is a Python class that lists its fields and their rules:

```python
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, SubmitField
from wtforms.validators import DataRequired, Email, Length

class LoginForm(FlaskForm):
    username = StringField('Username', validators=[DataRequired(), Length(min=3, max=80)])
    password = PasswordField('Password', validators=[DataRequired()])
    submit = SubmitField('Log In')
```

Each field becomes an HTML input. **Validators** are rules that the data must pass — `DataRequired()` means the field cannot be empty, `Length(min=3, max=80)` enforces a size range.

## Using the Form in a Route

```python
from flask import Flask, render_template, redirect, url_for

app = Flask(__name__)
app.secret_key = 'your-secret-key'

@app.route('/login', methods=['GET', 'POST'])
def login():
    form = LoginForm()
    if form.validate_on_submit():
        username = form.username.data
        password = form.password.data
        # Check credentials here
        return redirect(url_for('dashboard'))
    return render_template('login.html', form=form)
```

`form.validate_on_submit()` returns `True` only when:
1. The request method is POST (or PUT/PATCH).
2. The CSRF token is valid.
3. All field validators pass.

If any check fails, the form is redisplayed with error messages.

## Rendering the Form in a Template

`templates/login.html`:

```html
<form method="post">
    {{ form.hidden_tag() }}

    <p>
        {{ form.username.label }}<br>
        {{ form.username() }}
        {% for error in form.username.errors %}
            <span style="color: red;">{{ error }}</span>
        {% endfor %}
    </p>

    <p>
        {{ form.password.label }}<br>
        {{ form.password() }}
        {% for error in form.password.errors %}
            <span style="color: red;">{{ error }}</span>
        {% endfor %}
    </p>

    {{ form.submit() }}
</form>
```

`{{ form.hidden_tag() }}` renders any hidden fields the form needs — most importantly the CSRF token.

## How CSRF Protection Works

Behind the scenes, `{{ form.hidden_tag() }}` inserts a hidden field like this:

```html
<input type="hidden" name="csrf_token" value="IjZhNmU...">
```

When the form is submitted, `form.validate_on_submit()` checks that this token matches the one stored in the session. If it does not match — for example, because the request came from a different site — validation fails and the form is redisplayed. This is the same Synchronizer Token Pattern described in [chapter 18](18_csrf.md), but Flask-WTF handles token generation and validation for you.

## Common Field Types

| WTForms Field | HTML Result |
|--------------|-------------|
| `StringField` | `<input type="text">` |
| `PasswordField` | `<input type="password">` |
| `EmailField` | `<input type="email">` |
| `IntegerField` | `<input type="number">` |
| `TextAreaField` | `<textarea>` |
| `BooleanField` | `<input type="checkbox">` |
| `SelectField` | `<select>` dropdown |
| `SubmitField` | `<input type="submit">` |

## Common Validators

| Validator | What it checks |
|-----------|---------------|
| `DataRequired()` | Field is not empty |
| `Length(min, max)` | String length is within range |
| `Email()` | Value looks like an email address |
| `EqualTo('field')` | Value matches another field (useful for "confirm password") |
| `NumberRange(min, max)` | Number is within range |
| `Optional()` | Field is allowed to be empty |

## How It Compares to the Manual Approach

| Manual (ch 18) | Flask-WTF |
|-----------------|-----------|
| Generate CSRF token yourself | Automatic via `{{ form.hidden_tag() }}` |
| Validate token in every route | `form.validate_on_submit()` checks it |
| Check each field manually (`if not username:`) | Validators declared on the field class |
| Build error messages yourself | `form.field.errors` list is populated automatically |
| Write raw HTML inputs | Form fields render themselves |

For small prototypes, manual forms work fine. For any application with more than a couple of forms, Flask-WTF saves time and reduces the chance of forgetting a validation check or a CSRF token.

---

[← Previous: Open Redirect](20_open_redirect.md) | [Next: Flask-Talisman →](22_flask_talisman.md)
