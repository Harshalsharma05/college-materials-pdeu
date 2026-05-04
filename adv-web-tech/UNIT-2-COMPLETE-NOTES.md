# UNIT 2 — React.js (Complete Intuition-First Notes)

> **Goal:** After reading this once, you should *understand* (not memorize) every topic from Unit 2. Each concept opens with **intuition / analogy**, then the **technical definition**, then **exam-ready bullets** + **why it matters**.
>
> Source PDFs merged here: *react.pdf* (intro), *React2.pdf* (Virtual DOM deep dive), *React Life cycle.pdf*, *React_Hooks.pdf*.

---

## TABLE OF CONTENTS

1. Prerequisites — what is the DOM (and why is it slow)?
2. What is React?
3. The Need for React (the problem React solves)
4. Key Features of React (Components, Virtual DOM, JSX)
5. The Purpose Behind React (Declarative, Unidirectional, Hooks)
6. The Virtual DOM — deep dive
7. How the Virtual DOM works step-by-step (Reconciliation, Fibers)
8. React Is **NOT** a Web Server / Programming Language
9. React Ecosystem (Router, Redux, React Native)
10. React's Past — full timeline
11. React's Future
12. Components in React (Class vs Functional)
13. State and Props — the two kinds of data
14. JSX — the special syntax
15. Lifecycle Methods (Mounting, Updating, Unmounting)
    - Constructor, render, componentDidMount
    - shouldComponentUpdate, componentDidUpdate
    - componentWillUnmount
16. React Hooks — overview, why they exist
17. Rules of Hooks
18. Types of Hooks (built-in + custom)
19. `useState` — deep dive
20. `useEffect` — deep dive
21. Other built-in hooks at a glance (useRef, useCallback, useMemo, useContext, useReducer)
22. Custom Hooks
23. Big-picture mental model + Quick-Recall Sheet

---

# 1. Prerequisite — what is the DOM (Document Object Model)?

> **Intuition:** The DOM is the **family tree** of your webpage. The browser takes your HTML and turns it into a tree of objects in memory, where every tag (`<h1>`, `<p>`, `<div>`) becomes a *node*. JavaScript can read and change this tree → and the browser repaints the screen accordingly.

### Definition
- The DOM **represents the structure of an HTML document as a tree-like structure**, where each **node** represents an element, attribute, or text within the document.
- It is a **programming interface** for web documents — programs can **change** the document's *structure*, *style*, and *content* through it.
- The DOM is the **rendered version** of the HTML document — what the browser uses to display the content.
- Any changes to the DOM **directly trigger browser reflows and repaints**, which can be **computationally expensive**, especially for complex web apps.

### Why this matters for React
The DOM is **slow to update**. Every time you touch it, the browser has to:
1. **Reflow** — recalculate the layout of every element that moved/resized.
2. **Repaint** — redraw pixels on the screen.

If your app is doing this 1000 times per second (a busy SPA), the page will lag. **React's whole reason for existing is to minimize how many times you actually touch the real DOM.** Keep this in mind — it's the foundation of every React design choice.

---

# 2. What is React?

### Intuition
Imagine building a Lego castle. Without React, you'd manually carve every brick by hand and glue them together each time. With React, you have a box of pre-made bricks (**components**) that snap together. Want to change one tower? Pop out that brick, snap in a new one — the rest stays untouched.

### Definition
- **React is a JavaScript library for building user interfaces (UIs).**
- Developed by **Facebook**, it has become a cornerstone of modern web development.
- **React simplifies the process of creating interactive and dynamic user interfaces.**
- Open-source (anyone can contribute / use it for free).

### Important things React is NOT

#### React is NOT a programming language
- React is a **JavaScript library** — just a *collection of JavaScript functions* that programmers can use.
- The idea of a library: **simplify common tasks** so programmers can focus on writing the unique parts of their program.
- (You still write JavaScript; you just have React's helpers available.)

#### React is NOT a web server
- A **web server (HTTP server)** accepts requests from browsers and returns web pages with their linked images, CSS, and JS.
- The React library and the UIs you create with React are **just one of those linked JavaScript files** that a web server sends to the browser.
- React itself **has no ability to handle HTTP requests** from web browsers.
- It can interact with the browser **only through the browser's APIs**, just like any other JavaScript code.

> **Intuition:** React is the *paint and tools* used to decorate a room. The web server is the *truck that delivers* those tools to your house. They are completely different things.

---

# 3. The Need for React

### Traditional Web Development Challenges (the pain)
1. **Managing DOM manipulation can be complex and error-prone.** Vanilla JS code that says "find this element, change its text, then update that element, then add a new child here…" gets tangled fast.
2. **Codebase maintenance becomes challenging with increasing complexity.** As an app grows, finding *where* a UI bug lives becomes a nightmare.

### React's Solution
- React introduces a **component-based architecture**, **simplifying UI development**.
- It **abstracts away the complexity of DOM manipulation**, improving **efficiency and performance**.

### Intuition
Vanilla JS = sculpting with bare hands. React = working with prefab components. You declare *what* the UI should look like; React figures out *how* to make the DOM match.

---

# 4. Key Features of React

## 4.1 Component-Based Architecture
- The **UI is broken down into reusable components** (small, self-contained UI pieces).
- Encourages a **modular approach** to development.

### Intuition
A component is like a **custom HTML tag you build yourself**. `<Header />`, `<UserCard />`, `<Cart />` — each is a function/class that produces a chunk of UI. You compose them together like Lego.

## 4.2 Virtual DOM
- React uses a **virtual representation of the DOM** for **efficient updates**.
- **Minimizes direct DOM manipulations**, enhancing performance.
- (See Section 6 for full deep dive — this is one of the most asked exam topics.)

## 4.3 JSX Syntax
- **JSX combines JavaScript and HTML-like syntax** for defining UI components.
- Makes UI development **more intuitive and readable**.

### Intuition
Without JSX, you'd write:
```js
React.createElement('div', null, React.createElement('h1', null, 'Hello'));
```
With JSX:
```jsx
<div><h1>Hello</h1></div>
```
Same thing, but JSX is **way easier to read**. A build tool (Babel) translates JSX into `React.createElement` calls behind the scenes.

> **Important:** JSX is **NOT HTML.** It looks like HTML but it actually compiles to JavaScript function calls.

---

# 5. The Purpose Behind React

## 5.1 Declarative Syntax
- **Describes what the UI should look like, rather than how to achieve it.**
- Improves **code readability and maintainability**.

### Imperative vs Declarative — the core difference
- **Imperative (vanilla JS):** "Find the `#count` div. Change its text to '5'. Now find the button. Disable it. Now add a new `<span>`…"
- **Declarative (React):** "When `count` is 5, the UI should look like *this*." React figures out the steps.

### Intuition
- **Imperative** = giving turn-by-turn driving directions.
- **Declarative** = telling the GPS "take me to the airport" and letting it choose the route.

## 5.2 Unidirectional Data Flow
- **Promotes a clear data flow from parent to child components.** (Data flows *down*, never sideways or up implicitly.)
- **Enhances predictability and debugging.**

### Intuition
Imagine a **waterfall**. Water (data) flows from the top of the cliff (parent component) downward (to child components). Children cannot push water back upstream — if a child wants to change something, it has to **call a function the parent gave it** (a callback prop). This makes bugs easy to trace: "where did this wrong value come from?" — just walk up the tree.

## 5.3 React Hooks
- Introduces a **simpler way to manage state and side effects in functional components**.
- **Eliminates the need for class components in many cases.**
- (Detailed in Section 16+.)

---

# 6. The Virtual DOM — Deep Dive

> **This is the most important conceptual block of Unit 2. Read it carefully.**

## 6.1 What is the Virtual DOM (VDOM)?

> The Virtual DOM (VDOM) is a **programming concept** where an **ideal, or "virtual", representation of a UI is kept in memory** and **synced with the "real" DOM** by a library such as **ReactDOM**. This process is called **reconciliation**.

### Intuition
Think of editing a Word document.
- **Without VDOM** = every keystroke, you write to the printer immediately. Painfully slow.
- **With VDOM** = you write everything in memory first, then send the *finished page* to the printer once. Way faster.

The Virtual DOM is the **in-memory draft** of your UI; the real DOM is the printer.

### More precise definition (combining all the bullets from the slides)

| Fact | Meaning |
|---|---|
| The Virtual DOM is a **concept** used by libraries like React.js to **optimize the process of updating the actual DOM** | It's a *strategy*, not a feature of the browser |
| It is a **lightweight copy** of the DOM tree maintained by the framework | Less memory and faster than the real DOM |
| When changes need to happen, **changes are first made to the Virtual DOM**, not the actual DOM | Buffers all the changes |
| The framework then **compares the new VDOM with the previous VDOM** to determine the **minimal set of changes** needed for the real DOM | This comparison step = **reconciliation / diffing** |
| Once the minimal change set is known, the framework updates the **actual DOM accordingly** | Only touch the real DOM where strictly needed |
| Result: **improved performance** compared to direct DOM manipulation | Fewer reflows and repaints |
| The Virtual DOM is essentially a **layer of abstraction** that helps optimize rendering performance by **reducing the number of manipulations needed on the actual DOM** | The whole point in one sentence |

### What this enables — the *declarative API*
> This approach enables React's declarative API: **You tell React what state you want the UI to be in, and it makes sure the DOM matches that state.**

> This abstracts out the **attribute manipulation, event handling, and manual DOM updating** that you would otherwise have to do.

### "Virtual DOM" — terminology nuance
- "Virtual DOM" is more of a *pattern* than a specific technology.
- In **React world**, "virtual DOM" usually refers to **React elements** (the objects representing the UI).
- React **also uses internal objects called "fibers"** to hold additional information about the component tree. Fibers may also be considered part of React's VDOM implementation. (This is part of the **React Fiber** rewrite from 2017.)

---

# 7. How the Virtual DOM Works — Step by Step

This is the exam-ready 6-step flow:

| Step | What happens |
|---|---|
| **1** | A programmer writes React code to render a UI, which results in a **single React element** being returned |
| **2** | **ReactDOM's render method** creates a **lightweight, simplified representation** of the React element in memory — **this is the Virtual DOM** |
| **3** | **ReactDOM listens for events** that require changes to the web page (clicks, input typing, network responses, etc.) |
| **4** | When a change is needed, **`ReactDOM.render` creates a new in-memory representation** of the web page (a fresh VDOM tree) |
| **5** | **ReactDOM compares the new VDOM with the previous VDOM** and **calculates the difference**. *This process is called **reconciliation**.* |
| **6** | **ReactDOM applies just the minimal set of changes to the browser DOM** in the most efficient way it can, using the most efficient batching and timing of changes |

### Intuition
Imagine **two photographs of your room** taken 5 minutes apart. To redecorate efficiently, you don't redo the entire room — you compare the two photos, spot the **differences** (a chair moved, a lamp added), and only do *those* updates. That diff-and-apply is reconciliation.

---

# 8. React Is NOT — recap

| Common misconception | Reality |
|---|---|
| "React is a programming language" | **No.** It's a JavaScript library — a collection of JS functions |
| "React is a web framework like Express" | It's a **library**, smaller and more focused than a full framework |
| "React is a web server" | **No.** It runs in the browser. Has no HTTP request handling abilities — only interacts with the browser through the browser's APIs |
| "JSX is HTML inside JS" | It *looks* like HTML but compiles to `React.createElement(...)` calls |

---

# 9. React Ecosystem

> **Intuition:** React core does only one thing — render UI. Everything else (routing, state, mobile) is handled by **separate libraries** that grew up around React. Together they form the *ecosystem*.

## 9.1 React Router
- **Provides routing capabilities for single-page applications** (SPAs).
- **Allows for dynamic rendering of components based on URL changes.**
- Example: When the user goes to `/profile`, render `<Profile />`. When they go to `/cart`, render `<Cart />`. Without page reloads.

## 9.2 Redux
- **State management library** for managing application state.
- **Ensures predictable state updates** across components.
- Useful when many components need to read/write the same data and **passing props deeply through every level becomes painful** ("prop drilling").

### Intuition
Redux = a **shared whiteboard** that any component in the app can read from and write to (in a controlled way). Instead of passing notes through 10 layers of components, every component looks at the whiteboard.

## 9.3 React Native
- **Enables building native mobile applications using React.**
- **Shares codebase between web and mobile applications**, improving development efficiency.
- One JavaScript codebase → runs on **both Android and iOS**.

### Intuition
Same React code you write for the web, but instead of producing `<div>` and `<p>`, it produces real **native** Android/iOS UI components.

---

# 10. React's Past — full timeline

| Year | Milestone |
|---|---|
| **2013** | **Initial Release** — React was released by Facebook in 2013 as an open-source JavaScript library for building UIs |
| Early days | **Introduction of Virtual DOM** — one of React's early innovations; allowed efficient updates to the actual DOM, significantly improving performance |
| Core idea | **Component-Based Architecture** — React popularized the concept; enabled developers to build modular, reusable UI components |
| Growing | **Ecosystem Growth** — React quickly gained popularity, leading to the growth of an extensive ecosystem of tools, libraries, and frameworks: **React Router** (routing), **Redux** (state management), **Next.js** (server-side rendering) |
| **2015** | **React Native (2015)** — extended React's capabilities to **native mobile app development**; allowed building cross-platform mobile apps with React + JavaScript |
| **2017** | **React Fiber (2017)** — a major **rewrite of React's core algorithm**. Enabled features like **asynchronous rendering, error boundaries, and Suspense**, improving performance and user experience |

### Intuition
React's history is a layered cake:
1. **Bottom layer (2013):** Core idea — components + Virtual DOM.
2. **Middle layer (2015–2017):** Ecosystem grew (Router, Redux, Next.js, React Native).
3. **Top layer (2017+):** Internal rewrite (Fiber) → enabled async rendering, Suspense, etc.

---

# 11. React's Future

The PDFs list these directions for React's evolution:

### 11.1 Performance Optimization
- React continues to evolve with a focus on **performance optimization**.
- Future advancements may include further improvements to **React Fiber**, better handling of large-scale applications, and optimization for newer browser features.

### 11.2 State Management
- State management remains a **crucial aspect** of React development.
- The future might see enhancements to state management solutions, exploring new patterns and techniques to **simplify state management in large-scale applications**.

### 11.3 Concurrent Mode and Suspense
- **Concurrent Mode and Suspense** were introduced as experimental features.
- They aim to improve React's **responsiveness and user experience** by allowing components to **render asynchronously**.
- These features are expected to become **more stable and widely adopted** in the future.

### 11.4 Type Safety
- With the increasing adoption of **TypeScript** and **Flow** in the React community, there's a growing emphasis on **type safety**.
- Future developments may involve **deeper integration with static typing tools** to enhance code quality and developer experience.

### 11.5 Server-Side Rendering (SSR) & Static Site Generation (SSG)
- SSR and SSG are **gaining traction** for React applications, especially for **performance and SEO**.
- Future advancements may focus on making SSR and SSG **more accessible and efficient**.

### 11.6 Accessibility and Inclusivity
- React's future also involves a commitment to **accessibility and inclusivity**.
- Efforts may include improving **accessibility APIs**, providing better tooling for accessibility testing, and promoting best practices for creating accessible UI components.

### Summary
React's future is shaped by **performance, state management, UX, and accessibility**, driven by its vibrant community.

---

# 12. Components in React (Class vs Functional)

A **component** is the building block of every React UI. There are **two ways** to write a component.

## 12.1 Class Components (the older style)
```jsx
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  render() {
    return (
      <div>
        <h1>Hello, React!</h1>
      </div>
    );
  }
}
```
- Built using ES6 `class` syntax that **extends `React.Component`**.
- Has a `constructor` for initial state.
- Has a `render()` method that returns JSX.
- Has built-in **lifecycle methods** (Section 15).
- **Uses `this`** to access props/state — verbose, boilerplate-heavy.

## 12.2 Functional Components (the modern style)
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <p>Count: {count}</p>;
}
```
- Just a JavaScript function that returns JSX.
- Uses **Hooks** for state and lifecycle.
- Cleaner, shorter, no `this`.
- **The recommended way today.**

> **Intuition:** Class components = old typewriter. Functional components + Hooks = laptop. Both produce documents, but the laptop is cleaner and faster.

---

# 13. State and Props — the two kinds of data

## 13.1 Props (short for "properties")
- Data **passed from parent to child** (like function arguments).
- **Read-only** — child cannot modify what parent gave it.
- Example: `<UserCard name="Raj" age={21} />` — `name` and `age` are props.

## 13.2 State
- Data **owned by the component itself**.
- **Mutable** — the component can change it (causing a re-render).
- Example: a counter, a form input value, whether a modal is open.

### Intuition
- **Props** = the parameters your function received.
- **State** = the variables your function keeps for itself.

### When state changes → React re-renders the component (and its children if needed).

---

# 14. JSX — the special syntax

```jsx
const element = <h1 className="title">Hello, {userName}</h1>;
```

### Quick rules
- Looks like HTML but is **JavaScript**.
- Use `className` instead of `class` (because `class` is a JS keyword).
- Embed JS expressions with **`{ }`** — `{userName}`, `{count + 1}`, `{user.isLoggedIn ? 'Hi' : 'Sign in'}`.
- Components must start with a **capital letter** (`<MyComponent />`); lowercase = HTML element (`<div />`).
- A component must return a **single root element** (use a wrapping `<div>` or a fragment `<>…</>`).

---

# 15. Lifecycle Methods (the life journey of a component)

> **Intuition:** Every component in React has a **life** — it is **born**, it **grows / changes**, and it **dies**. React lets you hook into specific moments of that life to run your own code (fetch data, clean up timers, etc.).

## 15.1 What are lifecycle methods?
- **Predefined functions** that are called at various phases of a React component's lifecycle.
- They enable us to perform specific actions like **initialization, rendering, updating, cleanup, and event handling** at various stages of a component's life — from creation to removal from the DOM.
- These methods allow us to **control the component's behavior** and **perform specific actions at different stages**.

## 15.2 The 3 phases of a component's life

| Phase | Real-world analogy | Trigger |
|---|---|---|
| **Mounting** (Birth) | Component is **created and inserted into the DOM** | First time it appears on screen |
| **Updating** (Growth) | Component is **re-rendered due to changes in state or props** | Something it depends on changed |
| **Unmounting** (Death) | Component is **removed from the DOM** | The user navigates away, or parent removes it |

## 15.3 The Big Diagram (memorize this)

```
   ┌─────────────┐    ┌────────────────────────────┐    ┌─────────────┐
   │   MOUNT     │    │         UPDATE              │    │  UNMOUNT    │
   ├─────────────┤    ├────────────────────────────┤    ├─────────────┤
   │ constructor │    │ props changes              │    │             │
   │     ↓       │    │ setState()                 │    │             │
   │   render    │←───│ forceUpdate()              │    │             │
   │     ↓       │    │     ↓                      │    │             │
   │ component-  │    │   render                    │    │ component-  │
   │ DidMount    │    │     ↓                      │    │ WillUnmount │
   │             │    │ componentDidUpdate         │    │             │
   └─────────────┘    └────────────────────────────┘    └─────────────┘
```

---

## 15.4 Mounting Phase (Birth)

> Begins when a component is **about to be rendered and inserted into the DOM**.

3 lifecycle methods are invoked in this phase:
1. **`constructor()`**
2. **`render()`**
3. **`componentDidMount()`**

> **Note:** You can modify the component state within `componentDidMount()`, but it should be done with **caution to avoid performance issues** (because each `setState` triggers a re-render).

### 15.4.1 `constructor()`
- The **first method called** when a component is formed.
- It **sets the state** of the component and **binds event handlers**.

```jsx
class MyComponent extends React.Component {
  constructor(props) {
    super(props);          // ALWAYS call super(props) first
    this.state = {
      count: 0
    };
  }
  // ...
}
```

### Intuition
The constructor is the moment a component is *built in the factory* — before it gets pushed onto the conveyor belt to be displayed. Use it to set initial values.

### 15.4.2 `render()`
- Responsible for **rendering the component's JSX representation onto the screen**.
- It **returns the JSX code that describes what should be displayed.**

```jsx
class MyComponent extends React.Component {
  render() {
    return (
      <div>
        <h1>Hello, React!</h1>
      </div>
    );
  }
}
```

> `render()` must be **pure** — no side effects, no `setState`, no API calls. Just compute and return JSX.

### 15.4.3 `componentDidMount()`
- Called **immediately after the component is mounted in the DOM**.
- **Commonly used for fetching data from APIs or setting up subscriptions.**

```jsx
class MyComponent extends React.Component {
  componentDidMount() {
    // Fetch data from an API
    fetch('https://api.example.com/data')
      .then(response => response.json())
      .then(data => {
        // Update component state with fetched data
        this.setState({ data });
      });
  }
  // ...
}
```

### Intuition
Component is now *alive on the screen* → safe to do real-world things: hit an API, attach a scroll listener, start a timer.

---

## 15.5 Updating Phase (Growth)

> Occurs when a component's **state or props change**.

The lifecycle methods involved in this phase are:
1. **`shouldComponentUpdate()`**
2. **`render()`**
3. **`componentDidUpdate()`**

### 15.5.1 `shouldComponentUpdate(nextProps, nextState)`
- Called **before the component is updated**.
- Allows us to **optimize performance** by determining whether the component should re-render or not.
- **Returns a boolean** — `true` = re-render; `false` = skip the re-render.

```jsx
class MyComponent extends React.Component {
  shouldComponentUpdate(nextProps, nextState) {
    // Custom logic to decide whether to re-render or not
    if (this.props.value === nextProps.value) {
      return false; // Do not re-render
    }
    return true; // Re-render
  }
  // ...
}
```

### Intuition
A bouncer at the door of `render()`. "If nothing important changed, don't bother re-rendering."

### 15.5.2 `render()` (called again)
- Same as in the mounting phase. Produces the new JSX based on the new state/props.

### 15.5.3 `componentDidUpdate()`
- Called **immediately after the component is updated in the DOM**.
- **Commonly used for performing side effects or updating the DOM based on new props or states.**
- Example: scrolling a chat window to the bottom after a new message arrives.

---

## 15.6 Unmounting Phase (Death)

> Occurs when a component is **about to be removed from the DOM**.

The lifecycle method involved is:
- **`componentWillUnmount()`**

### `componentWillUnmount()`
- Called **just before a component is unmounted**.
- Allows us to perform necessary **cleanup tasks** — such as **removing event listeners or canceling subscriptions** — to **avoid memory leaks**.

```jsx
class MyComponent extends React.Component {
  componentWillUnmount() {
    // Clean up resources, such as event listeners or subscriptions
    window.removeEventListener('scroll', this.handleScroll);
  }
  // ...
}
```

### Intuition
Component is about to leave the stage → take your stuff with you so you don't leave a mess. (Memory leak = the room is dirty after you leave.)

---

# 16. React Hooks — Overview

> **Intuition:** Hooks are a way to give **functional components superpowers** that previously only **class components** had — managing state, doing side effects, accessing context, etc. Without rewriting your function as a class.

## 16.1 What are Hooks?
- **React Hooks were introduced to address several limitations and challenges associated with class components.**
- React Hooks are **functions** that enable you to use **state and other React features in functional components**.
- Introduced in **React version 16.8** as a way to write **reusable logic** across components without the need for class components.
- They allow you to **use React features without having to write a class**.
- Example: managing **the state of a component**.

## 16.2 Why? — Limitations of Class Components

### 1. Complexity
- Class components often lead to **complex and verbose code**, especially when dealing with stateful logic and lifecycle methods.
- Complexity makes code **harder to understand and maintain**.

### 2. Reusability
- With class components, it's **challenging to reuse stateful logic across components**.
- (You couldn't easily share, say, "subscribe to window resize" logic between 5 components — you'd duplicate it.)

## 16.3 React Hooks as a Solution

| Solution | What it does |
|---|---|
| **Simplify State Management** | Hooks like `useState` allow functional components to **hold and manage state** within themselves without the need for class components. **Reduces the overall complexity of code.** |
| **Promote Reusability** | Hooks enable the creation of **custom hooks**, allowing developers to **encapsulate and reuse stateful logic** across multiple components. **Promotes code reuse, modularity, and maintainability.** |
| **Eliminate `this` Binding** | Hooks operate within the **lexical scope of functional components**, eliminating the need for `this` binding and reducing **boilerplate code**. **Cleaner and more concise code, easier to read and understand.** |

### Intuition for "no more `this`"
In class components, you constantly write `this.state`, `this.props`, `this.handleClick.bind(this)` — the word `this` is everywhere and easy to mess up. Hooks live inside a regular function, so there is no `this` to worry about. Just plain variables.

## 16.4 The most commonly used built-in Hooks
- **`useState`** — allows functional components to hold and manage state within themselves.
- **`useEffect`** — enables functional components to perform **side effects** such as **data fetching, subscriptions, or DOM manipulation**.
- Plus **custom hooks** that you build yourself to encapsulate and reuse stateful logic.

### Benefits over class components (summary)
- Simpler and more concise code.
- Improved reusability.
- Better encapsulation of logic.
- Enhanced component composition.

---

# 17. Rules of Hooks

Hooks are normal JavaScript functions, BUT they impose **additional rules**:

### Rule 1 — Only call Hooks at the top level
- **Hooks are called only at the top level of a component.**
- **Do NOT call Hooks inside loops, conditions, or nested functions.**

> **Why?** React tracks which hook is which by the **order they are called**. If you wrap a hook in an `if`, the order changes between renders → React gets confused.

### Rule 2 — Only call Hooks from React functions
- **Hooks are called only from React functional Components.**
- **Do NOT call Hooks from regular JavaScript functions.**
- The **only other place** you can call a Hook is **inside your own custom Hooks.**

### Intuition
A hook is like a **slot machine**: every time the component renders, the order in which you pull the levers (hooks) MUST be the same. If you skip a lever sometimes, the machine breaks.

---

# 18. Types of Hooks

| Category | Hook | Purpose |
|---|---|---|
| **Built-in Hooks** | `useState` | Manage state in functional components |
| | `useEffect` | Run side effects (data fetching, subscriptions) |
| | `useRef` | Create a mutable reference / access DOM elements |
| | `useCallback` | Memoize a *function* (avoid re-creating it on every render) |
| | `useMemo` | Memoize a *computed value* (avoid expensive recomputation) |
| | `useContext` | Access values from a React Context (skip prop drilling) |
| | `useReducer` | A more advanced state hook for complex state logic (Redux-style) |
| **Custom Hooks** | (any name starting with `use`) | Create your own hooks to encapsulate and reuse stateful logic that is needed by multiple components |

---

# 19. `useState` Hook — deep dive

> The `useState` hook is **one of the most fundamental hooks** provided by React. It allows functional components to **hold and manage state within themselves**.

## 19.1 Syntax
```js
const [state, setState] = useState(initialState);
```

### Anatomy
- `useState` is a **function provided by React**.
- It takes **one argument** — the **initial state value**.
- It **returns an array containing two elements**:
  - **`state`** — the **current value** of the state variable.
  - **`setState`** — a **function to update the state variable**.

> The `[state, setState]` syntax is **array destructuring** — a JS shortcut for grabbing both elements at once.

## 19.2 Usage steps
1. **Initialize a state variable** with `useState` and provide an initial value.
2. Use the state variable to **access the current state value**.
3. Use the `setState` function to **update the state variable**.

## 19.3 Example — Counter
```jsx
import React, { useState } from 'react';

function Counter() {
  // Define a state variable 'count' and its setter function 'setCount'
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Step by step
- `useState(0)` initializes a state variable `count` with **initial value 0**.
- `count` represents the **current count value**.
- `setCount` is a function that **updates the count state when invoked** — it increments `count` by 1 when the button is clicked.
- Each click → `setCount` is called → React **re-renders the component** with the new value.

## 19.4 Benefits
- **Simplifies state management in functional components.**
- **Eliminates the need for class components to hold state.**
- **Enables better encapsulation of state within components.**
- **Facilitates cleaner and more concise code.**

## 19.5 Rules for `useState`
- **Call `useState` at the top level of your component.**
- **Do not call `useState` inside loops, conditions, or nested functions.**
- The **order of calls to `useState` must be consistent between renders.** (React identifies which state is which by the order they were declared.)

### Intuition
`useState` gives your function a **memory**. Functions normally start fresh every time they're called. With `useState`, React quietly preserves the value between renders for you.

---

# 20. `useEffect` Hook — deep dive

> The `useEffect` hook is **another fundamental hook** provided by React. It enables functional components to **perform side effects** such as **data fetching, subscriptions, or DOM manipulation**.

## 20.1 What is a "side effect"?
- A **side effect** = anything that affects something *outside* the component's pure render output.
- Examples: making an HTTP request, subscribing to a WebSocket, setting `document.title`, starting a timer, writing to localStorage.

## 20.2 Syntax
```js
useEffect(() => {
  // Effect code
}, [dependencies]);
```

### Anatomy
- `useEffect` is a function provided by React.
- It takes **two arguments**:
  1. **A function** that represents the **effect to be performed** — the **effect function**.
  2. **An optional array of dependencies** that determines **when the effect should re-run**.

## 20.3 Usage rules
- Use the **effect function** to perform tasks such as **data fetching, subscriptions, or DOM manipulation**.
- Use the **optional dependencies array** to specify values that the effect depends on.
- **If any of the dependencies change between renders, the effect will re-run.**

### The 3 forms of the dependencies array

| Form | Behavior |
|---|---|
| `useEffect(() => {...})` (no array) | Runs **after every render** |
| `useEffect(() => {...}, [])` (empty array) | Runs **only once**, after the **first render** (like `componentDidMount`) |
| `useEffect(() => {...}, [a, b])` | Runs after first render **AND** whenever `a` or `b` changes |

## 20.4 Example — update the document title

```jsx
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Effect to update document title
  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]); // Run the effect whenever 'count' changes

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Step by step
- `useEffect` updates the document title whenever the `count` state changes.
- The effect function sets the document title to include the current count value.
- The `count` variable is listed in the dependencies array, so the **effect will re-run whenever `count` changes**.

## 20.5 Benefits
- Enables performing **side effects in functional components**.
- Facilitates **integrating with external APIs, libraries, and browser APIs**.
- Promotes **separation of concerns** by keeping side effects separate from component rendering logic.
- Provides a **cleaner alternative to lifecycle methods** in class components.
- The `useEffect` hook is a **powerful tool for managing side effects in React functional components**. It allows you to incorporate **asynchronous and imperative code in a declarative and composable manner**, enhancing the flexibility and expressiveness of your components.

### Intuition
`useEffect` answers the question "**after I render, what extra stuff should I do?**" The dependency array is the answer to "**when should I run this extra stuff again?**"

### `useEffect` ↔ Class Lifecycle equivalence

| Class lifecycle | useEffect equivalent |
|---|---|
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` | `useEffect(() => {...}, [deps])` |
| `componentWillUnmount` | The **return function** inside useEffect: `useEffect(() => { return () => cleanup(); }, [])` |

---

# 21. Other Built-in Hooks (at a glance)

| Hook | One-line purpose | Quick example |
|---|---|---|
| **`useRef`** | Create a value that persists between renders **without** triggering a re-render. Also used to grab a real DOM element. | `const inputRef = useRef(null);` then `<input ref={inputRef} />` |
| **`useCallback`** | Memoize a function so it isn't recreated on every render (helpful when passing callbacks to optimized children). | `const cb = useCallback(() => doX(a), [a]);` |
| **`useMemo`** | Memoize an expensive computed value. | `const result = useMemo(() => heavyCalc(n), [n]);` |
| **`useContext`** | Access a value from a React Context without passing it through props. | `const theme = useContext(ThemeContext);` |
| **`useReducer`** | Like `useState` but for complex state with multiple sub-values; uses a `reducer(state, action) => newState` function. | `const [state, dispatch] = useReducer(reducer, initialState);` |

### Intuition shortcuts
- **`useRef`** = a sticky note you can write on without redoing the page.
- **`useCallback`** = "don't make me a new function unless something I care about changed".
- **`useMemo`** = "don't recompute this number unless its inputs changed".
- **`useContext`** = "let me peek at the global value without prop drilling".
- **`useReducer`** = `useState` with structure — perfect for forms with many fields or Redux-style flows.

---

# 22. Custom Hooks

> **You can create your own custom hooks if you have stateful logic that is needed by multiple components in your application.**

### What it is
- A **custom hook** is just a JavaScript function whose name starts with `use` and that uses other hooks inside it.
- Lets you bundle stateful logic and **reuse it across components**.

### Example
```jsx
// Custom hook
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handler = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);

  return width;
}

// Usage in any component
function Layout() {
  const width = useWindowWidth();
  return <p>Window is {width}px wide</p>;
}
```

### Intuition
A custom hook is like **packaging a recipe**. Instead of typing out the same 10-line recipe in every kitchen (component), you write it down once in `useMyRecipe()` and just call it.

---

# 23. Big-picture Mental Model + Quick-Recall Sheet

## 23.1 The 60-second answer to "What is React?"

> React is a **JavaScript library** released by **Facebook in 2013** for building **user interfaces**. The core idea is to break the UI into small, reusable **components** and to use a **Virtual DOM** — an in-memory copy of the real DOM — so that React can compute the **minimum diff** between what the screen looks like now and what it should look like, and only touch the slow real DOM where necessary. This process is called **reconciliation**, and it's what makes React fast.
>
> You write components either as **classes** (older style, with **lifecycle methods** like `constructor`, `render`, `componentDidMount`, `shouldComponentUpdate`, `componentDidUpdate`, `componentWillUnmount`) or as **functional components** with **Hooks** (modern style — introduced in React 16.8 — like `useState` for state and `useEffect` for side effects). The component lifecycle has three phases: **Mounting**, **Updating**, **Unmounting**.
>
> JSX lets you mix HTML-like syntax with JavaScript. Data flows **one direction** — from parent to child via **props** — and components own their internal **state**. Around React core lives a rich **ecosystem**: **React Router** (URL-based navigation), **Redux** (shared state management), **React Native** (mobile apps), **Next.js** (server-side rendering), and React Fiber (the 2017 internal rewrite that powers async rendering, error boundaries, and Suspense).

## 23.2 Quick-Recall Sheet

| Topic | One-liner |
|---|---|
| What is React | JavaScript **library** for building UIs |
| Released by | **Facebook**, **2013** |
| React is NOT | a programming language, a web server, a framework |
| Core problem React solves | DOM manipulation is complex and slow |
| 3 key features | **Component-based architecture, Virtual DOM, JSX** |
| 3 purposes | **Declarative syntax, Unidirectional data flow, Hooks** |
| Virtual DOM | **In-memory lightweight copy** of the real DOM |
| Reconciliation | The **diffing process** between old and new VDOM |
| ReactDOM | The library that renders React elements to the real browser DOM |
| Fibers | Internal objects holding extra info about the component tree (part of VDOM impl) |
| React Fiber year | **2017** — major core rewrite enabling async rendering, error boundaries, Suspense |
| React Native year | **2015** |
| JSX | HTML-like syntax in JS; compiles to `React.createElement()` calls |
| Props | Data **passed from parent to child**, read-only |
| State | Data **owned by the component**, mutable, triggers re-render on change |
| Class component | `class X extends React.Component { render() {...} }` |
| Functional component | `function X() { return JSX; }` |
| 3 lifecycle phases | **Mounting → Updating → Unmounting** |
| Mounting methods | **constructor → render → componentDidMount** |
| Updating methods | **shouldComponentUpdate → render → componentDidUpdate** |
| Unmounting method | **componentWillUnmount** |
| `constructor` purpose | Set initial state, bind handlers |
| `render` purpose | Return JSX; must be **pure** |
| `componentDidMount` purpose | Fetch data / set up subscriptions after first render |
| `shouldComponentUpdate` purpose | Optimize by returning `false` to skip re-render |
| `componentDidUpdate` purpose | Side effects after re-render (e.g. scroll into view) |
| `componentWillUnmount` purpose | Cleanup (remove listeners, cancel subs → avoid memory leaks) |
| Hooks introduced in | **React 16.8** |
| Why hooks | Class complexity, reusability of stateful logic, eliminate `this` binding |
| 2 most common hooks | **`useState`, `useEffect`** |
| `useState` syntax | `const [state, setState] = useState(initial)` |
| `useEffect` syntax | `useEffect(() => {...}, [deps])` |
| `useEffect` deps `[]` | Runs **once** after first render (like `componentDidMount`) |
| `useEffect` deps `[a]` | Runs when `a` changes |
| `useEffect` no deps | Runs after **every** render |
| Other hooks | useRef, useCallback, useMemo, useContext, useReducer |
| Custom hook | Function starting with `use…` that uses other hooks inside |
| Rule 1 of Hooks | Only call at the **top level** (no loops/ifs/nested) |
| Rule 2 of Hooks | Only call from React functions or other custom hooks |
| Ecosystem — routing | **React Router** |
| Ecosystem — state mgmt | **Redux** |
| Ecosystem — mobile | **React Native** |
| Ecosystem — SSR | **Next.js** |
| Future trends | Performance, state mgmt, Concurrent Mode, Suspense, Type safety, SSR/SSG, Accessibility |

---

*End of Unit 2 — every concept from all 4 PDFs covered with intuition, technical detail, and exam-ready bullets. Ping me when ready for Unit 3 & 4 (Django/Flask).*
