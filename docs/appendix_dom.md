# Appendix: The Document Object Model (DOM)

The DOM is a front-end topic — it is part of how the browser works, not the server. This series focuses on the back end, but a brief understanding of the DOM is needed because several security topics covered later — including [XSS](15_xss.md), the [Same-Origin Policy](14_same_origin_policy.md), and [Clickjacking](19_clickjacking.md) — depend on it. This appendix covers just enough to make those topics clear.

## What Is the DOM?

The **Document Object Model (DOM)** is a standard interface that lets programs access and manipulate a document — such as an HTML page. The DOM specification is language-independent, but in a web browser, JavaScript is the language that uses it.

When the browser receives an HTML page from the server, it reads the markup and builds a tree of objects in memory — one for each element, piece of text, and so on. This tree is the **DOM tree**.

The HTML source is a text file. The DOM is a live representation of that structure, held in the browser's memory. JavaScript reads and changes the DOM tree, not the original HTML file. When JavaScript modifies a node — for example, changing a heading's text — the browser updates the tree in memory right away and then repaints the screen on its next drawing cycle so the user sees the change.

<img src="../pics/DOM.png" alt="DOM tree diagram" width="600">

## Why Was It Created?

In the early days of the web, before browsers supported client-side scripting, HTML pages were static — the server sent HTML, and the browser displayed it.

As browsers introduced JavaScript support in the mid-1990s, browser vendors developed different interfaces for scripts to access and manipulate page elements. Netscape Navigator and Internet Explorer provided incompatible APIs, making cross-browser development difficult.

The **World Wide Web Consortium (W3C)** developed the DOM specification to standardize these interfaces. DOM Level 1, published in 1998, defined a general-purpose interface for navigating and manipulating any document that has a tree structure. Both HTML and XML documents have that structure — elements nested inside elements — so the same DOM interface works for both. That is why the specification is called the *Document* Object Model, not the "HTML Object Model." In a web browser, the DOM is used with HTML pages. Outside the browser, the same interface is used to work with XML documents such as configuration files and data feeds.

The specification evolved through several versions:

| Version | Year | Maintained by | What it introduced |
|---|---|---|---|
| DOM Level 0 | ~1996 | No formal spec | Not an official standard. Refers to the ad-hoc APIs that Netscape Navigator and Internet Explorer provided before any specification existed. |
| [DOM Level 1](https://www.w3.org/TR/REC-DOM-Level-1/) | 1998 | W3C | First formal standard. Defined core interfaces for navigating and manipulating HTML and XML document trees — `Document`, `Element`, `Node`, `Text`, and `Attr`. |
| [DOM Level 2](https://www.w3.org/TR/DOM-Level-2-Core/) | 2000 | W3C | Split into modules: Core, Events, Style (CSS), Traversal and Range, Views, and HTML. Introduced the event model (`addEventListener`), CSS access, and namespace support for XML. |
| [DOM Level 3](https://www.w3.org/TR/DOM-Level-3-Core/) | 2004 | W3C | Added keyboard event handling, document loading and saving (serialization), XPath support, and document validation. |
| [DOM Level 4](https://www.w3.org/TR/dom/) | 2015 | W3C | Modernized the API — added `querySelector`, `classList`, mutation observers, and Promises. This was the last numbered W3C release. |
| [DOM Living Standard](https://dom.spec.whatwg.org/) | 2015–present | WHATWG | The DOM is now maintained as a continuously updated specification by the **WHATWG** (Web Hypertext Application Technology Working Group), the same group that maintains the HTML specification. In 2019, the W3C and WHATWG agreed that the WHATWG living standards are the authoritative versions. |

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

```text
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

The distinction between `textContent` and `innerHTML` is important for security. `textContent` inserts plain text — any HTML tags in the string are displayed as literal characters, not interpreted as markup. `innerHTML`, on the other hand, parses the string as HTML and creates corresponding DOM nodes. If untrusted input is passed to `innerHTML`, it can introduce malicious markup that executes JavaScript.

This is a common cause of [DOM-based XSS](15_xss.md#3-dom-based-xss), where client-side JavaScript passes untrusted data to an unsafe API without appropriate validation or sanitization. Although `innerHTML` does not execute `<script>` tags that it inserts, other constructs — such as event-handler attributes like `<img src=x onerror="...">` — still trigger JavaScript execution.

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
