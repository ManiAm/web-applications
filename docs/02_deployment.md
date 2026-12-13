# Deployment

A Flask application can run in two very different environments: a production deployment that serves real users, and a local development server used while writing and testing code. This section describes both and explains why this series uses the development server throughout.

## Production

In production, a Flask application runs under a production-grade WSGI server such as Gunicorn. In a typical deployment, the application server sits behind a reverse proxy and, optionally, a CDN. Each layer serves a specific purpose.

<img src="../pics/flask-production.png" alt="segment" width="900">

### CDN (Content Delivery Network)

A CDN is a geographically distributed network of servers, called **edge servers**, located in data centers around the world. When a user makes a request, the CDN directs it to a suitable edge server — typically one that is nearby in terms of network latency — rather than sending it directly to the origin.

Edge servers cache eligible responses — commonly static content such as images, stylesheets, JavaScript files, and fonts — according to HTTP caching rules and CDN configuration. Cached responses are served locally without reaching the origin, which reduces latency for the user and offloads traffic from the backend.

If the requested content is not in the edge cache (a **cache miss**), the CDN forwards the request to the origin.

> CDNs are covered in [Content Delivery Networks](https://github.com/ManiAm/web-infrastructure/blob/master/docs/28_cdn.md) in the Web Infrastructure series.

### Reverse Proxy

The reverse proxy is the entry point to the origin infrastructure. Based on its configuration, it can handle several responsibilities:

- **Static file serving** — serves static assets (images, CSS, JavaScript) directly from disk, without involving the application server
- **Request forwarding** — passes requests for dynamic content to the application server
- **Load balancing** — distributes requests across multiple application server instances
- **TLS termination** — handles TLS connections and decrypts incoming HTTPS traffic, allowing requests to be forwarded to backend services over HTTP or re-encrypted HTTPS
- **Buffering** — absorbs slow client connections so the application server is not held up waiting for data to arrive or be sent

> Reverse proxies are covered in [Reverse Proxy](https://github.com/ManiAm/web-infrastructure/blob/master/docs/15_reverse_proxy.md) in the Web Infrastructure series.

### Application Server

The application server — commonly **Gunicorn** — hosts and executes the Flask application. It implements WSGI (Web Server Gateway Interface), the standard Python interface between a web application and its hosting server. WSGI is a Python programming interface, not a network protocol — Gunicorn invokes Flask through Python function calls.

Gunicorn uses a **pre-fork worker model**: a master process creates and manages multiple worker processes, each running an instance of the Flask application. The workers accept incoming connections directly from a shared listening socket and invoke the Flask application through WSGI. The master process manages the worker lifecycle — starting, monitoring, and restarting workers — but does not handle or dispatch individual requests. Multiple workers allow the application to handle multiple requests concurrently.

> Gunicorn's worker model, worker types, and configuration are covered in [Gunicorn](https://github.com/ManiAm/web-infrastructure/blob/master/docs/12_gunicorn.md) in the Web Infrastructure series.

### Request Flow

Putting it all together, here is how a request travels through a production deployment:

1. The user's browser sends a request (for example, `https://example.com/dashboard`).
2. DNS resolution and CDN routing direct the request to a suitable **CDN edge server**.
3. If the edge server has a cached copy of the response, it returns it immediately. The origin is never contacted.
4. On a cache miss, the CDN forwards the request to the **reverse proxy** at the origin.
5. Based on its routing configuration, the reverse proxy either serves a static file directly or forwards the request to the **application server**.
6. A **Gunicorn worker** accepts the connection, processes the HTTP request, and invokes the Flask application through WSGI. Flask matches the request to a route, executes the corresponding handler, and constructs a response.
7. The response travels back through the same chain: Gunicorn → reverse proxy → CDN → browser.

Not every deployment includes a CDN. Smaller applications often run with just a reverse proxy and an application server.

> The architecture is covered in detail in the [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) series. This series focuses on what happens inside Flask — the application logic that runs in step 6.

## Development

For local development, Flask provides a built-in HTTP server powered by **Werkzeug**.

<img src="../pics/flask-dev.png" alt="segment" width="800">

It requires no reverse proxy, no application server, and no configuration files — just run the application:

```python
app.run()
```

or from the terminal:

```bash
flask run
```

This starts a lightweight server suitable for writing and testing code locally. It is not suitable for production use.

> The development server also supports a **debug mode**. Debug mode is covered in [Python Flask](03_python_flask.md).

### Why Not Use It in Production?

Werkzeug's own documentation states: *"Do not use the development server when deploying to production. It is not designed to be particularly efficient, stable, or secure."* Specifically:

- **Performance** — not optimized for high-throughput production workloads
- **Security** — not intended to withstand exposure to untrusted production traffic
- **Reliability** — not designed to provide production-grade stability and resilience
- **Process management** — lacks the worker lifecycle management provided by servers such as Gunicorn

### Why This Series Uses It

For this series, the development server is the right choice. The focus is on application-level concepts — cookies, sessions, authentication, security — not on deployment infrastructure. Running `flask run` or `app.run()` keeps the examples simple and lets every topic start immediately with the concept being taught.

---

[← Previous: Introduction](01_introduction.md) | [Next: Python Flask →](03_python_flask.md)
