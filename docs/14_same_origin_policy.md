# Same-Origin Policy and CORS

## What Is an Origin?

An **origin** is defined by three components of a URL:

- **Scheme** (protocol) — for example, `http` or `https`
- **Host** (hostname or IP address) — for example, `example.com` or `127.0.0.1`
- **Port** — for example, `80`, `443`, or `5000`

If any one of these differs, the two URLs belong to different origins. Default ports are implicit: `https://example.com` and `https://example.com:443` are the same origin because `443` is the default port for HTTPS.

For a page loaded from `https://www.example.com`:

| Compared URL                    | Same origin? | Why |
| ------------------------------- | ------------ | --- |
| `https://www.example.com/other` | ✓ Yes        | Same scheme, host, and port — only the path differs |
| `https://www.example.com:443`   | ✓ Yes        | Port 443 is the default for HTTPS |
| `https://api.example.com`       | ✗ No         | Different host (`api` vs. `www`) |
| `https://www.example.com:8443`  | ✗ No         | Different port (`8443` vs. `443`) |
| `http://www.example.com`        | ✗ No         | Different scheme (`http` vs. `https`) |
| `https://example.com`           | ✗ No         | Different host (`example.com` vs. `www.example.com`) |
| `https://other.com`             | ✗ No         | Different host entirely |

A script's origin is determined by the page that loaded it, not the URL the script was downloaded from. For example, a `<script src="https://cdn.example.com/app.js">` tag on `https://mysite.com` executes with origin `https://mysite.com`.

> **Origin vs. site:** An **origin** (scheme + host + port) is stricter than a **site** (scheme + registrable domain — the part you register with a registrar, like `example.com`). For example, `https://www.example.com` and `https://api.example.com` are the same *site* (both belong to `example.com`) but different *origins* because their hostnames differ. This distinction matters most for the `SameSite` cookie attribute, which uses the broader "site" definition. For the full comparison, see [HTTP Cookies — SameSite](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/13-http-cookies.md#5-samesite).

## Same-Origin Policy (SOP)

The Same-Origin Policy (SOP) is a core browser security mechanism. It restricts how a script running on one origin can interact with resources from a different origin — including reading HTTP responses, accessing [DOM](appendix_dom.md) content in iframes, and accessing browser storage such as `localStorage`.

The following diagram shows what happens when a page on one origin tries to read data from another:

<img src="../pics/sop-policy.png" alt="A page from Site A requests Site B;" width="550">

1. The browser loads a page from Site A (`www.site-a.com`). The page contains JavaScript. This is a normal page load and is fully allowed.

2. The JavaScript on Site A sends a cross-origin request to Site B (`www.site-b.com`), for example with `fetch` or XHR.

3. The browser enforces SOP. Because the origins differ:

   - The HTTP request is still sent to Site B.
   - The browser receives Site B's response.
   - JavaScript on Site A is **blocked from reading** that response, unless Site B explicitly permits it with CORS.

### Why This Matters

Without SOP, any website you visit could silently read data from every other site you are logged into. Consider this scenario:

1. You log into your bank at `https://bank.com`. The bank sets a session cookie so it recognizes you on future requests.

2. You open a new tab and visit `https://evil.com`. This site contains a script that calls `fetch("https://bank.com/api/accounts")`.

3. The browser sends the request to your bank **with your session cookie attached** — because that is how cookies work. The bank sees a valid session and returns your account details: balances, transactions, account numbers.

4. **Without SOP**, the script on `evil.com` could read that response and send your financial data to the attacker's server.

SOP prevents step 4. The browser delivers the bank's response but refuses to let JavaScript on `evil.com` read it. The attacker's script gets a network error instead of your account details.

This applies to any site that holds personal data — email, social media, internal company tools. SOP ensures that one site cannot silently read another site's responses, even if you are logged into both.

### What SOP Does and Does Not Block

For simple cross-origin requests (such as a basic `GET`), SOP restricts **reading** the response rather than **sending** the request itself — the browser still sends the request, and the server processes it normally. For other requests, the browser first performs a CORS preflight check and sends the actual request only if the server permits it. The distinction between simple and preflighted requests is covered in the [next section](#simple-requests-and-preflight-requests).

Because SOP blocks the read but not necessarily the request, an attacker can still trigger actions on the server — they just cannot see the response. [Cross-site request forgery (CSRF)](18_csrf.md) exploits exactly this gap: a malicious page causes the browser to send an authenticated request (for example, a money transfer), and the attacker does not need to read the reply to cause damage.

## CORS (Cross-Origin Resource Sharing)

SOP blocks cross-origin reads by default. But sometimes cross-origin reads are legitimate — a web application at `https://app.example.com` may need to fetch data from a server at `https://api.example.com`. CORS is how the server explicitly opts in to sharing its responses with scripts from other origins.

### How CORS Works

When JavaScript makes a cross-origin request, the browser automatically adds an `Origin` header that identifies where the script is running. The server inspects this header and decides whether to allow the read. If it does, it includes CORS headers in its response — most importantly `Access-Control-Allow-Origin`:

<img src="../pics/CORS.png" alt="Browser sends Origin; server replies with Access-Control-Allow-Origin" width="550">

If the server does not return the expected CORS headers — or returns them incorrectly — the browser blocks script access to the response. The server may still process the request normally; it is the **browser** that withholds the response from JavaScript.

> **Important:** CORS is enforced only by browsers. Tools such as `curl`, Postman, and backend services bypass it entirely. Native mobile HTTP clients are not subject to CORS either, although browser-based WebViews within mobile apps may still enforce it. The server publishes the policy in response headers; the browser enforces it.

### CORS Headers

The server uses several response headers to express its CORS policy:

| Header | Purpose |
| --- | --- |
| `Access-Control-Allow-Origin` | Which origin may read the response |
| `Access-Control-Allow-Methods` | Which HTTP methods are permitted (for preflighted requests) |
| `Access-Control-Allow-Headers` | Which request headers are permitted (for preflighted requests) |
| `Access-Control-Allow-Credentials` | Whether the response can be shared when credentials are included |
| `Access-Control-Max-Age` | How long the browser may cache a preflight result |
| `Access-Control-Expose-Headers` | Which additional response headers JavaScript may access |

For a simple `GET` request, only `Access-Control-Allow-Origin` is needed. The other headers come into play with more complex requests, as described next.

### Simple Requests and Preflight Requests

Not all cross-origin requests are handled the same way. Browsers divide them into two categories based on what the request looks like.

#### Simple Requests

Simple requests are requests that could traditionally be made by an HTML form — nothing that would require JavaScript-specific features. They meet all of the following conditions:

- The method is `GET`, `HEAD`, or `POST`.
- Only [CORS-safelisted](https://developer.mozilla.org/en-US/docs/Glossary/CORS-safelisted_request_header) headers are set manually (for example, `Accept` or `Content-Language`).
- If a `Content-Type` is set, it is one of: `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain`.

For simple requests, the browser sends the request directly and checks the CORS headers in the response. If the headers allow the origin, JavaScript can read the response. If not, the browser blocks the read.

<img src="../pics/cors-flow-simple.png" alt="segment" width="700">

#### Preflighted Requests

Preflighted requests are anything that goes beyond what a plain HTML form can do. Common examples include `PUT`, `DELETE`, `POST` with `Content-Type: application/json`, or any request with an `Authorization` header. Before sending such a request, the browser first sends a lightweight `OPTIONS` request called a **preflight** to ask the server for permission.

<img src="../pics/cors-flow-preflight.png" alt="segment" width="700">

The preflight asks the server: "Will you accept a `PUT` with a `Content-Type` header from this origin?"

```http
OPTIONS /api/users/123 HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Content-Type
```

If the server permits the request, it responds with the allowed methods and headers:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 86400
```

Only then does the browser send the actual `PUT` request. If the preflight fails, the browser **does not send the actual request at all** — the server never sees it.

The `Access-Control-Max-Age` header (here set to 86400 seconds, or 24 hours) lets the browser cache a successful preflight, so it does not repeat the `OPTIONS` request for every call within that window.

#### Summary

| | Simple request | Preflighted request |
| --- | --- | --- |
| **Example** | `GET` without custom headers | `POST` with JSON, `PUT`, `DELETE` |
| **Permission checked before actual request?** | No | Yes (via `OPTIONS`) |
| **Actual request sent without CORS permission?** | Yes | No |
| **Response readable without CORS permission?** | No | No |

## Flask Example

Two small Flask applications demonstrate the difference. Server A serves the web page on port 5000. Server B returns JSON data on port 5001. Because the ports differ, they are different origins.

`server_a.py`:

```python
from flask import Flask, send_from_directory, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    return send_from_directory(".", "index.html")


@app.route("/same-data")
def same_data():
    return jsonify({
        "message": "Data from SAME origin (http://localhost:5000)",
        "note": "This is allowed by SOP."
    })


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000, debug=True)
```

`index.html`, served from the same directory as `server_a.py`:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>SOP Demo</title>
  </head>
  <body>
    <h1>Same-Origin Policy Demo</h1>

    <button id="btn-same">Call SAME origin</button>
    <button id="btn-cross">Call CROSS origin</button>

    <pre id="output"></pre>

    <script>
      const out = document.getElementById("output");

      async function callSameOrigin() {
        out.textContent = "Calling SAME origin /same-data ...\n";
        try {
          const res = await fetch("/same-data");
          const data = await res.json();
          out.textContent += JSON.stringify(data, null, 2);
        } catch (err) {
          out.textContent += "Error: " + err;
        }
      }

      async function callCrossOrigin() {
        out.textContent = "Calling CROSS origin http://localhost:5001/secret ...\n";
        try {
          const res = await fetch("http://localhost:5001/secret");
          const data = await res.json();
          out.textContent += JSON.stringify(data, null, 2);
        } catch (err) {
          out.textContent += "Error: " + err;
        }
      }

      document.getElementById("btn-same").onclick = callSameOrigin;
      document.getElementById("btn-cross").onclick = callCrossOrigin;
    </script>
  </body>
</html>
```

`server_b.py`:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/secret")
def secret():
    return jsonify({
        "message": "Top secret data from Server B",
        "token": "12345-SECRET"
    })

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5001, debug=True)
```

Start both servers:

```bash
python3 server_a.py
python3 server_b.py
```

Open `http://localhost:5000`. The page has two buttons: "Call SAME origin" and "Call CROSS origin".

### Testing the Same-Origin Request

Click "Call SAME origin". The output looks like this:

<img src="../pics/flask-demo-same-origin.png" alt="Same-origin fetch returns JSON from localhost port 5000" width="400">

The page and the data route share the same origin — scheme `http`, host `localhost`, port `5000` — so SOP allows the script to read the response.

### Testing the Cross-Origin Request

Click "Call CROSS origin". The page shows an error:

<img src="../pics/flask-demo-cross-origin.png" alt="Cross-origin fetch fails in the page because CORS headers are missing" width="400">

The browser console or network panel shows the CORS failure:

<img src="../pics/cors-error.png" alt="Browser console error: no Access-Control-Allow-Origin header" width="850">

The browser still sends the request to port 5001, and the server still responds normally. However, the browser refuses to expose the response body to the page's JavaScript because the origins do not match and the server did not include CORS headers to allow the read.

### Enabling CORS

Install Flask-CORS:

```bash
pip install flask-cors
```

Update `server_b.py` so it sends CORS headers, and allow only the page's origin:

```python
from flask import Flask, jsonify
from flask_cors import CORS

app = Flask(__name__)

# Allow browser scripts from http://localhost:5000
# to read responses from this server
CORS(app, resources={
    r"/secret": {
        "origins": "http://localhost:5000"
    }
})

@app.route("/secret")
def secret():
    return jsonify({
        "message": "Top secret data from Server B",
        "token": "12345-SECRET"
    })

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5001, debug=True)
```

Restart Server B and reload `http://localhost:5000`. Click "Call CROSS origin" again. This time the script prints the JSON successfully. In the browser's network tab, the response now includes an `Access-Control-Allow-Origin` header, telling the browser it may expose this response to scripts from `http://localhost:5000`.

<img src="../pics/cors-response.png" alt="Response includes Access-Control-Allow-Origin for http://localhost:5000" width="900">

## CORS with Cookies and Credentials

By default, `fetch()` does not include cookies in cross-origin requests. To make a cross-origin request that includes cookies (for example, a session cookie set by [Flask-Login](11_flask_login.md)), the client must explicitly enable credentials:

```javascript
const res = await fetch("http://localhost:5001/profile", {
    credentials: "include"
});
```

The server must also enable credentialed CORS. With Flask-CORS:

```python
CORS(app, resources={
    r"/profile": {
        "origins": "http://localhost:5000",
        "supports_credentials": True
    }
})
```

This produces the response header:

```http
Access-Control-Allow-Origin: http://localhost:5000
Access-Control-Allow-Credentials: true
```

When credentials are enabled, the server **cannot** use `*` as the allowed origin — it must specify the exact origin. Cookie eligibility is also governed by cookie attributes such as `SameSite` and `Secure`, as well as browser privacy policies. See [HTTP Cookies](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/13-http-cookies.md) for details on those attributes.

## CORS Is Not Authentication

A common misconception is that CORS protects a server from being accessed. It does not. CORS only controls whether a **browser** lets JavaScript read a cross-origin response. The server itself is still reachable by anyone. For example, even without any CORS headers, a command-line tool can call the endpoint directly:

```text
$ curl http://localhost:5001/secret
{"message": "Top secret data from Server B", "token": "12345-SECRET"}
```

This means CORS is **not** authentication or access control. If a server endpoint serves sensitive data, it must verify who the caller is (authentication) and whether they are allowed to perform the action (authorization) — regardless of CORS.

CORS is also **not** a substitute for [CSRF protection](18_csrf.md). The two mechanisms sound related because both involve cross-origin requests, but they solve different problems:

- **CORS** answers: *Can this script read the response?*
- **CSRF protection** answers: *Did the user intentionally initiate this action?*

A simple `POST` from a malicious page can still reach the server and trigger a state change (for example, a money transfer). The attacker does not need to read the response for the damage to be done. CORS does not prevent that — only CSRF defenses do.

## When to Add CORS

Add CORS on the server when **all three** of the following are true:

1. The caller is browser-based JavaScript (`fetch` or XHR).
2. The target server is on a different origin (different domain, subdomain, port, or scheme). Examples:
   - Page served from `https://app.example.com`, data from `https://api.example.com`
   - Page served from `http://localhost:3000` (React dev server), data from `http://localhost:5000` (Flask)
   - Page served from `https://client.com`, data from `https://partner.com`
3. You want that browser code to be able to read the response.

Configure CORS only for the specific origins that need access. Avoid using `Access-Control-Allow-Origin: *` for private or authenticated endpoints.

If the caller is not a browser — for example `curl`, a backend service, or a cron job — CORS does not apply and no headers are needed.

---

[← Previous: Flask-Mail](13_flask_mail.md) | [Next: Cross-Site Scripting →](15_xss.md)
