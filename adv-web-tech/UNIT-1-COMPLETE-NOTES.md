# UNIT 1 — JavaScript & Node.js (Complete Intuition-First Notes)

> Goal of this file: After reading this **once**, you should *understand* (not memorize) every topic from Unit 1. Every concept is built from the ground up — first the **intuition / analogy**, then the **technical definition**, then the **exam-ready bullet points**, then **why it matters**.
>
> The five source PDFs are: *JavaScript Revolution*, *Node.js*, *The Node Ecosystem*, *event*, *express*. All of them are merged here in a logical learning order.

---

## TABLE OF CONTENTS

1. The Three Pillars of the Web (HTML, CSS, JS) — the foundation
2. What is JavaScript, really? Its purpose
3. The JavaScript Revolution — the full timeline
4. Advantages of JavaScript
5. Anatomy of a Modern JavaScript App (architecture)
6. What is Node.js? (and what it is NOT)
7. Why Node.js is fast — V8 + Libuv explained
8. Node.js vs JavaScript (the difference table, fully explained)
9. The Node Ecosystem (NPM, Babel, ECMAScript, Nodemon, Debugging)
10. Node.js Modules (Core / Local / Third-party) + `require` & `exports`
11. Important Core Modules (`http`, `url`, `fs`, `path`, `querystring`, `util`)
12. Async Programming — Callbacks, Non-Blocking I/O
13. The Event Loop — the heart of Node.js
14. EventEmitter — events on the server
15. Buffers, Streams, Clusters
16. Express.js — the web framework on top of Node
17. Routing in Express
18. Response methods
19. Middleware (the most important Express concept)
20. Exam-style quick-recall sheet

---

# 1. The Three Pillars of the Web

> **Intuition:** Imagine building a house.
> - **HTML** = the bricks and rooms (the *structure* — what exists on the page).
> - **CSS** = the paint, furniture, lighting (the *look* — how it appears).
> - **JavaScript** = the electricity, plumbing, doorbell (the *behavior* — what happens when you interact).
>
> Take any one away and the website still "exists" but doesn't *work* properly.

| Pillar | Role | Example |
|---|---|---|
| **HTML** (HyperText Markup Language) | Defines the **content** | `<h1>Hello</h1>` puts a heading on the page |
| **CSS** (Cascading Style Sheets) | Tells the browser **how to display** content | Make heading red, centered, 30px |
| **JavaScript** | Makes content **interactive** + models its behavior | When user clicks a button, change the heading |

**Together** they make every website. They run inside the **browser** (which is the user's window into the web).

---

# 2. What is JavaScript, really?

### Intuition
A web page without JavaScript is like a printed newspaper — you can look at it, but you can't *do* anything. Add JavaScript and the newspaper becomes a tablet — you can scroll, tap, drag, search, and the page reacts to you *without reloading*.

### Technical definition
**JavaScript (JS)** is a *scripting language* used to develop web pages. "Scripting" means it is interpreted at runtime — you don't have to compile it ahead like C++. It was developed at **Netscape** in **1995 by Brendan Eich in just 10 days**. It allows developers to create **dynamic and interactive** web pages.

### Real-world example (intuition)
- **Google Maps**: When you click and drag the map, it zooms and pans instantly. JavaScript does this on **your** machine, in the browser, without going back to Google's servers for every drag. That instant feel = JavaScript.
- **Instagram**: Liking a post turns the heart red instantly — that's JavaScript reacting to the click before the server even confirms.

### What JS can do today (beyond browsers)
1. **Web servers** — through **Node.js** (we'll see this in detail below).
2. **Games** — using libraries like **EaselJS**.
3. **Art & graphics** — using HTML5's `<canvas>` element drawn on with JS.
4. **IoT, robots, maker projects** — through Node.js ecosystem.
5. **Smart watches** — e.g. **Pebble.js**.
6. Mobile apps — React Native, Ionic.

Key idea: **JavaScript started in the browser but now runs everywhere.**

---

# 3. The JavaScript Revolution — the full timeline

> **Intuition:** Imagine a humble bicycle (1995 JS — used only for tiny webpage tricks like form validation) slowly evolving into a fleet of cars, trucks, planes, and rockets (today's JS — runs servers, mobile apps, IoT, robots). That evolution is the **revolution**.

### Stage 1 — Birth (1995)
- Brendan Eich at Netscape needs a quick scripting language for the browser.
- Writes JavaScript in **10 days**.
- Originally just used for things like checking if a form field is empty before submitting.

### Stage 2 — AJAX (early 2000s) — the turning point
- **AJAX** = **A**synchronous **Ja**vaScript **a**nd **X**ML.
- **Before AJAX:** every time you wanted new data (e.g. searching), the entire page had to *reload*. The screen would go blank, the URL would change, you'd wait.
- **After AJAX:** JavaScript could fetch fresh data from the server *in the background* and update only the part of the page that changed.
- This made Gmail, Google Maps, Facebook feel like apps instead of documents.
- **Intuition:** Before AJAX = a paper letter (write, send, wait days). After AJAX = WhatsApp (live chat).

> Before AJAX, **JavaScript could not save/persist data** by itself — to keep data you had to submit a form to the server and wait for a refresh.

### Stage 3 — SPAs (Single Page Applications)
- The idea: load **one** HTML page once, then use JavaScript to swap content as user clicks around.
- Result: app-like, no white flashes between pages.
- Examples: Gmail, Trello, Spotify Web Player.

### Stage 4 — Node.js (2009) — JS escapes the browser
- Created by **Ryan Dahl in 2009**.
- Lets you run JavaScript on the **server** (not just in browsers).
- Result: one developer can now write **frontend + backend** in the same language → "**full-stack development with a single language**".

### Stage 5 — Mobile (React Native, Ionic)
- Frameworks let you write a mobile app *once* in JavaScript and run it on **both Android and iOS** ("cross-platform").
- Saves development time, allows code reuse.

### Stage 6 — NPM
- **NPM** = Node Package Manager. The world's **largest package registry** — millions of reusable code packages.
- Developers don't have to rebuild common things (auth, image upload, date parsing) — they just `npm install` someone else's solution.

### Stage 7 — Hardware / IoT
- Projects like **Arduino, Tessel, Espruino, NodeBots** push JavaScript onto microcontrollers and robots. JS as the language of embedded systems is no longer crazy.

### Why is this called a *revolution*?
Because JavaScript went from "a tiny browser language for form validation" to "the universal language of computing" in ~30 years. That's the revolution.

---

# 4. Advantages of JavaScript

### 1. Performance — Just-in-Time (JIT) compilation
- Modern JS engines (like Chrome's V8) **compile JS to machine code at runtime**.
- "Just-in-time" = compile *as it runs*, smartly optimizing hot code paths.
- Result: runtime speed is **close to C/C++**, even though you write it like a scripting language.
- **Intuition:** The engine watches what code runs often, and rewrites that code into super-fast native instructions on the fly.

### 2. Objects — Prototypal Inheritance
- Most languages use **class-based inheritance** (Java, C#): "a Dog *is a* Animal — defined ahead of time".
- JavaScript uses **prototypal inheritance**: every object has a *prototype* — another object it inherits from. You walk up the **prototype chain** until you find what you need.
- **Intuition:** Imagine asking your dad for help. If he doesn't know, he asks his dad. If grandfather doesn't know, he asks his dad. That chain of "ask the parent" is the prototype chain.

### 3. Syntax — familiar to C-family programmers
- JS uses `{ }` for blocks, `;` to end statements, `if`/`for`/`while` like C, C++, Java, C#, PHP.
- So if you've used any of those, JS feels familiar immediately.

### 4. Events — runs on an event loop
- In other languages a long-running task (like reading a file) **blocks** everything.
- In JS, those tasks happen *concurrently* via the **event loop** (covered in detail later).
- Result: the page/server stays responsive while waiting for slow things.

### 5. Reusability — most portable code on Earth
- JS runs in every browser on every device. So the same code can work on Windows, Mac, Linux, Android, iOS browsers.
- This makes JS code the **most reusable** code around.

---

# 5. Anatomy of a Typical Modern JavaScript App

> **Intuition:** A real web app is not just one piece of code on one machine — it's a *city* of small, specialized buildings (servers) talking to each other.

The PDF lists these pieces of a modern app:

| Layer | Role | Analogy |
|---|---|---|
| **Client (Browser)** | User's device that sees the UI | The customer |
| **CDN (Content Delivery Network)** | Caches static files (images, JS, CSS) close to the user | Local warehouse with copies of products |
| **App server / CMS** | Routes requests, delivers pages | The shop counter |
| **Black-box JSON RESTful Web Service Layer** | The API — talks to the database, returns data as JSON | The kitchen — takes orders, returns food |
| **Third-party APIs** | Outside services your app uses (Stripe, Google Maps, Twilio) | Suppliers |
| **VPN / Firewall** | Protects the database from the public internet | Security guards |
| **Data store** | The database — where data is permanently saved | The warehouse |

### Flow (intuition)
1. You type a URL → request goes to App server.
2. App server returns the HTML/JS shell from CDN.
3. Browser then fires AJAX requests → service layer.
4. Service layer goes through firewall → fetches data from the database.
5. Data comes back as **JSON** → browser uses JS to render it.

This is why understanding **HTTP, JSON, REST, async** matters — they are the wiring of this city.

---

# 6. What is Node.js?

### The single most important sentence
> **Node.js is NOT a language and NOT a framework. It is a *runtime environment* that lets you run JavaScript code outside the browser.**

### Intuition
Imagine JavaScript was originally a fish that could only live in one pond — the browser. Node.js is a *spacesuit* that lets the same fish go and live anywhere — on your laptop, on a server, even on a Raspberry Pi.

### Key facts
- **Open source**, **cross-platform** (works on Windows, Mac, Linux).
- Built on top of **Chrome's V8 JavaScript engine** (the same engine that runs JS in Chrome).
- Free.
- Provides **fast & highly scalable** services.
- Source code in Node.js feels **consistent and clean**.
- It can **connect to databases** (browser JS cannot do this directly).
- Used mostly for **building APIs** (Application Programming Interfaces) that talk to web apps and mobile apps.
- **Companies using Node.js:** Netflix, Walmart, PayPal, Uber, LinkedIn, Trello, Medium, eBay.
- Code/syntax is similar to JavaScript but **not exactly the same** (because Node has extra modules like `fs` that browsers don't have, and lacks `window`/`document`).

### Why is Node.js so popular?
1. Built on **V8** — execution time is very fast.
2. Mostly used for **APIs** (and for APIs it is *superfast*).
3. Same database can serve web app + mobile app via one Node API.
4. Easy to learn for anyone who knows JavaScript.
5. With Node + JS → **you become a full-stack developer with one language**.

### Where is Node.js commonly used?
- Complex single-page applications.
- Real-time chats (e.g. WhatsApp Web style).
- Real-time collaboration tools (Google Docs–like).
- JSON API-based applications.
- Streaming apps (Netflix-style video streaming pipelines).
- IoT (small devices talking to each other).

### Success Stories (from PDF)
- **LinkedIn** moved from Rails to Node → cut servers from **30 to 3**, and got up to **20× speedup**. Frontend and backend mobile teams could be **combined**.
- **PayPal** moved Java → Node → built apps almost **2× as fast with fewer people**, doubled requests/second, **35% decrease in average response time**.
- **Walmart, Yahoo, Groupon, Uber** also use Node.js heavily.

### Advantages of Node.js (the exam list)
1. **Less learning curve** — if you know JS, you know most of Node.
2. **Fast development** — huge package ecosystem speeds up building.
3. **Scalability** — handles many simultaneous connections via the event loop.
4. **High performance** — V8 + non-blocking I/O.
5. **Real-time applications** — perfect for chats, live dashboards.
6. **Great for microservices** — small focused services that talk via HTTP.
7. **Easy maintainability** — clean, modular code.
8. **Extensive libraries** — npm has millions.
9. **Vast community** — easy to find help/answers.
10. **Cross-platform** — runs on Windows, Mac, Linux.
11. **Highly extensible** — easy to add features via modules.

---

# 7. Why Node.js is so fast — V8 + Libuv

### V8 Engine (the brain)
- Developed by **Google**, also used in the **Chrome** browser.
- It **compiles JavaScript directly to machine code** (not interpreted line-by-line).
- That's why JS execution in Node feels almost as fast as compiled C++.

### Libuv (the lungs)
- A **cross-platform, open-source library written in C**.
- Responsible for the **asynchronous, non-blocking** nature of Node.js.
- Provides the **event loop** and a **thread pool** under the hood, so I/O work (file reads, DB calls, network) can happen *concurrently* even though JS is single-threaded.
- Originally made for Node.js, now also used by **Luvit, Julia, uvloop**.

### Intuition for V8 + Libuv together
Think of Node as a restaurant:
- **V8** = the chef who cooks JS code very fast.
- **Libuv** = the team of waiters and kitchen helpers who handle the slow stuff (going to the market, washing dishes) so the chef never stops cooking.

That's why a single-threaded language can serve thousands of users at once.

---

# 8. Node.js vs JavaScript (Differences Table — explained)

| Feature | JavaScript | Node.js |
|---|---|---|
| **Definition** | Open-source, cross-platform, *interpreted*, lightweight scripting **language** | Cross-platform, open-source JS **runtime environment** that lets JS run on a server |
| **Type** | A programming language; runs in a browser engine | An interpreter + environment with libraries that JS programs can use |
| **Dedicated Server** | Generally used **client-side** (in the browser) | Generally used **server-side** |
| **Community** | Browser/web community | All Node projects = JS community offshoot focused on backend |
| **Running engines** | Can run on any JS engine — **SpiderMonkey** (Firefox), **V8** (Chrome), **JavaScriptCore** (Safari) | **Only V8** — Node always runs on V8 |
| **Used for** | Building **network-centric** front-end applications (web pages) | **Data-intensive real-time** applications running on multiple platforms |
| **Languages used to build it** | A newer version of ECMAScript that runs on V8 (V8 itself is written in C++) | Built using **C, C++, and JavaScript** |
| **Modules** | Frameworks like TypedJS, RamdaJS | Modules like Lodash, Express — imported via **npm** |
| **Companies that use it** | Google, Shopify, Udacity, Sendgrid, Groupon, Okta, Instacart | Netflix, Hapi, Walmart, PayPal, LinkedIn, Trello, Medium, eBay |

### Intuition
- **JavaScript** = the language you speak.
- **Node.js** = a special place (with extra tools) where that language can be spoken to do new things (run a server, talk to files, etc.).

---

# 9. The Node Ecosystem

> *Ecosystem* = all the tools, libraries, and conventions that grow around Node.js to make development pleasant. It's like the ecosystem of plants & animals around a river — they all support each other.

The ecosystem consists of:

## 9.1 NPM (Node Package Manager)
- **Default package manager** for Node.js — comes preinstalled with Node.
- Lets developers **discover, install, and manage** third-party libraries and tools.
- Makes **reusing code** very easy.
- Maintained at **http://npmjs.org**.
- The **fastest growing** package manager — see http://www.modulecounts.com.
- Runs through the command line (`npm install <package>`).
- Allows retrieving modules from the **public package registry**.

### Intuition
NPM is like the **App Store** for code. You don't write a login system from scratch — you `npm install passport` and use it.

## 9.2 Babel (the transpiler)
- A **transpiler** = a tool that takes new code and rewrites it into old-style code that older runtimes/browsers understand.
- Babel lets developers **write modern JavaScript** (using newest ECMAScript features like `class`, `async/await`, `optional chaining`).
- Then Babel **transforms** that modern code into **backward-compatible** code that runs on old browsers and old Node.js versions.

### Intuition
Babel is a **time machine translator**. You write 2026-style JS; Babel translates it down to "1999 internet" JS so even ancient browsers understand.

## 9.3 ECMAScript
- **ECMAScript = the *specification* / standard / set of rules** for a scripting language.
- **JavaScript is the implementation** of these standards — i.e., JS follows the ECMAScript spec.
- Ensures **browser compatibility and uniformity** — every browser's JS engine speaks the same language.
- **ECMA** stands for **European Computer Manufacturer Association** (the body that publishes the standard).

### Intuition
- ECMAScript = the **rule book** for cricket.
- JavaScript = how a particular **team plays** cricket according to that rule book.

## 9.4 Nodemon
- A development tool that **monitors changes** to your Node.js application's files.
- **Automatically restarts** the server whenever it detects a file change.
- **Eliminates** the need to manually stop and restart Node every time you edit code.

### Intuition
Without Nodemon: edit code → stop server (Ctrl+C) → start server (`node app.js`) → repeat 1000 times a day. Painful.
With Nodemon: edit code → save → server auto-restarts. You never touch the terminal.

## 9.5 Debugging
- Tools used: **Visual Studio Code (VS Code), Node Inspector, Chrome DevTools** simplify finding bugs.
- Node provides **built-in debugging** with the `--inspect` flag (e.g. `node --inspect app.js`).
- This opens a debugging interface where you can pause execution, watch variables, step through code — same way you'd debug Chrome.

## 9.6 Express.js (covered in depth in Section 16)
- Express is a **minimal and flexible Node.js web application framework**.
- Provides a **robust set of features** for web and mobile applications.
- Provides essential middleware for **routing, handling HTTP requests, managing cookies**, and more.
- Provides a **thin layer** of fundamental web app features **without obscuring** Node.js features.
- It's basically the **standard** way to build a web server in Node.

## 9.7 Async Programming (covered in Section 12)
- Node.js leverages **asynchronous, non-blocking I/O** operations → highly efficient at handling many concurrent connections.

---

# 10. Node.js Modules

### Intuition
A **module** is just a JavaScript file that exposes some functionality you can reuse elsewhere. It's like a **toolbox** — you don't carry every tool in your pocket; you grab the toolbox when you need a hammer.

### Definition
> A module in Node.js is a **simple or complex functionality organized in single or multiple JavaScript files** which can be **reused** throughout the Node.js application.

### The 3 types of modules

| Type | Where it comes from | How to use |
|---|---|---|
| **Core / Built-in modules** | Ship with Node itself | `const http = require('http')` — no install needed |
| **Local modules** | Files *you* create in your project | `const myLog = require('./Log.js')` — relative path |
| **Third-party / External modules** | Installed from npm | `npm install express` then `const express = require('express')` |

## 10.1 Core (Built-in) Modules
- Distributed **with Node.js itself**.
- Maintained by **core contributors** to Node.
- Only change with **new releases** of Node.
- No installation required.

### Example — HTTP module
```js
const http = require("http");
```
- Allows Node apps to **transfer data using HyperText Transfer Protocol (HTTP)**.
- Lets you create an HTTP server that **listens on a port** and **sends responses back to clients**.

## 10.2 Local Modules
- Modules **you define** in your own project.
- Make your code **easily reusable**.
- Loaded with `require()` just like core modules, BUT you must **specify the file path**.

```js
var mynewModule = require('./Log.js');  // './' = root folder
mynewModule.info('Node.js started');
```
- The dot (`.`) at the start means *current/root folder*.
- The `Log.js` file must export the `info` function for this to work.

### Example: Creating a custom module (`circle.js`)
```js
// circle.js
const { PI } = Math;

exports.area = (r) => PI * r ** 2;
exports.circumference = (r) => 2 * PI * r;
```

```js
// app.js (somewhere else)
const circle = require('./circle.js');
console.log(`The area of a circle of radius 4 is ${circle.area(4)}`);
```

### Intuition for `exports` and `require`
- `exports.something = ...` = "I'm publishing this from my module so others can use it."
- `require('./file.js')` = "Import everything that file published."

It's literally an import/export system between files.

## 10.3 Third-party / External Modules
- Also known as **third-party modules**.
- Need a **package manager** (Node uses **npm** by default) to manage them.
- Downloaded via **NPM**.
- Can be installed **inside a project** (local install) or **globally** (system-wide).

### Popular third-party modules
- **Express** — web framework.
- **Socket.io** — real-time communication (chat apps).
- **Mongoose** — talks to MongoDB databases easily.
- (Others: lodash, axios, passport, dotenv, jsonwebtoken …)

---

# 11. Important Core Modules in Node.js

> These are the modules you should know by name + 1-line purpose. Asked very commonly in exams.

| Core Module | What it does |
|---|---|
| `http` | Includes classes, methods, and events to create a Node.js HTTP server |
| `https` | Same as `http` but for **secure HTTPS** communication (encrypted) |
| `url` | Methods for **URL resolution and parsing** |
| `querystring` | Methods to deal with **query strings** (the `?key=value&...` part of URLs) |
| `path` | Methods to deal with **file paths** and directory structures |
| `fs` | Classes, methods, and events to work with **file I/O** (read/write/delete files) |
| `util` | Utility functions useful for programmers (debugging helpers, formatting, etc.) |

## 11.1 `http` module — closer look
- Creates an HTTP server that listens to ports.
- Sends responses back to clients.
- Syntax: `const http = require("http")`.

## 11.2 `url` module — closer look
- Used for **parsing** URLs.
- Built-in module — no npm install.
- `url.parse(addressString)` returns a URL **object** with each part of the URL as a property (host, path, query, etc.).
- Syntax: `const url = require('url')`.

### Intuition
URL parsing example:
```
https://shop.com/cart?item=apple&qty=2
```
After `url.parse()` you get:
```js
{
  protocol: 'https:',
  host: 'shop.com',
  pathname: '/cart',
  query: 'item=apple&qty=2'
}
```
Now you can read each piece without manual string slicing.

---

# 12. Async Programming, Callbacks & Non-Blocking I/O

This is *the* most important conceptual block in Unit 1. Take your time here.

## 12.1 Synchronous vs Asynchronous (intuition first)

### Synchronous = standing in queue
You go to a bank counter. You stand in line. The person ahead of you takes 10 minutes. You **cannot** do anything else — you just wait. When their turn ends, your turn starts. Each task **blocks** the next.

### Asynchronous = food delivery
You order pizza. The delivery guy goes off to bring it. You don't sit at the door waiting — you watch TV, do laundry, scroll Instagram. When pizza arrives (the **callback**), you stop what you're doing and eat. Multiple things happen at the same time.

> **Node.js is the second one.** It gives every "I/O" task to someone else (the OS via libuv), keeps running other code, and only comes back when the result is ready.

## 12.2 Definitions

### Async Programming
> In async programming, a task **initiates an operation and then continues its execution without waiting** for that operation to complete. The program doesn't block; other tasks can continue executing simultaneously. When the asynchronous operation finishes, a **callback function or a promise** is used to handle the result or trigger further actions.

### Non-Blocking model
> Enabled by concurrency in handling, made possible using **callbacks and the event loop**. Callbacks are scheduled once the function has completed execution so that other functions can be completed without blocking.

## 12.3 Blocking vs Non-Blocking

### Blocking
- **Blocking** is when execution of additional JavaScript in the Node.js process **must wait** until a non-JavaScript operation completes.
- Happens because the **event loop is unable to continue running JavaScript** while a blocking operation is occurring.
- In Node.js, JS that performs poorly because it is **CPU intensive** (heavy math, loops) — *not* waiting on I/O — is **not** typically called "blocking".
- The most common blocking operations are **synchronous methods** in the Node.js standard library that use **libuv** (e.g. `fs.readFileSync`).
- **Native modules** may also have blocking methods.
- All I/O methods in Node's standard library provide **asynchronous (non-blocking) versions** that accept callback functions. Blocking versions usually have names ending with **`Sync`** (e.g. `readFileSync`).

### Non-Blocking
- Refers to programs that do **not block** the execution of further operations.
- Non-Blocking methods are executed **asynchronously**.
- "Asynchronously" means the program may **not** necessarily execute line by line.
- The program **calls a function and moves to the next operation** without waiting for it to return.

### Example — `readFile()`
```js
// Non-blocking
fs.readFile('big.txt', (err, data) => {
  console.log(data);
});
console.log('I run first!');  // This prints BEFORE 'data' is logged
```
The console first prints `"I run first!"`, then later prints the file contents — because file reading happens "in the background".

## 12.4 Callback — what is it really?
- A **callback** is just a function you pass to another function, to be called *later* — usually when an async operation finishes.
- Naming convention in Node: callbacks take `(err, result)` — first argument is error (if any), second is the data.

```js
fs.readFile('user.json', (err, data) => {
  if (err) return console.error(err);
  console.log('Got data:', data);
});
```

### Intuition
You give someone your phone number and say "**call me back** when the order is ready". You don't sit in the shop waiting. The function (callback) is called *back* when the work is done.

---

# 13. The Event Loop — the heart of Node.js

> If you understand only one thing in Unit 1, make it this.

## 13.1 Why does Node have an event loop?
Because JavaScript is **single-threaded** — meaning it can only execute one piece of code at a time. So how does Node handle thousands of users at once? Answer: **the event loop**.

## 13.2 Definition
> The **event loop** is what allows Node.js to perform **non-blocking I/O operations** — despite the fact that JavaScript is single-threaded — by **offloading operations to the system kernel** whenever possible.

When Node.js starts, it:
1. Initializes the event loop.
2. Processes the provided input script (or drops into the REPL).
3. The script may make async API calls, schedule timers, or call `process.nextTick()`.
4. Then the event loop **begins processing**.

It works on a **single-threaded concept** but can perform **many I/O operations concurrently with the help of the OS**.

## 13.3 Phases of the Event Loop

The event loop runs in **6 phases**, in this order, on every "tick":

| Phase | What happens here |
|---|---|
| **timers** | Executes callbacks scheduled by `setTimeout()` and `setInterval()` |
| **pending callbacks** | Executes I/O callbacks **deferred to the next loop iteration** |
| **idle, prepare** | Used **internally only** (not for application code) |
| **poll** | Retrieves new I/O events; executes I/O-related callbacks (almost all, except close callbacks, ones scheduled by timers, and `setImmediate()`); **Node will block here when appropriate** |
| **check** | `setImmediate()` callbacks are invoked here |
| **close callbacks** | Some close callbacks, e.g. `socket.on('close', ...)` |

> **Mnemonic:** **T**ime-**P**ass-**I**n-**P**ool-**C**heck-**C**lose → Timers, Pending callbacks, Idle/prepare, Poll, Check, Close callbacks.

### Intuition
Imagine a hotel receptionist with 6 trays on her desk:
- **Tray 1 — Timers:** "Wake-up calls"
- **Tray 2 — Pending callbacks:** Yesterday's leftover messages
- **Tray 3 — Idle, prepare:** Internal hotel paperwork
- **Tray 4 — Poll:** New mail/incoming guests
- **Tray 5 — Check:** Urgent tasks marked "do immediately after mail"
- **Tray 6 — Close callbacks:** Guests checking out

She processes tray 1, then 2, then 3… and loops back forever. That's the event loop.

---

# 14. EventEmitter — Events on the Server

> Just like the **browser** is full of events (mouse clicks, keypresses, mouse moves), the **server side** also needs an event system. Node.js provides this through the built-in **`events`** module, specifically the **`EventEmitter`** class.

## 14.1 Why?
On the front-end, events drive everything: button click → run code, keyboard press → react. On the backend, similar things happen: an HTTP request comes in, a file finishes uploading, a database connection closes. We want the **same publish/subscribe pattern** on the server.

## 14.2 How to use it

```js
const EventEmitter = require('node:events');
const eventEmitter = new EventEmitter();
```

Now `eventEmitter` has two important methods:
- **`on(eventName, callback)`** — *subscribe*. "When event X happens, run this function."
- **`emit(eventName, ...args)`** — *publish*. "Trigger event X right now."

### Simple example
```js
eventEmitter.on('start', () => {
  console.log('started');
});

eventEmitter.emit('start');  // prints "started"
```
- `on('start', ...)` registers a listener.
- `emit('start')` fires the event → the listener runs.

### Passing arguments to event handlers
```js
eventEmitter.on('start', (number) => {
  console.log(`started ${number}`);
});

eventEmitter.emit('start', 23);  // prints "started 23"
```

### Multiple arguments
```js
eventEmitter.on('start', (start, end) => {
  console.log(`started from ${start} to ${end}`);
});

eventEmitter.emit('start', 1, 100);  // "started from 1 to 100"
```

## 14.3 Other useful EventEmitter methods

| Method | Purpose |
|---|---|
| `once(name, cb)` | Add a **one-time** listener — runs only on the first emit, then auto-removes |
| `removeListener(name, cb)` / `off(name, cb)` | Remove a specific event listener from an event |
| `removeAllListeners(name)` | Remove **all** listeners for that event |

### Intuition
- `on` = "always tell me when X happens"
- `once` = "tell me only the **next** time X happens"
- `off` = "stop telling me"

## 14.4 Real-world examples
- **HTTP servers** emit a `'request'` event each time a client connects.
- **File system operations** emit `'data'`, `'end'`, `'error'`.
- **Database connections** emit `'connected'`, `'disconnected'`, `'error'`.

When an event occurs, the corresponding listener's callback is executed **asynchronously**.

---

# 15. Buffers, Streams, Clusters

These are advanced Node.js concepts but Unit 1 introduces them.

## 15.1 Buffer & Stream

### Buffer
- Node.js provides the **Buffer API** to handle **binary data** (raw bytes — images, video, audio, encrypted data).
- A `Buffer` is essentially a **chunk of memory** outside the V8 heap, holding raw binary.
- Allows **efficient handling of binary data and large amounts of data**.

### Stream
- A **stream** processes data in **small chunks** instead of loading the whole thing into memory.
- Reduces **memory overhead** and improves **performance**.

### Intuition
- **Without streams:** to drink a swimming pool of water, you carry the entire pool inside the house, then drink (impossible — house too small).
- **With streams:** you connect a hose and drink chunk by chunk as it flows. Memory-friendly.
- **Buffer** = the cup that holds *one chunk* at a time as it flows through the hose.

Common use case: video streaming on Netflix — you don't download the whole movie before playing; chunks arrive and play.

## 15.2 Clusters

### Problem
Node.js is single-threaded → by default uses **only 1 CPU core**, even if your machine has 8 cores.

### Solution: the `cluster` module
- The **Cluster module** allows applications to take advantage of **multi-core processors**.
- It does this by **creating child processes**, each running on a separate core.
- Distributes the **workload across multiple cores**.
- Improves **application performance and scalability**.

### Intuition
1 cashier at a supermarket = slow. 8 cashiers (one per core) = fast. Cluster spawns 8 cashiers and routes customers (requests) among them.

---

# 16. Express.js — the Web Framework on top of Node

## 16.1 Why do we need Express?
Plain Node's `http` module works but is **low-level** — for every URL, every HTTP method, every cookie, you write boilerplate. Express wraps this complexity in clean, reusable patterns.

## 16.2 What Express is
- The **most popular backend framework for Node.js**, an extensive part of the JS ecosystem.
- Designed to build **single-page, multi-page, and hybrid web applications**.
- Has become the **standard** for developing backend applications with Node.

### Web Applications
> Express is a **minimal and flexible Node.js web application framework** that provides a **robust set of features** for web and mobile applications.

### APIs
> With a myriad of HTTP utility methods and middleware at your disposal, creating a **robust API** is quick and easy.

### Performance
> Express provides a **thin layer** of fundamental web application features, **without obscuring Node.js features** that you know and love.

### Frameworks
Many popular frameworks are built **on top of Express** (e.g. NestJS, Sails, Feathers).

## 16.3 The smallest possible Express server
```js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(3000);
```
That's a complete server.
- `require('express')` loads the framework.
- `express()` creates an **app** object.
- `app.get('/', handler)` says "when someone GETs the root URL, run this handler".
- `app.listen(3000)` starts the server on port 3000.

---

# 17. Routing in Express

### Definition
> **Routing** refers to how an application's **endpoints (URIs)** respond to client requests.

You define routing using methods of the Express **app object** that **correspond to HTTP methods**, e.g.:
- `app.get()` — handle **GET** requests
- `app.post()` — handle **POST** requests
- `app.put()` — handle **PUT** requests
- `app.delete()` — handle **DELETE** requests

### Intuition
A **route** is like an *address* + *door*: when a request arrives at `/users` with the verb `GET`, Express knows which "room" (handler function) to send it into.

### Example — a basic route
```js
const express = require('express');
const app = express();

// respond with "hello world" when a GET request is made to the homepage
app.get('/', (req, res) => {
  res.send('hello world');
});
```

### Example — GET and POST on the same path
```js
// GET method route
app.get('/', (req, res) => {
  res.send('GET request to the homepage');
});

// POST method route
app.post('/', (req, res) => {
  res.send('POST request to the homepage');
});
```
Same URL `/`, **different verbs** → different handlers.

### Multiple callbacks per route
> Routing methods can have **more than one callback function** as arguments. With multiple callbacks, it's important to provide `next` as an argument to the callback function and then call `next()` within the body of the function to **hand off control** to the next callback.

```js
app.get('/', (req, res, next) => {
  console.log('first handler');
  next();  // pass control to the next handler
}, (req, res) => {
  res.send('second handler');
});
```

### Route methods come from HTTP methods
A **route method** is derived from one of the HTTP methods, attached to an instance of the **express class**.

### The `req` and `res` objects
- `req` (request) — what the client sent: URL, headers, body, query parameters, cookies.
- `res` (response) — what we send back: data, status codes, headers, files.

---

# 18. Response Methods

The methods on the response object (`res`) **send a response to the client and terminate the request-response cycle**. If none of these methods is called, the **client request will be left hanging** forever.

| Method | What it does |
|---|---|
| `res.download()` | Prompt a **file** to be downloaded |
| `res.end()` | **End** the response process (no data) |
| `res.json()` | Send a **JSON** response |
| `res.jsonp()` | Send a JSON response with **JSONP** support (cross-domain) |
| `res.redirect()` | **Redirect** a request to another URL |
| `res.render()` | Render a **view template** (HTML page) |
| `res.send()` | Send a response of various types (string, object, buffer) |
| `res.sendFile()` | Send a **file** as an octet stream |
| `res.sendStatus()` | Set response **status code** and send its string representation as the response body |

### Intuition
You're a waiter (`res`):
- `res.send` = bring whatever the customer ordered.
- `res.json` = bring it specifically as a JSON dish.
- `res.sendFile` = bring an actual file (e.g. a PDF).
- `res.redirect` = send the customer to another restaurant.
- `res.end` = tell the customer "we're done, leave please".
- `res.render` = cook an HTML page from a template and serve it.

---

# 19. Middleware — the *most important* Express concept

> If routing is "where" the request goes, **middleware** is the "what happens **on the way**" to the destination.

## 19.1 Definition

> Express is a **routing and middleware** web framework that has minimal functionality of its own: an **Express application is essentially a series of middleware function calls**.

> Middleware functions are functions that have access to the **request object (`req`)**, the **response object (`res`)**, and the **next middleware function** in the application's request-response cycle.

The next middleware function is **commonly denoted by a variable named `next`**.

## 19.2 Intuition — assembly line of workers
A request comes into your factory (Express). Before reaching the final station (your route handler), it passes through a chain of workers (middleware):
1. Worker 1: logs the request.
2. Worker 2: checks the user is logged in.
3. Worker 3: parses the JSON body.
4. Worker 4: compresses the response.
…and finally → your route handler.

Each worker either:
- Does its small job and **calls `next()`** to send the request along, **or**
- **Stops the line** by sending a response (e.g. "you're not logged in, 401 Unauthorized") — request never reaches the rest.

## 19.3 What middleware functions can do
- **Execute any code.**
- Make **changes to the request and response objects**.
- **End the request-response cycle.**
- **Call the next middleware** function in the stack.

> If the current middleware function does **not end** the request-response cycle, it **must call `next()`** to pass control to the next middleware function. **Otherwise, the request will be left hanging.**

## 19.4 Anatomy of a middleware call
```
app.get('/',  function(req, res, next) {  next();  })
    │   │           │    │     │
    │   │           │    │     └── 'next' callback (call it to pass control)
    │   │           │    └── 'res' = HTTP response
    │   │           └── 'req' = HTTP request
    │   └── path/route the middleware applies to
    └── HTTP method the middleware applies to
```

## 19.5 Five types of middleware

1. **Application-level middleware**
2. **Router-level middleware**
3. **Error-handling middleware**
4. **Built-in middleware**
5. **Third-party middleware**

### 19.5.1 Application-level middleware
- Bound to an instance of the **app object** using **`app.use()`** and **`app.METHOD()`** functions, where `METHOD` is the HTTP method (e.g. `get`, `put`, `post`, all lowercase).
- A middleware with **no mount path** runs for **every request** that hits the app.

```js
const express = require('express');
const app = express();

app.use((req, res, next) => {
  console.log('Time:', Date.now());
  next();
});
```
This logs the time on **every** incoming request.

### 19.5.2 Router-level middleware
- Like application-level middleware, but bound to an **`express.Router()`** instance instead of the whole app.
- Useful for grouping routes (e.g. `/admin/*` routes share the same auth middleware).

### 19.5.3 Error-handling middleware
- Has a **special signature with 4 arguments**: `(err, req, res, next)`.
- Express recognizes a function as an error handler **only if it has 4 args**.

```js
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```

### 19.5.4 Built-in middleware
- Starting with **Express 4.x**, Express **no longer depends on Connect**. Middleware that previously came with Express is now in **separate modules** (see the list of middleware functions).
- Express has the following built-in middleware:
  - **`express.static`** — serves **static assets** like HTML files, images, CSS, JS, etc.
  - **`express.json`** — **parses incoming requests with JSON payloads**. *(Available in Express 4.16.0+)*
  - **`express.urlencoded`** — **parses incoming requests with URL-encoded payloads** (form submissions). *(Available in Express 4.16.0+)*

### 19.5.5 Third-party middleware
- Use third-party middleware to add functionality to Express apps.
- Install the Node.js module for the required functionality, then load it in your app at the application level or router level.
- Example with `cookie-parser`:

```bash
$ npm install cookie-parser
```

```js
const express = require('express');
const app = express();
const cookieParser = require('cookie-parser');

// load the cookie-parsing middleware
app.use(cookieParser());
```

### Common third-party middleware modules

| Middleware module | Description | Replaces (Express 3) |
|---|---|---|
| **body-parser** | Parse HTTP request body (see also: body, co-body, raw-body) | `express.bodyParser` |
| **compression** | Compress HTTP responses | `express.compress` |
| **connect-rid** | Generate unique request ID | NA |
| **cookie-parser** | Parse cookie header and populate `req.cookies` | `express.cookieParser` |
| **cookie-session** | Establish cookie-based sessions | `express.cookieSession` |
| **cors** | Enable Cross-Origin Resource Sharing (CORS) | NA |
| **errorhandler** | Development error-handling/debugging | `express.errorHandler` |
| **method-override** | Override HTTP methods using header | `express.methodOverride` |

## 19.6 Writing your own middleware

### Example 1 — `myLogger`
A simple middleware that prints "LOGGED" whenever a request passes through it.

```js
const myLogger = function (req, res, next) {
  console.log('LOGGED');
  next();
};

app.use(myLogger);
```
- Take note: `next()` is called → the request keeps moving down the chain.
- If you forget `next()` and don't send a response either → request hangs forever.

### Example 2 — `requestTime` (adds property to `req`)
We create a middleware that adds a `requestTime` property to the request object so that any downstream handler can read when the request arrived.

```js
const requestTime = function (req, res, next) {
  req.requestTime = Date.now();
  next();
};

app.use(requestTime);

app.get('/', (req, res) => {
  res.send(`Request received at ${req.requestTime}`);
});
```
This shows middleware can **enrich the request** with extra data before it reaches the handler.

### Example 3 — `validateCookies` (async, can stop the chain)
Validates incoming cookies; sends a **400** response if cookies are invalid.

```js
async function cookieValidator(cookies) {
  try {
    await externallyValidateCookie(cookies.testCookie);
  } catch {
    throw new Error('Invalid cookies');
  }
}
```
This shows middleware can be async and can **reject** the request (by sending an error response) instead of calling `next()`.

## 19.7 Configurable middleware
- If you need your middleware to be **configurable**, **export a function** that **accepts an options object** and **returns** the middleware implementation.

```js
// File: my-middleware.js
module.exports = function (options) {
  return function (req, res, next) {
    // Implement the middleware function based on the options object
    next();
  };
};
```
- Use it: `app.use(require('./my-middleware')({ option1: '1', option2: '2' }))`.

### Intuition
Configurable middleware = a **factory**. You tell the factory the settings you want (`{ option1, option2 }`), and the factory builds you a custom middleware function tuned to those settings.

---

# 20. Exam-style Quick-Recall Sheet

| Topic | One-liner you can dump on paper |
|---|---|
| 3 pillars of web | HTML = structure, CSS = look, JS = behavior |
| JS creator + year | Brendan Eich, Netscape, **1995, in 10 days** |
| AJAX full form | **A**synchronous **Ja**vaScript **a**nd **X**ML |
| Why AJAX matters | Lets pages exchange data with server **without reloading** |
| SPA | Single-Page Application — one HTML page, JS swaps content |
| Node.js creator + year | **Ryan Dahl, 2009** |
| Node.js definition | **Open-source, cross-platform JS runtime** that runs JS outside the browser |
| Node.js engine | Chrome's **V8** (compiles JS → machine code) |
| Libuv | C library that gives Node its **async, non-blocking I/O** + event loop |
| Module types | Core, Local, Third-party (External) |
| `require()` purpose | Import a module into your file |
| `exports` purpose | Make a function/value available to other files |
| NPM | **N**ode **P**ackage **M**anager — default package manager, world's largest registry |
| Babel | Transpiler — modern JS → backward-compatible JS |
| ECMAScript | Specification/standard; JS is its implementation; ECMA = European Computer Manufacturer Association |
| Nodemon | Auto-restarts the server when files change |
| `--inspect` flag | Built-in Node debugger |
| Event loop | Mechanism that lets single-threaded JS handle many tasks concurrently |
| Event loop phases | Timers → Pending callbacks → Idle/Prepare → Poll → Check → Close callbacks |
| `setTimeout` runs in | **timers** phase |
| `setImmediate` runs in | **check** phase |
| EventEmitter | Class in `node:events` module — gives `on()` and `emit()` |
| `on` vs `emit` | `on` = subscribe / register listener; `emit` = trigger event |
| `once` | One-time listener (auto-removed after first call) |
| Buffer | Memory chunk for raw **binary** data |
| Stream | Process data in small **chunks** instead of all at once |
| Cluster module | Lets Node use **multiple CPU cores** by spawning child processes |
| Express | Minimal, flexible Node.js web framework |
| Routing | How endpoint URIs respond to client requests |
| `app.get('/', cb)` | Handle GET requests on `/` |
| `req`, `res` | Request and Response objects |
| `next()` | Pass control to the next middleware |
| Middleware | A function with `(req, res, next)` that runs **between** request arrival and response |
| What middleware can do | Execute code, modify req/res, end the cycle, call `next()` |
| 5 middleware types | Application-level, Router-level, Error-handling, Built-in, Third-party |
| Built-in middleware | `express.static`, `express.json`, `express.urlencoded` |
| Error middleware signature | `(err, req, res, next)` — **4** arguments |
| `body-parser` | Parses HTTP request bodies |
| `cookie-parser` | Parses cookie header into `req.cookies` |
| `cors` | Enables Cross-Origin Resource Sharing |
| `compression` | Compresses HTTP responses |
| Forgetting `next()` | Request **hangs forever** |

---

# 21. Big-picture mental model (read this last)

If somebody asks you "**what is Node.js and how does it work?**", here is the full intuitive answer in 60 seconds:

> JavaScript was originally born in 1995 to make web pages interactive. For 14 years it lived only inside browsers. In 2009 Ryan Dahl took **Chrome's V8 engine** out of Chrome, wrapped it with a **C library called libuv** (which provides the **event loop** and async I/O), and added a small standard library (file system, HTTP, etc.). The result was **Node.js** — a runtime that runs JavaScript on a server.
>
> Because JavaScript is single-threaded, Node uses the **event loop** to handle many users at once. Slow tasks (file reads, DB queries, network calls) are sent off via libuv, and Node continues running other JavaScript. When the slow task is done, Node calls a **callback** (or resolves a promise) to handle the result. This makes Node extremely fast at I/O-heavy work like APIs, real-time chats, and streaming.
>
> Node has a **module system**: built-in modules (`http`, `fs`, `url`, `path`, `util`), local modules (your own files), and third-party modules from **npm** (Express, Mongoose, Socket.io). On top of plain Node, **Express.js** gives a clean way to build web servers with **routing** (URL → handler) and **middleware** (a chain of functions that run on every request — for logging, auth, body parsing, error handling).
>
> Around all this lives an **ecosystem**: NPM (package manager), Babel (transpiler for new JS), Nodemon (auto-restart on save), debugging tools, ECMAScript (the spec JavaScript follows). Companies like Netflix, PayPal, LinkedIn, Walmart, Uber rely on this stack — that's the JavaScript revolution in production.

---

*End of Unit 1 — you now have everything from all 5 PDFs, plus the foundational context to understand each piece intuitively. Reach out for Unit 2 (React) when you're ready.*
