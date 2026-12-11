# Appendix: The Document Object Model (DOM)

The DOM is a front-end topic — it is part of how the browser works, not the server. This series focuses on the back end, but a brief understanding of the DOM is needed because several security topics covered later — including [XSS](15_xss.md), the [Same-Origin Policy](14_same_origin_policy.md), and [Clickjacking](19_clickjacking.md) — depend on it. This appendix covers just enough to make those topics clear.

## What Is the DOM?

The **Document Object Model (DOM)** is a standard interface that lets programs access and manipulate a document — such as an HTML page. The DOM specification is language-independent, but in a web browser, JavaScript is the language that uses it.

When the browser receives an HTML page from the server, it reads the markup and builds a tree of objects in memory — one for each element, piece of text, and so on. This tree is the **DOM tree**.

HTML is a text file. The DOM is a live copy of that structure, held in the browser's memory. JavaScript reads and changes the DOM tree, not the original HTML file. When JavaScript modifies a node — for example, changing a heading's text — the browser updates the tree in memory right away and then repaints the screen on its next drawing cycle so the user sees the change.

<img src="../pics/DOM.png" alt="segment" width="800">

## Why Was It Created?

In the early days of the web, before browsers supported client-side scripting, HTML pages were static — the server sent HTML, and the browser displayed it.

As browsers introduced JavaScript support in the mid-1990s, browser vendors developed different interfaces for scripts to access and manipulate page elements. Netscape Navigator and Internet Explorer provided incompatible APIs, making cross-browser development difficult.

The **World Wide Web Consortium (W3C)** developed the DOM specification to standardize these interfaces. DOM Level 1, published in 1998, defined a language-independent interface for accessing and manipulating HTML and XML documents. This laid the foundation for interoperable DOM manipulation across browsers.

Today the DOM is maintained as a [living standard](https://dom.spec.whatwg.org/) by the **WHATWG** (Web Hypertext Application Technology Working Group), the same group that maintains the HTML specification.

## How the Browser Builds the DOM

Consider this HTML:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello <em>world</em></h1>
    <p>Welcome to <strong>my page</strong>.</p>
  </body>
</html>
```

The browser parses this into the following tree:

```
document
├── <!DOCTYPE html>
└── html
    ├── head
    │   └── title
    │       └── "My Page"
    └── body
        ├── h1
        │   ├── "Hello "
        │   └── em
        │       └── "world"
        └── p
            ├── "Welcome to "
            ├── strong
            │   └── "my page"
            └── "."
```

For clarity, whitespace-only text nodes created by indentation and line breaks are omitted from this diagram.

Each item in this tree is called a **node**. Element nodes (`html`, `body`, `h1`, `em`) represent HTML tags. Text nodes (`"Hello "`, `"world"`, `"My Page"`) represent the text content inside those elements. The tree has a single root — the `document` node — and every other node in this document tree is a descendant of it.

## How JavaScript Uses the DOM

The browser exposes the DOM tree to JavaScript through the global `document` object. JavaScript can use this object to find elements, read their content, and modify them.

### Finding Elements

```javascript
// Find one element by its id attribute
let heading = document.getElementById("main-title");

// Find all elements that match a CSS selector
let items = document.querySelectorAll("ul.menu li");
```

| Method | Returns |
|---|---|
| `getElementById()` | A single element, or `null` if not found |
| `querySelector()` | The first matching element, or `null` if none match |
| `querySelectorAll()` | A static `NodeList` of all matching elements |

### Reading Content

Using the `<h1>` from the example above:

```html
<h1 id="main-title">Hello <em>world</em></h1>
```

```javascript
let heading = document.getElementById("main-title");

// textContent returns the text content without HTML markup
console.log(heading.textContent);    // "Hello world"

// innerHTML returns the HTML markup inside the element
console.log(heading.innerHTML);      // "Hello <em>world</em>"
```

Note that `textContent` returns *all* text content, including text inside hidden elements — it does not reflect what is visually rendered on screen. A related property, `innerText`, returns text as it appears on screen, taking CSS visibility into account.

### Changing Content

```javascript
let heading = document.getElementById("main-title");

// textContent — safe: treats the string as plain text
heading.textContent = "Goodbye";

// innerHTML — dangerous if the value comes from user input
heading.innerHTML = "<em>Goodbye</em>";
```

The distinction between `textContent` and `innerHTML` is important for security. When used on ordinary content elements, `textContent` inserts plain text — HTML tags in the string are not interpreted as markup. In contrast, `innerHTML` parses the string as HTML and creates corresponding DOM nodes. If untrusted input is passed to `innerHTML`, it may introduce malicious HTML constructs that cause JavaScript execution.

This is a common cause of [DOM-based XSS](15_xss.md#3-dom-based-xss), where client-side JavaScript passes untrusted data to an unsafe API without appropriate validation or sanitization. Note that `innerHTML` does not execute `<script>` tags that it inserts, but other constructs — such as event-handler attributes like `<img src=x onerror="...">` — still trigger JavaScript.

### Adding and Removing Elements

```javascript
// Create a new element
let newItem = document.createElement("li");
newItem.textContent = "New item";

// Add it to an existing list
document.getElementById("my-list").appendChild(newItem);

// Remove an element
let old = document.getElementById("old-item");
old.remove();
```

### Responding to User Actions

```javascript
let button = document.getElementById("submit-btn");

button.addEventListener("click", function () {
    alert("Button clicked!");
});
```

When the user clicks the button, the browser fires a "click" **event**, and the function runs. This is how web pages become interactive — JavaScript listens for user actions and updates the DOM in response.

## Why It Matters for Security

The DOM provides a bridge between a document and JavaScript. Scripts executing in a page's context — whether written by the developer or injected by an attacker — generally have the same access to that document's DOM.

Through the DOM and other browser APIs, malicious JavaScript may read and modify page content, access JavaScript-readable cookies and browser storage, submit forms, make authenticated requests, and transmit data to external servers — subject to browser security restrictions.

Several browser security mechanisms help protect the document and its associated data:

- The **[Same-Origin Policy](14_same_origin_policy.md)** restricts scripts from accessing documents and resources belonging to other origins.
- **[Content Security Policy (CSP)](22_flask_talisman.md)** controls which scripts and other resources may be loaded or executed, helping mitigate XSS attacks.
- The **`HttpOnly`** cookie flag (covered in [Cookies](07_cookies.md)) prevents JavaScript from directly reading cookies marked with this attribute. However, the browser still attaches those cookies to requests initiated by JavaScript, so `HttpOnly` prevents cookie *theft* but not authenticated requests made on behalf of the user.
- **`X-Frame-Options`** and **CSP `frame-ancestors`** (covered in [Clickjacking](19_clickjacking.md)) restrict which websites can embed a page in a frame, helping prevent clickjacking.

Together, these mechanisms limit the capabilities of malicious scripts and protect documents against different types of browser-based attacks.
