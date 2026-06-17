# JavaScript — Interaktivitas Web

> Dokumentasi JavaScript: dari dasar sampai modern (ES6+), DOM, Async, dan DOM API.

## Daftar Isi

- [Apa itu JavaScript?](#apa-itu-javascript)
- [Dasar Syntax](#dasar-syntax)
- [Tipe Data & Operators](#tipe-data--operators)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Arrays & Objects](#arrays--objects)
- [ES6+ Features](#es6-features)
- [DOM Manipulation](#dom-manipulation)
- [Events](#events)
- [Async JavaScript](#async-javascript)
- [Fetch API](#fetch-api)
- [Error Handling](#error-handling)
- [Modules](#modules)
- [Classes & OOP](#classes--oop)
- [Modern APIs](#modern-apis)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu JavaScript?

**JavaScript (JS)** adalah bahasa pemrograman **high-level, interpreted, dynamically-typed** yang berjalan di browser dan server (Node.js). JS membuat halaman web **interaktif** — merespon klik, fetch data, animasi, validasi form, dll.

```
HTML → Struktur   (kerangka)
CSS  → Tampilan   (cat & layout)
JS   → Perilaku   (otak)
```

---

## Dasar Syntax

```javascript
// ── COMMENTS ──
// Single line comment

/*
   Multi-line
   comment
*/

// ── VARIABLES ──
// let — bisa di-reassign, block-scoped
let name = "John";
name = "Jane";  // ✅ OK

// const — tidak bisa di-reassign, block-scoped
const PI = 3.14;
// PI = 3;  // ❌ Error!

// var — function-scoped, JANGAN PAKAI (legacy)
var old = "avoid this";

// ── SEMICOLONS ──
// Optional di JS (ASI — Automatic Semicolon Insertion)
// Tapi best practice: selalu pakai
const x = 1;
const y = 2;

// ── STRICT MODE ──
"use strict";  // Enable strict mode — catches common mistakes
```

---

## Tipe Data & Operators

```javascript
// ── PRIMITIVE TYPES ──
const str = "Hello";              // String
const str2 = 'World';             // String
const str3 = `Template ${str}`;   // Template literal
const num = 42;                   // Number
const float = 3.14;               // Number (no separate float)
const big = 9007199254740991n;    // BigInt
const bool = true;                // Boolean
const nothing = null;             // Null (intentional nothing)
const notDefined = undefined;     // Undefined (not assigned)
const sym = Symbol("id");         // Symbol (unique identifier)

// ── REFERENCE TYPES ──
const obj = { name: "John", age: 30 };        // Object
const arr = [1, 2, 3, 4, 5];                 // Array
const fn = function() { return "hello"; };     // Function
const arrow = () => "hello";                  // Arrow function
const regex = /hello/gi;                      // RegExp
const date = new Date();                      // Date
const map = new Map();                        // Map
const set = new Set();                        // Set

// ── TYPE CHECKING ──
typeof "hello"        // "string"
typeof 42             // "number"
typeof true           // "boolean"
typeof undefined      // "undefined"
typeof null           // "object" ← JS bug, tapi dibiarkan
typeof {}             // "object"
typeof []             // "object"
typeof function(){}   // "function"

Array.isArray([])     // true
Array.isArray({})     // false

// ── OPERATORS ──
// Arithmetic: + - * / % **
// Comparison: === !== < > <= >=  (always use ===, never ==)
// Logical: && || !
// Assignment: = += -= *= /=
// Ternary: condition ? valueIfTrue : valueIfFalse
// Nullish coalescing: ?? (null/undefined only)
// Optional chaining: ?. (safe property access)

const value = null ?? "default";     // "default"
const value2 = 0 ?? "default";       // 0 (0 is not null/undefined)
const value3 = 0 || "default";       // "default" (0 is falsy)

const user = { profile: { name: "John" } };
const name = user?.profile?.name;     // "John"
const email = user?.contact?.email;   // undefined (no error)

// ── TRUTHY & FALSY ──
// Falsy: false, 0, "", null, undefined, NaN, 0n, document.all
// Truthy: everything else (including "0", " ", [], {})

if ("hello") { }   // truthy
if (0) { }         // falsy
if ("") { }        // falsy
if ([]) { }        // truthy!
if ({}) { }        // truthy!
```

---

## Control Flow

```javascript
// ── IF / ELSE ──
const age = 18;

if (age >= 18) {
    console.log("Dewasa");
} else if (age >= 13) {
    console.log("Remaja");
} else {
    console.log("Anak-anak");
}

// ── TERNARY ──
const status = age >= 18 ? "Dewasa" : "Belum dewasa";

// ── SWITCH ──
const day = "Monday";

switch (day) {
    case "Monday":
        console.log("Start of week");
        break;
    case "Friday":
        console.log("Almost weekend");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend!");
        break;
    default:
        console.log("Midweek");
}

// ── FOR LOOP ──
for (let i = 0; i < 5; i++) {
    console.log(i);  // 0, 1, 2, 3, 4
}

// ── FOR...OF (iterables: array, string, Map, Set) ──
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
    console.log(fruit);
}

// ── FOR...IN (object keys) ──
const user = { name: "John", age: 30 };
for (const key in user) {
    console.log(`${key}: ${user[key]}`);
}

// ── WHILE ──
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

// ── DO...WHILE ──
let j = 0;
do {
    console.log(j);
    j++;
} while (j < 5);

// ── BREAK & CONTINUE ──
for (let i = 0; i < 10; i++) {
    if (i === 3) continue;  // skip 3
    if (i === 7) break;     // stop at 7
    console.log(i);          // 0, 1, 2, 4, 5, 6
}
```

---

## Functions

```javascript
// ── FUNCTION DECLARATION ──
function greet(name) {
    return `Hello, ${name}!`;
}
greet("John");  // "Hello, John!"

// ── FUNCTION EXPRESSION ──
const greet2 = function(name) {
    return `Hello, ${name}!`;
};

// ── ARROW FUNCTION (ES6) ──
const greet3 = (name) => `Hello, ${name}!`;
const greet4 = name => `Hello, ${name}!`;       // 1 param: no parens
const getObj = () => ({ name: "John" });        // return object: wrap in ()
const add = (a, b) => a + b;

// ── DEFAULT PARAMETERS ──
function greet(name = "World") {
    return `Hello, ${name}!`;
}
greet();         // "Hello, World!"
greet("John");   // "Hello, John!"

// ── REST PARAMETERS ──
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4);  // 10

// ── SPREAD OPERATOR ──
const arr = [1, 2, 3];
const arr2 = [...arr, 4, 5];     // [1, 2, 3, 4, 5]
const obj = { a: 1, b: 2 };
const obj2 = { ...obj, c: 3 };   // { a: 1, b: 2, c: 3 }

// ── DESTRUCTURING ──
// Array
const [first, second, ...rest] = [1, 2, 3, 4, 5];

// Object
const { name, age, email = "N/A" } = user;
const { name: userName, age: userAge } = user;  // rename

// Nested
const { address: { city } } = { address: { city: "Jakarta" } };

// Function params
function display({ name, age }) {
    console.log(`${name} is ${age}`);
}
display({ name: "John", age: 30 });

// ── CLOSURE ──
function counter() {
    let count = 0;
    return {
        increment: () => ++count,
        decrement: () => --count,
        getCount: () => count,
    };
}
const c = counter();
c.increment();  // 1
c.increment();  // 2
c.getCount();   // 2

// ── IIFE (Immediately Invoked Function Expression) ──
(function() {
    console.log("Runs immediately!");
})();

// ── HIGHER-ORDER FUNCTIONS ──
function withLogging(fn) {
    return function(...args) {
        console.log("Calling function...");
        const result = fn(...args);
        console.log("Done!");
        return result;
    };
}

const loggedSum = withLogging((a, b) => a + b);
loggedSum(1, 2);  // Logs + returns 3
```

---

## Arrays & Objects

```javascript
// ── ARRAY METHODS ──
const arr = [1, 2, 3, 4, 5];

// Transform (return new array)
arr.map(x => x * 2);           // [2, 4, 6, 8, 10]
arr.filter(x => x > 2);        // [3, 4, 5]
arr.reduce((sum, x) => sum + x, 0);  // 15
arr.flatMap(x => [x, x * 2]);  // [1, 2, 2, 4, 3, 6, 4, 8, 5, 10]

// Search
arr.find(x => x > 3);          // 4 (first match)
arr.findIndex(x => x > 3);     // 3
arr.findLast(x => x > 3);      // 5 (ES2023)
arr.findLastIndex(x => x > 3); // 4 (ES2023)
arr.includes(3);               // true
arr.indexOf(3);                // 2
arr.some(x => x > 4);          // true (at least one)
arr.every(x => x > 0);         // true (all)

// Mutate
arr.push(6);       // Add to end, returns new length
arr.pop();         // Remove from end, returns removed
arr.unshift(0);    // Add to start
arr.shift();       // Remove from start
arr.splice(2, 1);  // Remove 1 element at index 2
arr.sort((a, b) => a - b);  // Sort (mutates!)
arr.reverse();     // Reverse (mutates!)

// Non-mutating sort/reverse
const sorted = [...arr].sort((a, b) => a - b);
const reversed = [...arr].reverse();

// Flatten
[1, [2, 3], [4, [5]]].flat();    // [1, 2, 3, 4, [5]]
[1, [2, 3], [4, [5]]].flat(2);   // [1, 2, 3, 4, 5]
[1, [2, 3], [4, [5]]].flat(Infinity); // Fully flat

// Create
Array(5).fill(0);              // [0, 0, 0, 0, 0]
Array.from({ length: 5 }, (_, i) => i);  // [0, 1, 2, 3, 4]
Array.from("hello");           // ["h", "e", "l", "l", "o"]
[...new Set([1, 2, 2, 3])];   // [1, 2, 3] (dedup)

// Copy
const copy = [...arr];
const copy2 = arr.slice();
const deepCopy = structuredClone(arr);  // Deep clone (modern)

// ── OBJECT METHODS ──
const user = { name: "John", age: 30, city: "Jakarta" };

Object.keys(user);     // ["name", "age", "city"]
Object.values(user);   // ["John", 30, "Jakarta"]
Object.entries(user);  // [["name","John"], ["age",30], ["city","Jakarta"]]

// Object manipulation
const merged = { ...obj1, ...obj2 };
const merged2 = Object.assign({}, obj1, obj2);

// Dynamic keys
const key = "name";
const obj = { [key]: "John" };  // { name: "John" }

// Optional chaining + nullish coalescing
const city = user?.address?.city ?? "Unknown";

// Object.fromEntries
const entries = [["name", "John"], ["age", 30]];
Object.fromEntries(entries);  // { name: "John", age: 30 }

// Check property
"name" in user;          // true
user.hasOwnProperty("name");  // true

// Freeze / Seal
Object.freeze(user);     // Cannot add, remove, or change
Object.seal(user);       // Cannot add or remove, but can change values
Object.preventExtensions(user);  // Cannot add, but can change/remove
```

---

## ES6+ Features

```javascript
// ── TEMPLATE LITERALS ──
const name = "John";
const html = `
    <div class="card">
        <h2>${name}</h2>
        <p>Age: ${30}</p>
    </div>
`;

// ── DESTRUCTURING ──
const { a, b, ...rest } = { a: 1, b: 2, c: 3, d: 4 };
// a=1, b=2, rest={c:3, d:4}

const [first, , third] = [1, 2, 3, 4];
// first=1, third=3

// ── OPTIONAL CHAINING ──
const user = {};
const city = user?.address?.city;  // undefined (no error)

// ── NULLISH COALESCING ──
const value = null ?? "default";   // "default"
const value2 = 0 ?? "default";     // 0

// ── LOGICAL ASSIGNMENT ──
let x = null;
x ??= "default";    // x = "default" (only if null/undefined)
x ||= "fallback";   // x = "fallback" (if falsy)
x &&= "value";      // x = "value" (if truthy)

// ── PROMISE.all / allSettled / race / any ──
const [users, posts] = await Promise.all([
    fetch("/api/users"),
    fetch("/api/posts"),
]);

const results = await Promise.allSettled([
    fetch("/api/a"),
    fetch("/api/b"),
]);
// [{status: "fulfilled", value: ...}, {status: "rejected", reason: ...}]

const fastest = await Promise.race([
    fetch("/api/fast"),
    fetch("/api/slow"),
]);

const firstSuccess = await Promise.any([
    fetch("/api/a"),
    fetch("/api/b"),
]);  // First fulfilled, ignore rejections

// ── TOP-LEVEL AWAIT (ES2022) ──
// In modules, can use await at top level
const data = await fetch("/api/data").then(r => r.json());

// ── PRIVATE CLASS FIELDS ──
class Counter {
    #count = 0;  // Private field

    increment() {
        this.#count++;
    }

    get count() {
        return this.#count;
    }
}

// ── ARRAY AT() ──
const arr = [1, 2, 3, 4, 5];
arr.at(0);     // 1
arr.at(-1);    // 5 (last element)
arr.at(-2);    // 4

// ── OBJECT.hasOwn() ──
Object.hasOwn(user, "name");  // true (replaces hasOwnProperty)

// ── ERROR CAUSE ──
try {
    // ...
} catch (err) {
    throw new Error("Failed to process", { cause: err });
}

// ── REGEXP MATCH INDICES (/d flag) ──
const match = /hello(\s+)world/d.exec("hello   world");
match.indices;  // [[0, 13], [5, 8]] — start/end of each group
```

---

## DOM Manipulation

```javascript
// ── SELECT ELEMENTS ──
document.getElementById("myId");
document.querySelector(".myClass");           // First match
document.querySelectorAll(".myClass");        // All matches (NodeList)
document.getElementsByTagName("div");         // Live HTMLCollection
document.getElementsByClassName("myClass");   // Live HTMLCollection

// ── TRAVERSING ──
const el = document.querySelector(".card");
el.parentElement;           // Parent
el.children;                // Direct children
el.firstElementChild;       // First child
el.lastElementChild;        // Last child
el.nextElementSibling;      // Next sibling
el.previousElementSibling;  // Previous sibling
el.closest(".container");   // Closest ancestor matching selector

// ── MODIFYING CONTENT ──
el.textContent = "New text";     // Plain text (safe from XSS)
el.innerHTML = "<b>Bold</b>";    // HTML (be careful with user input)
el.innerText = "Visible text";   // Only visible text

// ── MODIFYING ATTRIBUTES ──
el.getAttribute("href");
el.setAttribute("href", "https://example.com");
el.removeAttribute("href");
el.hasAttribute("disabled");
el.toggleAttribute("disabled");

// Data attributes
el.dataset.userId;           // data-user-id
el.dataset.userName;         // data-user-name

// ── MODIFYING CLASSES ──
el.classList.add("active");
el.classList.remove("active");
el.classList.toggle("active");
el.classList.contains("active");  // true/false
el.classList.replace("old", "new");

// ── MODIFYING STYLES ──
el.style.color = "red";
el.style.backgroundColor = "#fff";  // camelCase!
el.style.cssText = "color: red; font-size: 16px;";

// Computed styles
getComputedStyle(el).getPropertyValue("font-size");

// ── CREATING ELEMENTS ──
const div = document.createElement("div");
div.className = "card";
div.textContent = "Hello";
div.innerHTML = "<span>Hello</span>";

// Insert
parent.appendChild(div);              // Add as last child
parent.prepend(div);                 // Add as first child
parent.insertBefore(div, reference); // Insert before reference
parent.append(div, "text");          // Append (nodes + text)
parent.prepend(div);                 // Prepend

// Remove
el.remove();
parent.removeChild(el);

// Clone
const clone = el.cloneNode(true);  // true = deep clone (with children)

// ── FRAGMENTS (Performance) ──
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const li = document.createElement("li");
    li.textContent = `Item ${i}`;
    fragment.appendChild(li);
}
list.appendChild(fragment);  // Single DOM update

// ── TEMPLATE ELEMENT ──
// HTML: <template id="card-tpl"><div class="card">...</div></template>
const template = document.getElementById("card-tpl");
const clone = template.content.cloneNode(true);
clone.querySelector(".card-title").textContent = "New Card";
document.body.appendChild(clone);
```

---

## Events

```javascript
// ── ADD EVENT LISTENER ──
const button = document.querySelector("button");

// Modern way
button.addEventListener("click", function(event) {
    console.log("Clicked!", event.target);
});

// Arrow function
button.addEventListener("click", (e) => {
    console.log("Clicked!", e.target);
});

// Once (auto-remove after first trigger)
button.addEventListener("click", handler, { once: true });

// Remove listener
button.removeEventListener("click", handler);

// ── COMMON EVENTS ──
/*
  Mouse:     click, dblclick, mousedown, mouseup, mousemove, mouseenter, mouseleave, contextmenu
  Keyboard:  keydown, keyup, keypress
  Form:      submit, change, input, focus, blur, invalid
  Window:    load, DOMContentLoaded, resize, scroll, beforeunload
  Touch:     touchstart, touchmove, touchend
  Drag:      dragstart, drag, dragend, dragenter, dragover, dragleave, drop
  Media:     play, pause, ended, timeupdate
  Clipboard: copy, cut, paste
*/

// ── EVENT OBJECT ──
element.addEventListener("click", (e) => {
    e.target;           // Element yang di-klik
    e.currentTarget;    // Element yang punya listener
    e.type;             // "click"
    e.clientX;          // Mouse X position
    e.clientY;          // Mouse Y position
    e.key;              // Key pressed (keyboard events)
    e.preventDefault();  // Prevent default behavior
    e.stopPropagation(); // Stop bubbling
    e.stopImmediatePropagation(); // Stop all listeners
});

// ── EVENT DELEGATION ──
// Lebih efisien: 1 listener di parent, bukan banyak listener di children
document.querySelector("ul").addEventListener("click", (e) => {
    if (e.target.matches("li.item")) {
        console.log("Item clicked:", e.target.textContent);
    }
});

// ── FORM HANDLING ──
const form = document.querySelector("form");

form.addEventListener("submit", (e) => {
    e.preventDefault();  // Prevent page reload

    // FormData API
    const formData = new FormData(form);
    const data = Object.fromEntries(formData);
    // { name: "John", email: "john@example.com" }

    // Or access specific fields
    const name = form.elements.name.value;
    const email = form.elements.email.value;
});

// ── CUSTOM EVENTS ──
const event = new CustomEvent("myEvent", {
    detail: { message: "Hello" },
    bubbles: true,
    cancelable: true,
});

element.addEventListener("myEvent", (e) => {
    console.log(e.detail.message);  // "Hello"
});

element.dispatchEvent(event);

// ── INTERSECTION OBSERVER ──
// Detect when element enters viewport (lazy loading, infinite scroll)
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            console.log("Element visible!");
            entry.target.classList.add("visible");
            observer.unobserve(entry.target);  // Stop observing
        }
    });
}, {
    root: null,           // viewport
    rootMargin: "0px",
    threshold: 0.1,       // 10% visible = trigger
});

document.querySelectorAll(".lazy").forEach(el => observer.observe(el));

// ── MUTATION OBSERVER ──
// Watch for DOM changes
const mutationObserver = new MutationObserver((mutations) => {
    mutations.forEach(mutation => {
        console.log("DOM changed:", mutation.type);
    });
});

mutationObserver.observe(document.body, {
    childList: true,     // Watch children changes
    attributes: true,    // Watch attribute changes
    subtree: true,       // Watch descendants too
});
```

---

## Async JavaScript

```javascript
// ── CALLBACKS (Old way) ──
function fetchData(callback) {
    setTimeout(() => {
        callback(null, { data: "result" });
    }, 1000);
}
fetchData((err, result) => {
    if (err) console.error(err);
    else console.log(result);
});

// ── PROMISES ──
const promise = new Promise((resolve, reject) => {
    setTimeout(() => {
        const success = true;
        if (success) {
            resolve({ data: "result" });
        } else {
            reject(new Error("Failed"));
        }
    }, 1000);
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error))
    .finally(() => console.log("Done"));

// ── ASYNC/AWAIT (Modern way) ──
async function getData() {
    try {
        const response = await fetch("/api/data");
        const data = await response.json();
        return data;
    } catch (error) {
        console.error("Error:", error);
        throw error;
    } finally {
        console.log("Done");
    }
}

// ── PARALLEL EXECUTION ──
async function loadAll() {
    // Sequential (slow — 3 seconds total)
    const users = await fetch("/api/users");
    const posts = await fetch("/api/posts");
    const comments = await fetch("/api/comments");

    // Parallel (fast — 1 second total)
    const [users, posts, comments] = await Promise.all([
        fetch("/api/users"),
        fetch("/api/posts"),
        fetch("/api/comments"),
    ]);

    // Race — return yang paling cepat
    const result = await Promise.race([
        fetch("/api/fast"),
        fetch("/api/slow"),
    ]);

    // All settled — tunggu semua, termasuk yang gagal
    const results = await Promise.allSettled([
        fetch("/api/a"),
        fetch("/api/b"),
    ]);
}

// ── RETRY PATTERN ──
async function fetchWithRetry(url, retries = 3, delay = 1000) {
    for (let i = 0; i < retries; i++) {
        try {
            const response = await fetch(url);
            if (!response.ok) throw new Error(`HTTP ${response.status}`);
            return await response.json();
        } catch (error) {
            if (i === retries - 1) throw error;
            console.log(`Retry ${i + 1}/${retries}...`);
            await new Promise(r => setTimeout(r, delay * (i + 1)));
        }
    }
}

// ── TIMEOUT PATTERN ──
async function fetchWithTimeout(url, timeout = 5000) {
    const controller = new AbortController();
    const id = setTimeout(() => controller.abort(), timeout);

    try {
        const response = await fetch(url, { signal: controller.signal });
        return await response.json();
    } finally {
        clearTimeout(id);
    }
}

// ── DEBOUNCE ──
function debounce(fn, delay = 300) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => fn.apply(this, args), delay);
    };
}

const handleSearch = debounce((query) => {
    fetch(`/api/search?q=${query}`);
}, 300);

searchInput.addEventListener("input", (e) => handleSearch(e.target.value));

// ── THROTTLE ──
function throttle(fn, limit = 300) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            fn.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

window.addEventListener("scroll", throttle(() => {
    console.log("Scroll position:", window.scrollY);
}, 100));
```

---

## Fetch API

```javascript
// ── BASIC FETCH ──
const response = await fetch("/api/users");
const data = await response.json();

// ── WITH OPTIONS ──
const response = await fetch("/api/users", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer token123",
    },
    body: JSON.stringify({ name: "John", email: "john@example.com" }),
});

// ── CHECK RESPONSE ──
if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
}

// ── RESPONSE METHODS ──
response.json();     // Parse JSON
response.text();     // Parse text
response.blob();     // Parse binary (images, files)
response.formData(); // Parse FormData
response.arrayBuffer(); // Parse ArrayBuffer
response.status;     // 200
response.statusText; // "OK"
response.headers;    // Headers object
response.ok;         // true if 200-299
response.redirected; // true if redirected
response.url;        // Final URL

// ── UPLOAD FILE ──
const formData = new FormData();
formData.append("file", fileInput.files[0]);
formData.append("name", "My File");

const response = await fetch("/api/upload", {
    method: "POST",
    body: formData,  // Don't set Content-Type — browser sets it with boundary
});

// ── DOWNLOAD FILE ──
const response = await fetch("/api/download/report.pdf");
const blob = await response.blob();
const url = URL.createObjectURL(blob);
const a = document.createElement("a");
a.href = url;
a.download = "report.pdf";
a.click();
URL.revokeObjectURL(url);

// ── ABORT CONTROLLER ──
const controller = new AbortController();

fetch("/api/data", { signal: controller.signal })
    .then(r => r.json())
    .then(data => console.log(data))
    .catch(err => {
        if (err.name === "AbortError") {
            console.log("Request cancelled");
        }
    });

// Cancel after 5 seconds
setTimeout(() => controller.abort(), 5000);

// ── STREAMING RESPONSE ──
const response = await fetch("/api/stream");
const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    console.log(decoder.decode(value));
}
```

---

## Error Handling

```javascript
// ── TRY / CATCH / FINALLY ──
try {
    const data = JSON.parse(jsonString);
    console.log(data.name);
} catch (error) {
    if (error instanceof SyntaxError) {
        console.error("Invalid JSON:", error.message);
    } else if (error instanceof TypeError) {
        console.error("Type error:", error.message);
    } else {
        console.error("Unknown error:", error);
    }
} finally {
    console.log("Cleanup here");
}

// ── CUSTOM ERRORS ──
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = "ValidationError";
        this.field = field;
    }
}

class ApiError extends Error {
    constructor(message, status, data) {
        super(message);
        this.name = "ApiError";
        this.status = status;
        this.data = data;
    }
}

// Usage
async function createUser(data) {
    if (!data.email) {
        throw new ValidationError("Email is required", "email");
    }

    const response = await fetch("/api/users", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data),
    });

    if (!response.ok) {
        const errorData = await response.json();
        throw new ApiError(
            errorData.message || "API Error",
            response.status,
            errorData
        );
    }

    return response.json();
}

// ── GLOBAL ERROR HANDLING ──
// Uncaught errors
window.addEventListener("error", (event) => {
    console.error("Uncaught error:", event.error);
    // Send to error tracking service
});

// Unhandled promise rejections
window.addEventListener("unhandledrejection", (event) => {
    console.error("Unhandled rejection:", event.reason);
    event.preventDefault();  // Prevent console error
});
```

---

## Modules

```javascript
// ── EXPORT ──
// Named exports
export const name = "John";
export function greet(name) { return `Hello, ${name}`; }
export class User { }

// Export list
const a = 1;
const b = 2;
export { a, b };

// Rename export
export { a as alpha, b as beta };

// Default export (1 per file)
export default class MainClass { }
export default function mainFunction() { }

// ── IMPORT ──
// Named imports
import { name, greet } from "./module.js";
import { name as userName } from "./module.js";

// Default import
import MainClass from "./module.js";

// Import all
import * as module from "./module.js";
module.name;
module.greet();

// Mixed
import MainClass, { name, greet } from "./module.js";

// Dynamic import
const module = await import("./module.js");

// Conditional loading
if (condition) {
    const { feature } = await import("./feature.js");
    feature();
}

// ── IN HTML ──
<script type="module" src="app.js"></script>
<script type="module">
    import { init } from "./app.js";
    init();
</script>
```

---

## Classes & OOP

```javascript
// ── CLASS BASICS ──
class User {
    // Private fields
    #password;

    // Static property
    static count = 0;

    // Constructor
    constructor(name, email) {
        this.name = name;
        this.email = email;
        this.#password = null;
        User.count++;
    }

    // Getter
    get info() {
        return `${this.name} <${this.email}>`;
    }

    // Setter
    set password(value) {
        if (value.length < 8) {
            throw new Error("Password too short");
        }
        this.#password = value;
    }

    // Method
    greet() {
        return `Hello, I'm ${this.name}`;
    }

    // Static method
    static getCount() {
        return User.count;
    }
}

const user = new User("John", "john@example.com");
user.info;           // "John <john@example.com>"
user.greet();        // "Hello, I'm John"
User.getCount();     // 1

// ── INHERITANCE ──
class Admin extends User {
    constructor(name, email, role) {
        super(name, email);  // Call parent constructor
        this.role = role;
    }

    greet() {
        return `${super.greet()} (Admin: ${this.role})`;
    }

    banUser(userId) {
        console.log(`Banning user ${userId}`);
    }
}

const admin = new Admin("Jane", "jane@example.com", "superadmin");
admin.greet();  // "Hello, I'm Jane (Admin: superadmin)"
admin.banUser(42);

// ── CHECK INSTANCE ──
admin instanceof Admin;   // true
admin instanceof User;    // true
admin instanceof Object;  // true
```

---

## Modern APIs

```javascript
// ── LOCAL STORAGE ──
localStorage.setItem("user", JSON.stringify({ name: "John" }));
const user = JSON.parse(localStorage.getItem("user"));
localStorage.removeItem("user");
localStorage.clear();

// Session storage (cleared when tab closes)
sessionStorage.setItem("temp", "value");

// ── COOKIES ──
document.cookie = "name=John; max-age=86400; path=/; secure; samesite=strict";

// ── GEOLOCATION ──
navigator.geolocation.getCurrentPosition(
    (position) => {
        console.log(position.coords.latitude, position.coords.longitude);
    },
    (error) => {
        console.error("Geolocation error:", error.message);
    },
    { enableHighAccuracy: true, timeout: 5000 }
);

// ── CLIPBOARD ──
await navigator.clipboard.writeText("Copied text!");
const text = await navigator.clipboard.readText();

// ── NOTIFICATIONS ──
const permission = await Notification.requestPermission();
if (permission === "granted") {
    new Notification("Hello!", {
        body: "You have a new message",
        icon: "/icon.png",
    });
}

// ── FULLSCREEN ──
element.requestFullscreen();
document.exitFullscreen();

// ── VISIBILITY API ──
document.addEventListener("visibilitychange", () => {
    if (document.hidden) {
        console.log("Tab is hidden");
    } else {
        console.log("Tab is visible");
    }
});

// ── WEB WORKERS ──
// main.js
const worker = new Worker("worker.js");
worker.postMessage({ data: [1, 2, 3] });
worker.onmessage = (e) => {
    console.log("Result:", e.data);
};

// worker.js
self.onmessage = (e) => {
    const result = e.data.data.map(x => x * 2);
    self.postMessage(result);
};

// ── SERVICE WORKER (PWA) ──
// Register
const registration = await navigator.serviceWorker.register("/sw.js");

// sw.js
self.addEventListener("install", (event) => {
    event.waitUntil(
        caches.open("v1").then((cache) => {
            return cache.addAll(["/", "/style.css", "/app.js"]);
        })
    );
});

self.addEventListener("fetch", (event) => {
    event.respondWith(
        caches.match(event.request).then((response) => {
            return response || fetch(event.request);
        })
    );
});

// ── URL API ──
const url = new URL("https://example.com/path?name=John&age=30#section");
url.hostname;   // "example.com"
url.pathname;   // "/path"
url.searchParams.get("name");  // "John"
url.searchParams.set("page", "2");
url.toString();  // "https://example.com/path?name=John&age=30&page=2#section"

// ── URLSearchParams ──
const params = new URLSearchParams(window.location.search);
params.get("q");
params.set("page", "2");
params.append("filter", "active");
params.has("q");
params.delete("q");
params.toString();  // "page=2&filter=active"
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                JAVASCRIPT BEST PRACTICES                      │
│                                                               │
│  1. Always use const/let, never var                          │
│  2. Always use === instead of ==                             │
│  3. Use async/await instead of callbacks                     │
│  4. Use optional chaining (?.) for safe property access      │
│  5. Use nullish coalescing (??) for defaults                 │
│  6. Use template literals for string concatenation           │
│  7. Use destructuring for cleaner code                       │
│  8. Use array methods (map, filter, reduce) over for loops   │
│  9. Use event delegation for dynamic elements                │
│ 10. Sanitize user input (prevent XSS)                        │
│ 11. Use strict mode ("use strict")                           │
│ 12. Handle errors (try/catch, .catch for promises)           │
│ 13. Use modules (import/export) for code organization        │
│ 14. Debounce/throttle expensive events (scroll, resize)      │
│ 15. Use IntersectionObserver for scroll-based features       │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **MDN Web Docs (JS):** https://developer.mozilla.org/en-US/docs/Web/JavaScript
- **JavaScript.info:** https://javascript.info
- **Eloquent JavaScript:** https://eloquentjavascript.net (free book)
- **You Don't Know JS:** https://github.com/getify/You-Dont-Know-JS (free books)
- **Can I Use:** https://caniuse.com — Browser support
- **ECMAScript Spec:** https://tc39.es/ecma262/

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
