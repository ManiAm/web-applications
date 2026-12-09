# Introduction

The [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) series covered the layers underneath — web servers, gateway interfaces, application servers, reverse proxies, load balancers, and TLS. It ended with two overview topics: [Web Apps vs Services](https://github.com/ManiAm/web-infrastructure/blob/master/docs/29_web_apps_vs_services.md), which distinguished user-facing applications from programmatic APIs, and [Web Frameworks](https://github.com/ManiAm/web-infrastructure/blob/master/docs/30_web_frameworks.md), which surveyed the frameworks developers use to build both.

This project picks up where that survey left off. The focus is **web applications** — software that users interact with through a browser.

## Front End and Back End

A web application has two sides. The **front end** (also called the **client side**) is what runs in the browser — the page the user sees and interacts with. The three core front-end technologies are:

- **HTML** — defines the structure and content of the page
- **CSS** — controls presentation: layout, colors, fonts, spacing
- **JavaScript** — adds interactivity and dynamic behavior

These are **client-side technologies** — the browser parses HTML for structure, applies CSS for styling, and executes JavaScript for interactivity, all running locally on the user's machine.

The **back end** (also called the **server side**) is what runs on the server. It receives HTTP requests, executes application logic, queries databases, manages sessions, enforces security, and returns responses — typically HTML pages or JSON data. Back-end languages include Python, Java, Ruby, PHP, C#, and Go, typically used through a web framework.

This series covers the **back end** — specifically, what the server does when it delivers a web application: routing requests to code, setting cookies, managing sessions, authenticating users, and defending against attacks. The HTML in the examples is minimal, just enough to render a page. Front-end topics such as CSS layout, JavaScript frameworks (React, Vue, Angular), and client-side rendering are outside the scope.

## Why Python

Python is widely used for web development because of its readable syntax, large standard library, and mature ecosystem. Its web frameworks range from minimal toolkits to full-featured platforms, making it a practical choice for learning how web applications work from the inside. The examples in this series use Python throughout.

## Python Web Frameworks

A web framework provides the scaffolding for a web application. Depending on the framework, that can include:

- **Routing** — mapping URLs (like `/users` or `/products/123`) to the code that handles each request
- **Request handling** — processing incoming HTTP requests and producing responses
- **Templating** — generating HTML pages dynamically by inserting data into reusable page layouts
- **Authentication** — verifying user identity through login, sessions, or tokens
- **Database integration** — connecting to and querying databases

Python has several web frameworks, each with a different scope and philosophy. Frameworks vary in how much they include out of the box. A **full-stack** framework ships with most of what an application needs — database access, authentication, templating, and administration tools. A **micro-framework** provides just the essentials — routing and request handling — and lets the developer add everything else through extensions. An **API-first** framework is optimized for building programmatic interfaces (JSON endpoints) rather than browser-rendered pages.

| Framework | Year | Type            | Description |
|-----------|------|-----------------|-------------|
| Django    | 2005 | Full-stack      | Batteries-included framework with ORM, admin, authentication, and templating |
| Bottle    | 2009 | Micro-framework | Single-file framework with no dependencies beyond the standard library |
| Pyramid   | 2010 | Flexible        | Extensible framework with no default ORM or template engine; originated as repoze.bfg in 2008 |
| Flask     | 2010 | Micro-framework | Lightweight core with an extensive extension ecosystem |
| FastAPI   | 2018 | API-first       | ASGI framework built on Starlette and Pydantic |

### Django

Django originated at the Lawrence Journal-World newspaper in Lawrence, Kansas. In 2003, Adrian Holovaty and Simon Willison began building internal tools for the newsroom, which needed to deliver web applications on tight deadlines. The team created a framework that handled the repetitive parts — URL routing, database access, templating, form validation, and administration — out of the box. It was released as open-source software in 2005, with Jacob Kaplan-Moss joining Holovaty as a lead developer of the public project.

The result is a "batteries-included" framework. Django ships with its own ORM (Object-Relational Mapper), a template engine, an authentication system, and an automatic admin interface that generates a management UI from model definitions. Its philosophy is "don't repeat yourself" — common patterns are built in so developers write application logic rather than infrastructure code.

Django is well suited to content-heavy and database-driven sites. It has been used by organizations such as Instagram, Pinterest, Mozilla, and the Washington Post.

### Bottle

Bottle was created by Marcel Hellkamp in 2009 as a fast and simple micro-framework. Its defining feature is that the entire framework is a single Python file with no dependencies outside the standard library.

Despite its size, Bottle includes routing, templates (using its own SimpleTemplate engine), request and response handling, and a built-in development server. It supports plugins for database integration and other features, but the core remains deliberately minimal.

Bottle is a natural choice for small utilities, prototypes, and APIs where adding a larger framework would be unnecessary overhead.

### Pyramid

Pyramid traces its lineage through two earlier projects. Zope, one of the first Python web frameworks (1999), was powerful but complex. Repoze.bfg, created by Chris McDonough and first released in 2008, took the best ideas from Zope — traversal, security policies, extensible configuration — and rebuilt them in a lightweight package. In 2010 the Repoze.bfg and Pylons communities merged, and the framework was renamed Pyramid under the Pylons Project. Pyramid 1.0 was released in 2011.

Pyramid makes very few decisions for the developer. It has no default ORM, no default template engine, and no built-in admin panel. Instead, it provides a flexible core with URL dispatch and traversal, a powerful permission system, and clean extensibility points. Developers choose their own database layer (SQLAlchemy, for example) and template engine (Jinja2, Mako, or Chameleon).

This makes Pyramid a good fit for applications that do not follow the standard "models + templates + admin" pattern, or for teams that need fine-grained control over every component.

### Flask

Flask was created by Armin Ronacher in 2010. It started as an April Fools' joke that combined two libraries Ronacher had already written — **Werkzeug** (a WSGI toolkit) and **Jinja2** (a template engine) — into a single package. The joke turned out to be useful, and Flask quickly grew into one of the most popular Python web frameworks.

Flask provides routing, request and response handling, templating (via Jinja2), cookie handling, signed sessions, and a built-in development server. It intentionally leaves out features like database integration, form validation, and authentication — those are available through extensions (Flask-SQLAlchemy, Flask-Login, Flask-WTF, and many others), so developers add only what a project requires.

### FastAPI

FastAPI was created by Sebastián Ramírez in 2018. It builds on two underlying libraries: **Starlette** (an ASGI framework for async request handling) and **Pydantic** (a data validation library that uses Python type hints).

FastAPI's defining feature is its use of standard Python type annotations to declare request parameters, request bodies, and response models. The framework uses these declarations to validate incoming data, serialize responses, and automatically generate OpenAPI documentation with interactive interfaces (Swagger UI and ReDoc) — all without additional configuration.

Because it is built on ASGI rather than WSGI, FastAPI supports `async` and `await` natively, making it well suited for I/O-bound workloads such as calling external APIs, querying databases asynchronously, or handling WebSocket connections. FastAPI is primarily designed for building web APIs rather than server-rendered HTML applications, though it can serve templates with Jinja2 when needed.

## Flask vs FastAPI

Flask and FastAPI are two widely used lightweight Python web frameworks, but they emphasize different use cases.

| Feature | Flask | FastAPI |
|---------|-------|---------|
| Released | 2010 | 2018 |
| Primary focus | Web applications and APIs | API-first backend services |
| Server interface | WSGI (Web Server Gateway Interface) | ASGI (Asynchronous Server Gateway Interface) |
| Execution model | Synchronous by default; supports async views | Native async support; also supports synchronous handlers |
| Underlying libraries | Werkzeug, Jinja2 | Starlette, Pydantic |
| Performance | Suitable for typical web workloads | Well suited for highly concurrent, nonblocking I/O |
| Data validation | Manual or via extensions | Automatic for declared data types and models |
| Python type hints | Optional | Integral to the framework |
| OpenAPI / Swagger UI | Requires extensions | Built-in |
| Dependency injection | Not built-in | Built-in |
| WebSocket support | Requires extensions | Native |
| HTML templating | Built-in (Jinja2) | Supported through Starlette/Jinja2 |
| Session support | Built-in signed-cookie sessions | Available through Starlette middleware |
| Ecosystem | Mature and extensive | Extensive and API-focused |
| Production servers | Gunicorn, uWSGI, Waitress | Uvicorn, Hypercorn, Gunicorn with ASGI workers |

FastAPI is the stronger choice for API-first services — JSON endpoints with typed request and response models, automatic documentation, and async I/O. FastAPI is covered in the [Web Services](https://github.com/ManiAm/web-services) project.

But this series is about **web applications** — server-rendered HTML pages viewed in a browser, where the server sets cookies, manages sessions, authenticates users through login forms, and defends against browser-based attacks. That is Flask's native model, and several of its design choices align directly with the topics covered here:

- **Sessions are built in.** Flask provides a dictionary-like session object through `flask.session`. By default, session data is stored in a client-side cookie that is cryptographically signed using the application's `SECRET_KEY`. The data is signed, not encrypted — users can read the contents but cannot modify them without invalidating the signature. FastAPI supports cookie-based sessions through Starlette's `SessionMiddleware`.

- **HTML templating is built in.** Flask integrates Jinja2 as its default template engine and enables automatic HTML escaping for HTML templates, which helps prevent certain types of XSS attacks. (Standalone Jinja2 does not enable auto-escaping by default; Flask configures it.) FastAPI also supports Jinja2 templating, but HTML rendering is not its primary focus.

- **No automatic CSRF protection.** Flask does not include built-in CSRF defenses, which lets the series demonstrate the vulnerability before adding protection. CSRF exploits work because browsers automatically attach cookies to every request to a site; applications that rely on cookies for authentication are therefore susceptible. API-first applications that use bearer tokens in the `Authorization` header are generally not vulnerable, since the browser does not attach those tokens automatically. This distinction depends on the authentication mechanism, not the framework — both Flask and FastAPI can implement either approach.

- **Synchronous execution is simpler.** The topics in this series — cookies, sessions, login — do not require asynchronous I/O. Flask's synchronous model avoids introducing `async` and `await` when the subject is something else entirely. (Flask does support async views since version 2.0, but its WSGI foundation differs from FastAPI's ASGI event loop.)

- **WSGI aligns with the previous series.** Flask can be deployed using Gunicorn's traditional WSGI workers, which were already covered in the [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) series. FastAPI is an ASGI application typically deployed using Uvicorn or another ASGI-compatible server, introducing a different application-server interface and concurrency model.

The concepts themselves — cookies, sessions, authentication, CSRF, XSS, SQL injection — are framework-independent. Once understood through Flask, they apply equally to FastAPI, Django, Express, or any other web framework.

---

[Next: Deployment →](02_deployment.md)
