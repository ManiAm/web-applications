# Flask-Limiter

Flask-Limiter is a Flask extension that limits how many times a client can request a page or submit a form within a given time period. This is called **rate limiting**.

Consider a login page with no rate limiting. An attacker can write a script that tries thousands of passwords per minute — a **brute-force attack**. Rate limiting stops this by saying, for example, "this IP address can only attempt to log in 5 times per minute." After that, further requests are rejected until the time window resets.

The same idea applies to other pages: limiting how often a user can submit a password-reset form, post a comment, or trigger any action that the server should not process endlessly.

## Where It Fits in the Stack

In a typical [production deployment](02_deployment.md), requests pass through a **reverse proxy** before reaching Flask:

```text
Client  →  Nginx  →  Gunicorn  →  Flask
```

Nginx has its own rate limiting ([`limit_req`](https://github.com/ManiAm/web-infrastructure/blob/master/docs/21_nginx_rate_limiting.md)) that blocks floods by IP address *before* they reach the application. This is very efficient — the application never sees the rejected requests, so no worker or database time is wasted.

So why does Flask need its own rate limiter too?

Nginx sees the raw HTTP request — the IP address, URL path, headers, and cookies. That is enough to block floods from a single IP. But Nginx does not know **who is logged in**. It cannot tell whether the person behind the request is `alice` or `bob`, or whether a particular user account has already been attempted 50 times today from different IPs.

Flask-Limiter runs inside the application, where it has access to sessions, user accounts, and form data. This lets it enforce rules 
that Nginx cannot. The following table shows the difference:

|                   | Nginx `limit_req`                 | Flask-Limiter |
|-------------------|-----------------------------------|---------------|
| **Where it runs** | Reverse proxy (before the app)    | Inside the Flask application |
| **What it knows** | IP address, URL, headers, cookies | Logged-in user, session, form data |
| **Best for**      | Blocking IP-based floods cheaply  | Per-user and per-account limits |

Use **both** in production: Nginx as a first line of defense against raw floods, and Flask-Limiter for precise, user-aware limits that only the application can enforce.

## Installation

```bash
pip install Flask-Limiter
```

## Rate Limit Syntax

Flask-Limiter uses human-readable strings to define limits. These strings appear throughout the examples in this document:

| Example          | Meaning                   |
|------------------|---------------------------|
| `"5 per minute"` | 5 requests per minute     |
| `"100 per hour"` | 100 requests per hour     |
| `"1000 per day"` | 1000 requests per day     |
| `"1 per second"` | 1 request per second      |
| `"10/minute"`    | 10 per minute (shorthand) |

You can combine multiple limits in a list — for example, `["200 per day", "50 per hour"]` enforces both a daily cap and a stricter hourly cap at the same time.

## Basic Setup

```python
from flask import Flask
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)

limiter = Limiter(
    get_remote_address,
    app=app,
    default_limits=["200 per day", "50 per hour"],
)
```

`get_remote_address` tells Flask-Limiter to identify each client by their IP address. The `default_limits` apply to every route that does not set its own limit.

**How counters work:** Each route keeps its own counters. So `"50 per hour"` means a single IP can make 50 requests per hour *to `/login`*, another 50 to `/search`, another 50 to `/profile`, and so on — the budgets are independent.

If you want one shared budget across the entire application, use `application_limits`:

```python
limiter = Limiter(
    get_remote_address,
    app=app,
    default_limits=["20 per minute"],         # each route gets this limit
    application_limits=["200 per day"],       # shared across ALL routes
)
```

| Parameter            | Scope      | Example effect |
|----------------------|------------|----------------|
| `default_limits`     | Per route  | Each route allows 20 req/min independently |
| `application_limits` | Entire app | 200 req/day total, no matter which routes |

## Running Behind a Reverse Proxy

When Flask runs behind Nginx (as shown in [Where It Fits in the Stack](#where-it-fits-in-the-stack)), `request.remote_addr` returns the IP address of the **proxy**, not the client. Without additional configuration, all clients would share one rate limit counter.

Configure Nginx to forward the real client IP:

```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

<img src="../pics/behind-proxy.png" alt="segment" width="550">

Then tell Flask to trust one proxy in the `X-Forwarded-For` chain using Werkzeug's `ProxyFix`:

```python
from werkzeug.middleware.proxy_fix import ProxyFix

app = Flask(__name__)
app.wsgi_app = ProxyFix(app.wsgi_app, x_for=1)
```

`x_for=1` means "trust the last proxy that set `X-Forwarded-For`." Set this to match the number of trusted proxies in your deployment. Only enable `ProxyFix` when Flask is actually behind a trusted proxy — otherwise attackers can spoof their IP address to bypass rate limits.

## Limiting Specific Routes

You can set different limits on individual routes using a decorator:

```python
@app.route('/login', methods=['POST'])
@limiter.limit("5 per minute")
def login():
    # Check credentials
    return 'OK'

@app.route('/search')
@limiter.limit("30 per minute")
def search():
    return 'Results'
```

The login route allows only 5 attempts per minute from each IP. This slows automated password guessing, but does not eliminate brute-force attacks entirely — especially when attackers distribute requests across many IPs. Production applications should combine rate limiting with account-based throttling, multi-factor authentication, and monitoring.

> **Note:** By default, `@limiter.limit()` **replaces** the `default_limits` for that route — it does not add to them. To keep both, pass `override_defaults=False`:
>
> ```python
> @limiter.limit("5 per minute", override_defaults=False)
> ```

## Multiple Limits on One Route

You can stack decorators to enforce more than one threshold:

```python
@app.route('/search')
@limiter.limit("10 per minute")
@limiter.limit("100 per hour")
def search():
    ...
```

Both limits apply. The client must stay within both the per-minute and per-hour thresholds.

## Exempting Routes

Some routes — like a health check endpoint — should not be rate limited:

```python
@app.route('/health')
@limiter.exempt
def health():
    return 'OK'
```

## Limiting by User, Not Just IP

All the examples so far use `get_remote_address` to identify clients by IP. As explained in [Where It Fits in the Stack](#where-it-fits-in-the-stack), the real power of application-level rate limiting is keying on information that only the application can see, such as the logged-in user.

IP-based limiting has a blind spot: many users can share one IP (office networks, universities), and one attacker can rotate across many IPs. Flask-Limiter's `key_func` parameter lets you key the limit on any value the application knows.

A common pattern is to limit by user identity when logged in and fall back to IP for anonymous requests:

```python
from flask_login import current_user
from flask_limiter.util import get_remote_address

def get_user_or_ip():
    if current_user.is_authenticated:
        return f"user:{current_user.get_id()}"
    return f"ip:{get_remote_address()}"

limiter = Limiter(get_user_or_ip, app=app, default_limits=["200 per day"])
```

The prefixes (`user:`, `ip:`) ensure that a user ID and an IP address never collide in the counter store. You can also apply `key_func` to individual routes:

```python
from flask_login import login_required

@app.route('/export')
@login_required
@limiter.limit("3 per hour", key_func=get_user_or_ip)
def export_data():
    return send_file("report.csv")
```

This limits each **user account** to 3 exports per hour, regardless of which IP they connect from.

Here are examples of what application-level keying makes possible:

| Key                | Example rule                                          | Why it requires the application |
|--------------------|-------------------------------------------------------|---------------------------------|
| User ID            | "Each user can reset their password 3 times per hour" | Requires session / login state |
| Submitted username | "This account can be attempted 5 times per hour"      | Requires reading the POST body |
| User ID + endpoint | "Each user can export data once per day"              | Requires both identity and route context |

## What Happens When the Limit Is Exceeded

When a client exceeds the rate limit, Flask-Limiter returns a **429 Too Many Requests** response. By default, the response body shows the limit that was exceeded, but no rate limit headers are included.

To include headers, enable them explicitly:

```python
limiter = Limiter(
    get_remote_address,
    app=app,
    default_limits=["200 per day", "50 per hour"],
    headers_enabled=True,
)
```

With headers enabled, every successful response includes information about the client's remaining budget:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Maximum requests allowed in the current window |
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | UTC timestamp (seconds since epoch) when the window resets |

When a request is rejected with a 429 response, an additional header is included:

| Header | Meaning |
|---|---|
| `Retry-After` | Seconds until the client should retry |

## Storage Backends

By default, Flask-Limiter stores rate limit counters **in memory**. Each application process maintains its own independent counters, and they are lost when the process restarts. Even on a single server, running Gunicorn with multiple workers (e.g. `gunicorn -w 4`) means each worker has its own counters — a client could effectively multiply the allowed rate by the number of workers.

<img src="../pics/storage-memory.png" alt="segment" width="550">

For production, use a shared backend like [Redis](https://github.com/ManiAm/web-infrastructure/blob/master/docs/16_redis.md) so all workers and servers enforce a consistent budget.

<img src="../pics/storage-redis.png" alt="segment" width="550">

Install the Redis extra and point `storage_uri` to your Redis instance:

```bash
pip install "Flask-Limiter[redis]"
```

```python
limiter = Limiter(
    get_remote_address,
    app=app,
    storage_uri="redis://localhost:6379",
    default_limits=["200 per day", "50 per hour"],
)
```

The `storage_uri` parameter tells Flask-Limiter where to store its counters. When pointing to a Redis instance, all Gunicorn workers and all application servers share the same counters, so the rate limits are enforced accurately.

## Rate Limiting Strategies

Flask-Limiter supports different algorithms for counting requests. The default is `fixed-window`:

| Strategy | How it works |
|---|---|
| `fixed-window` | Counts requests within a fixed-duration window (e.g. one minute starting at 12:00:00, then a new window at 12:01:00). Most memory-efficient, but a client can "burst" around window boundaries — for example, sending 50 requests at 12:00:59 and another 50 at 12:01:00, achieving 100 requests in two seconds while technically staying within a "50 per minute" limit. |
| `moving-window` | Tracks each request's timestamp and enforces a true rolling window. More precise, but uses more storage. |
| `sliding-window-counter` | Approximates a moving window using weighted counters from adjacent fixed windows. A middle ground between memory efficiency and precision. |

```python
limiter = Limiter(
    get_remote_address,
    app=app,
    strategy="moving-window",
    storage_uri="redis://localhost:6379",
    default_limits=["50 per hour"],
)
```

For most applications, the default `fixed-window` is sufficient. Use `moving-window` when you need precise enforcement and are using a shared storage backend like Redis (as described in [Storage Backends](#storage-backends)).

> These algorithms are covered in detail in a [separate project](https://github.com/ManiAm/rate-limiter).

## How It Fits into the Security Picture

| Threat | Defense |
|---|---|
| Brute-force password guessing | Rate limit the login route |
| Denial of service (resource exhaustion) | Prevent individual clients from exhausting application resources |
| Data scraping | Limit how fast data can be retrieved |
| Credential stuffing | Slow down automated tools testing stolen credentials |

Rate limiting is not a complete solution on its own — it works best alongside account lockout policies, CAPTCHAs, and monitoring. But it is the simplest first step to stop automated abuse.

## Other Flask Rate Limiting Libraries

Flask-Limiter is the most widely used option, but it is not the only one. The table below lists Python rate limiting libraries that support Flask.

| Library | First Release | Algorithms | Backends | Notes |
|---|---|---|---|---|
| [Flask-Limiter](https://pypi.org/project/Flask-Limiter/) | Feb 2014 | Fixed window, moving window, sliding window counter | Redis, Memcached, in-memory | The standard choice. Built on the [`limits`](https://pypi.org/project/limits/) library. Mature, actively maintained, ~24M downloads/month. |
| [throttled-py](https://pypi.org/project/throttled-py/) | Mar 2025 | Fixed window, sliding window, token bucket, leaky bucket, GCRA | Redis, in-memory | High-performance. Also supports FastAPI. Includes OpenTelemetry hooks for observability. |
| [ratelink](https://pypi.org/project/ratelink/) | Feb 2026 | Token bucket, leaky bucket, fixed window, sliding window, sliding window log, GCRA | Memory, Redis, PostgreSQL, DynamoDB, MongoDB, multi-region | Feature-rich. Also supports FastAPI, Django, and aiohttp. Includes Prometheus and StatsD integration. Very new with limited adoption so far. |
| [fluxrate](https://pypi.org/project/fluxrate/) | Mar 2026 | Token bucket, sliding window, fixed window, leaky bucket | In-memory only | Zero dependencies. Not Flask-specific — you wire it into Flask yourself via decorators or `before_request` hooks. No distributed backend support. |

For most Flask applications, **Flask-Limiter** remains the recommended choice due to its maturity, Flask-native API, production track record, and broad storage backend support.

---

[← Previous: Flask-Talisman](22_flask_talisman.md)
