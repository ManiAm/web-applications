# Web Applications

A guide to web applications — how browser-facing software is structured, how a Python framework serves it, and how cookies, sessions, login, and browser security keep that experience working.

> **Looking for the servers underneath?** This project focuses on the *application* layer — the code and browser mechanisms that sit on top of HTTP. For web servers, gateway interfaces, reverse proxies, and load balancers, see [Web Infrastructure](https://github.com/ManiAm/web-infrastructure). For programmatic APIs, see [Web Services](https://github.com/ManiAm/web-services). The protocol itself (methods, headers, status codes, caching, cookies) is covered in [Hypertext Transfer Protocol](https://github.com/ManiAm/hypertext-transfer-protocol).

## Foundations

| # | Topic | Description |
|----|-------|-------------|
| 01 | [Introduction](docs/01_introduction.md) | Web applications, Python web frameworks, and the scope of this series |
| 02 | [Deployment](docs/02_deployment.md) | Production architecture (CDN, reverse proxy, application server) and Flask's development server |

## Flask Fundamentals

| # | Topic | Description |
|----|-------|-------------|
| 03 | [Python Flask](docs/03_python_flask.md) | Routes, host and port, debug mode, error responses, the Flask CLI, and threaded mode |
| 04 | [Jinja2 Templating](docs/04_templates.md) | Variables, control structures, filters, template inheritance, and auto-escaping |
| 05 | [Flask Configuration](docs/05_flask_configuration.md) | `app.config`, environment variables, `.env` files, and keeping secrets out of source code |
| 06 | [Flask Extensions](docs/06_flask_extensions.md) | Flask's extension ecosystem, how extensions work, and a survey of popular extensions |

## Cookies and Sessions

| # | Topic | Description |
|----|-------|-------------|
| 07 | [Cookies](docs/07_cookies.md) | How `Set-Cookie` keeps state in a stateless protocol, cookie flags, Flask cookies, and client-side access |
| 08 | [Sessions](docs/08_sessions.md) | Client-side and server-side session models, Flask's signed cookies, and Flask-Session |

## Database Integration

| # | Topic | Description |
|----|-------|-------------|
| 09 | [Database Integration](docs/09_database.md) | SQLite, raw queries with parameterized placeholders, and Flask-SQLAlchemy ORM |
| 10 | [Flask-Migrate](docs/10_flask_migrate.md) | Database schema migrations with Alembic, without losing data |

## Authentication

| # | Topic | Description |
|----|-------|-------------|
| 11 | [Flask-Login](docs/11_flask_login.md) | Browser login flow and session management with Flask-Login |
| 12 | [Flask-Bcrypt](docs/12_flask_bcrypt.md) | Secure password hashing with bcrypt |
| 13 | [Flask-Mail](docs/13_flask_mail.md) | Email sending for password resets and account verification |

## Security

### Browser Security Model

| # | Topic | Description |
|----|-------|-------------|
| 14 | [Same-Origin Policy and CORS](docs/14_same_origin_policy.md) | The browser's foundational security rule and how servers opt in with CORS |

### Injection Attacks

| # | Topic | Description |
|----|-------|-------------|
| 15 | [Cross-Site Scripting (XSS)](docs/15_xss.md) | Injecting malicious script into a trusted page — encoding output and sanitizing HTML |
| 16 | [SQL Injection](docs/16_sql_injection.md) | Injecting code into a database query — parameterized queries and input validation |

### Session Cookie Attacks

| # | Topic | Description |
|----|-------|-------------|
| 17 | [Session Attacks](docs/17_session_attacks.md) | Session hijacking and session fixation — how attackers steal or plant session IDs |
| 18 | [Cross-Site Request Forgery (CSRF)](docs/18_csrf.md) | Forging authenticated requests from a malicious page, and how backends stop it |

### Framing and Redirect Attacks

| # | Topic | Description |
|----|-------|-------------|
| 19 | [Clickjacking](docs/19_clickjacking.md) | UI redressing attacks and how `frame-ancestors` and `X-Frame-Options` prevent them |
| 20 | [Open Redirect](docs/20_open_redirect.md) | Unvalidated redirects, phishing risks, and how to allowlist safe destinations |

### Flask Security Extensions

| # | Topic | Description |
|----|-------|-------------|
| 21 | [Flask-WTF](docs/21_flask_wtf.md) | Form handling and automatic CSRF protection with WTForms |
| 22 | [Flask-Talisman](docs/22_flask_talisman.md) | Security headers, Content Security Policy, and HTTPS enforcement |
| 23 | [Flask-Limiter](docs/23_flask_limiter.md) | Rate limiting to defend against brute-force attacks and abuse |
