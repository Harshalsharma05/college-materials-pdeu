# UNIT 3 & 4 — Django, Flask, PostgreSQL, MongoDB (Complete Intuition-First Notes)

> **Goal:** Read this once and understand every concept from the 5 PDFs (Django basics, Django steps, Flask, PostgreSQL, MongoDB) — plus the foundational background needed to actually *get* each idea instead of memorizing it.
>
> Source PDFs merged here:
> 1. `Django_Basics.pdf` — Django overview, MVT, ORM, migrations, DB engines
> 2. `Django_260318_121436.pdf` — Step-by-step Django project setup commands
> 3. `Flask.pdf` — Flask intro, routing, templates, errors, SQLAlchemy
> 4. `PostgreSQL.pdf` — Why PostgreSQL, architecture, Postmaster, WAL, files
> 5. `mongodb_tutorial.pdf` — MongoDB overview, advantages, install, modelling, CRUD basics

---

## TABLE OF CONTENTS

### PART A — Foundations (read first)
1. Library vs Framework — the most important distinction
2. MVC vs MVT — the design pattern shift
3. SQL vs NoSQL databases — the two worlds
4. ORM — what it really means

### PART B — Django (Unit 3 main)
5. What is Django?
6. Top features of Django
7. The Django MVT pattern (in depth)
8. Django ORM — Object Relational Mapping
9. Migrations — versioning your database
10. Database engines Django supports
11. Step-by-step Django project setup commands
12. Inside a Django app — file structure (`models.py`, `views.py`, `urls.py`, `tests.py`)
13. SEO-friendly URLs and `LIKE`-query optimization

### PART C — PostgreSQL (the heavy-duty SQL DB)
14. Why PostgreSQL?
15. PostgreSQL system architecture (client/server)
16. The Postmaster Daemon Process
17. Backend processes
18. Shared memory (Shared Buffer, WAL Buffer, CLOG Buffer)
19. Background processes (mandatory + optional)
20. Physical files (Data, WAL, Log, Archive)

### PART D — Flask (Unit 4 main)
21. What is Flask? "Micro" framework
22. Advantages and when NOT to use Flask
23. The smallest Flask app
24. Routing in Flask (`@app.route`, `add_url_rule`)
25. Dynamic routing & variable rules (converters)
26. URL building with `url_for()`
27. Flask HTTP methods
28. Error handling (`abort`, `errorhandler`)
29. Templates and Jinja2 delimiters

### PART E — SQLAlchemy + Data Mapper Pattern
30. What SQLAlchemy is
31. Data Mapper pattern
32. Data Mapper vs Active Record

### PART F — MongoDB (Unit 4 NoSQL side)
33. What is MongoDB? Document database basics
34. Database, Collection, Document — the 3 building blocks
35. Sample document and `_id` explanation
36. RDBMS vs MongoDB terminology table
37. Advantages of MongoDB over RDBMS
38. Why and where to use MongoDB
39. Installing MongoDB (Windows + Ubuntu)
40. MongoDB shell basics + `db.help()` + `db.stats()`
41. Data Modelling in MongoDB (the schema-design mindset)
42. Creating and dropping databases
43. Creating and dropping collections (capped collections)

### PART G — Big-picture comparisons + Quick-Recall Sheet
44. Django vs Flask comparison
45. PostgreSQL vs MongoDB comparison
46. Mental model + exam-ready one-liners

---

# PART A — Foundations

## 1. Library vs Framework — the most important distinction

> **Intuition:** Imagine you're cooking dinner.
> - **Library** = a kitchen tool you reach for when you need it (a knife, a blender). *You* are in charge of the recipe; you decide *when* to use the knife. **You call the library.**
> - **Framework** = a meal-kit subscription. The kit dictates the recipe and order. *It* tells *you* when to chop, when to stir. **The framework calls your code.** This is called **Inversion of Control**.

**This is exactly what the PDF shows:**
- In a **library** (e.g. NumPy, pandas, matplotlib) — your **program code calls the library**.
- In a **framework** (e.g. Django, Flask, Bottle, Pyramid) — the **framework calls your program code**.

### Definition of a "framework"
> A web framework is a **code library** that makes web development **faster and easier** by providing **common patterns** for building reliable, scalable, and maintainable web applications.

So a framework is also "a code library" — but the *control flow* is the difference.

---

## 2. MVC vs MVT — the design pattern shift

You've probably heard of **MVC**: **Model-View-Controller.**
- **Model** = the data layer (database, business entities).
- **View** = what the user sees (UI).
- **Controller** = the brain that decides what happens when (e.g. "user clicks submit → call this function → save to DB → render this page").

Django uses a *very similar* pattern called **MVT**: **Model-View-Template.**

> The main difference between MVC and MVT is that **Django itself takes care of the Controller part** (the software code that controls the interactions between the Model and View), leaving us with the **Template**. The template is an HTML file mixed with **Django Template Language (DTL)**.

### Translation of names

| MVC term | MVT term | Role |
|---|---|---|
| Model | Model | Talks to the database |
| View (UI) | **Template** | The HTML the user sees |
| Controller | **View** (different meaning!) | The Python function that runs the business logic |

> **Be careful:** in MVT, the word **"View" means the controller-like Python function** (not the UI). The UI is the **Template**.

We'll see this in detail in section 7.

---

## 3. SQL vs NoSQL databases — the two worlds

> **Intuition:** SQL = a strict spreadsheet (every row has the same columns, predefined). NoSQL = a notebook (every page can be different).

| | SQL (Relational) | NoSQL (Document, Key-Value, etc.) |
|---|---|---|
| Examples | PostgreSQL, MySQL, Oracle, SQLite | MongoDB, Redis, Cassandra |
| Schema | **Strict** — define columns upfront | **Flexible / schemaless** — each document can differ |
| Joins | Yes — link tables via foreign keys | No joins (use embedded documents instead) |
| Best for | Strong consistency, complex queries, transactions | Big data, content management, flexible records |

PostgreSQL = our SQL example. MongoDB = our NoSQL example. We'll cover both.

---

## 4. ORM — Object Relational Mapping

> **Intuition:** Without ORM, you write SQL like `SELECT * FROM users WHERE id=5`. With ORM, you write Python like `User.objects.get(id=5)`. Same result; the ORM translates the Python into SQL behind the scenes.

- **ORM** = **Object Relational Mapping**.
- Goal: let developers work with **database tables as Python objects** instead of writing raw SQL.
- Each **table** = a **Python class**.
- Each **row** = an **instance** of that class.
- Each **column** = an **attribute** of the instance.

This is *the* big productivity boost of frameworks like Django (Django ORM) and Flask (SQLAlchemy).

---

# PART B — Django (Unit 3 main)

## 5. What is Django?

### One-line answer
> **Django is a free and open-source web application framework, written in Python, that follows the Model-View-Template (MVT) architectural pattern.**

### Key facts (memorize these)
- **Free and open source.**
- **Written in Python.**
- Follows the **Model-View-Template (MVT)** architectural pattern.
- Maintained by the **Django Software Foundation (DSF).**
- Used by **YouTube, Google, Dropbox, Yahoo Maps, Mozilla, Instagram, Washington Times, NASA**, and many more.
- Created in **2003** as an internal project at the **Lawrence Journal-World Newspaper** (for their web development).
- Original authors: **Adrian Holovaty** and **Simon Willison**.
- Released to public as open source on **July 21, 2005**.
- Named in memory of **guitarist Django Reinhardt**.

### Intuition
Django is the **"batteries-included" Python web framework**. Most things you'd ever need on a web project (admin panel, login system, forms, ORM, security) are already built in. You glue them together rather than writing from scratch.

---

## 6. Top Features of Django

### 1. Fast
- Designed to help developers take applications **from concept to completion as quickly as possible**.

### 2. Fully loaded
- Includes **dozens of extras** for common web tasks: **user authentication, content administration, site maps, RSS feeds**, etc.

### 3. Security
- Helps developers **avoid common security mistakes**: SQL injection, **cross-site scripting (XSS)**, **cross-site request forgery (CSRF)**, and **clickjacking**.
- Its **user authentication system** provides a **secure way** to manage user accounts and passwords.

### 4. Scalability
- **Some of the busiest sites on the planet** use Django's ability to **flexibly scale** to meet heavy traffic demands.

### 5. Versatile
- Companies, organizations, and governments use Django to build **content management systems, social networks, scientific computing platforms**, and more.

### Intuition
The 5-word memory hook: **Fast, Loaded, Secure, Scalable, Versatile.**

---

## 7. The Django MVT Pattern (Deep Dive)

> Django is built around three pieces — **Model, View, Template** — and Django itself acts as the controller.

### 7.1 What MVT is
> The **MVT (Model View Template)** is a **software design pattern**. It is a collection of three important components: **Model, View, and Template**.

### 7.2 The three components

| Component | Role | Translates to |
|---|---|---|
| **Model** | Helps to **handle the database**. It is a **data access layer** which handles the data. | A Python class representing one DB table |
| **View** | Used to **execute the business logic** and **interact with a model** to carry data and **render a template**. | A Python function (or class-based view) |
| **Template** | A **presentation layer** which handles the **User Interface** part completely. | An HTML file with Django Template Language (DTL) |

### 7.3 How Django takes the controller's role
- Although Django follows the MVC pattern, it **maintains its own conventions** — **the framework itself handles the control flow**.
- So there is **no separate "Controller"** file you write — the URL dispatcher + view is the controller.
- That's why it's called **MVT** instead of **MVC**.

### 7.4 The Request → Response flow

```
USER  ──(1) request──▶  Django  ──(2) URL match──▶  VIEW
                                                    │ (3)
                                                    ▼
                                                  MODEL ◀─────▶ DB
                                                    │ (4)
                                                    ▼
                                                  TEMPLATE
                                                    │ (5)
USER  ◀────────────── rendered HTML response ─────┘
```

The PDF describes it like this:
1. User **requests for a resource** to Django.
2. Django **works as the controller** and checks for the resource in the URL configuration.
3. **If URL maps**, the matching **view is called**.
4. The view **interacts with the model** and the **template**, and renders the template.
5. Django **responds back to the user**, sending the **template as a response**.

### Intuition
- **URL** = a sign at the door telling Django which room to send the visitor to.
- **View** = the receptionist who decides what to do when someone arrives.
- **Model** = the file cabinet (database).
- **Template** = the printed welcome letter handed to the visitor.

---

## 8. Django ORM — Object Relational Mapping

### 8.1 What it is
- **Django ORM stands for Django Object-Relational Mapping.**
- It's a **powerful tool** provided by Django for **interacting with databases using Python objects**.

### 8.2 How it works
1. **Object-Relational Mapping** — Django ORM allows developers to work with **database tables as Python objects**. Each table = a Python class; each row = an instance.
2. **Abstraction** — Django ORM **abstracts away the need to write SQL queries directly**. Developers perform DB operations using **Python syntax** — more intuitive and less error-prone.
3. **QuerySets** — Django ORM provides **QuerySets** = a collection of database queries used to retrieve data. QuerySets can be **filtered, sliced, and manipulated** in various ways.
4. **Model Definitions** — Django ORM relies heavily on **model definitions**. Models are **Python classes that represent database tables**, defining the data structure (fields and types).
5. **Automatic Query Generation** — Django ORM **automatically generates SQL queries** based on the Python code written by the developer. Developers don't have to write complex SQL manually.

### 8.3 Quick example (intuition)
```python
# models.py
class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
    pages = models.IntegerField()

# in a view
books = Book.objects.filter(pages__gt=200)   # SQL: SELECT * FROM book WHERE pages > 200
first_book = Book.objects.get(id=1)          # SQL: SELECT * FROM book WHERE id = 1
new_book = Book(title="X", author="Y", pages=300)
new_book.save()                              # SQL: INSERT INTO book ...
```

> Overall, Django ORM **simplifies database interactions**, making it easier for developers to build web applications **without needing extensive knowledge of SQL**. It abstracts the complexity of database management and lets developers **focus on writing Python code**.

---

## 9. Migrations — Versioning Your Database

### 9.1 What migrations are
> Migrations are **Django's way of propagating changes you make to your models** (adding a field, deleting a model, etc.) **into your database schema**.

- They're designed to be **mostly automatic**, but you'll need to know **when to make them, when to run them**, and the **common problems** you might run into.

### 9.2 Intuition
> **Think of migrations as a version control system for your database schema.**

- `makemigrations` is responsible for **packaging up your model changes into individual migration files** — analogous to **commits**.
- `migrate` is responsible for **applying those to your database** — analogous to deploying.
- Migrations will run the **same way on the same dataset and produce consistent results**, meaning what you see in **development and staging** is, under the same circumstances, **exactly what will happen in production**.
- Django will make migrations for **any change to your models or fields** — even options that don't affect the database — because the **only way it can reconstruct a field correctly** is to have all the changes in history (you might need those options in some data migrations later, e.g. custom validators).

### 9.3 The 4 commands

| Command | Purpose |
|---|---|
| **`makemigrations`** | **Creates new migrations** based on the changes you've made to your models |
| **`migrate`** | **Applies and unapplies** migrations |
| **`sqlmigrate`** | **Displays the SQL statements** for a migration |
| **`showmigrations`** | **Lists** a project's migrations and their status |

### 9.4 Backend support
- Migrations are supported on **all backends Django ships with**, plus any third-party backends if they have programmed in support for **schema alteration** (done via the `SchemaEditor` class).
- Some databases are **more capable than others** when it comes to schema migrations.
- **PostgreSQL is the most capable of all the databases** here in terms of schema support.

---

## 10. Database Engines Django Supports

- Django **comes with SQLite** by default — **great for testing and debugging** at the start of a project.
- However, SQLite is **not very suitable for production**.
- Django also supports these engines:
  - **PostgreSQL** ← we'll cover this in detail in Part C
  - **MariaDB**
  - **MySQL**
  - **Oracle**

> The course focuses on PostgreSQL because of its strong schema support and being the most capable.

---

## 11. Step-by-Step Django Project Setup

> *(From the Django steps PDF)*

This is the canonical "create a Django project from zero" sequence:

| Step | Command | Purpose |
|---|---|---|
| 1 | `pip install django` | Install Django |
| 2 | `django-admin startproject mydjproject` | Create a new Django project named `mydjproject` |
| 3 | `python manage.py runserver` *(in the project directory)* | Start the development web server |
| 4 | `python manage.py migrate` | Create the auth, admin, session tables (initial DB setup) |
| 5 | `python manage.py createsuperuser` | Create an admin user (it will ask for **Username** and **Password**) |
| 6 | `pip install django-jazzmin` | (Optional) Adds the **Jazzmin theme** to the admin panel |

### Step 7 — Create an app
- Run: `python manage.py startapp myuserapp`
- This creates an app folder with these files:
  - `views.py` — start with `from django.http import HttpResponse`
  - `urls.py` — start with `from . import views`
  - `settings.py` (in the project folder, not the app)

### Inside any user app, you'll work with:
- `model.py` — define your data models (DB tables)
- `views.py` — write your view functions (controller logic)
- `tests.py` — write tests
- `urls.py` — wire URLs to views

### Step 8 — Templates
- Make a **new folder in the root of the project directory named `templates`**.
- Inside `templates/`, place `home.html`.

### Step 9 — Wire templates in settings.py
- In the **main project directory's `settings.py`**, change the **`DIRS`** entry to point to **`BASE_DIR / 'templates'`** (where templates are stored).

### Step 10 — Permissions
- You need to **get permissions from Django** by **updating `settings.py`** (e.g. add the new app to `INSTALLED_APPS`).

### Step 11 — SEO-friendly URLs
- Use **clean, human-readable URLs** so search engines can index pages well (e.g. `/blog/django-tutorial/` instead of `/p?id=42`).

### Step 12 — Like-query optimization
- Use efficient query patterns (e.g. `__icontains`, indexes) to keep `LIKE`-style queries fast as data grows.

### Intuition for the whole flow
You're essentially:
1. Installing Django.
2. Creating a project (the website).
3. Creating an app inside the project (a feature module — e.g. blog, users, cart).
4. Connecting URLs → views → models → templates.
5. Migrating database changes.
6. Logging in to the admin panel as the superuser.

---

## 12. Inside a Django App — file structure recap

| File | Role |
|---|---|
| `models.py` | Define DB tables as Python classes |
| `views.py` | Define the functions that handle each route (the "controller" logic) |
| `urls.py` | Map URLs to view functions |
| `tests.py` | Write tests |
| `templates/` | Holds HTML files with Django Template Language |
| `settings.py` | (Project-level) configures DB, installed apps, template dirs, security, etc. |

---

# PART C — PostgreSQL

## 14. Why do we need PostgreSQL?

### Definition
- PostgreSQL is an **open-source relational database** based on an **object-oriented approach** that works on the rules stated by **ANSI**.
- It is the **only** database that implements the basic functionality of **object-oriented**.
- Advanced concepts like **table inheritance** and **function overloading** are available.
- Has **rich active community support** and is well-maintained by leading tech giants.
- The best part: PostgreSQL **completely implements the concept of data concurrency**.
- To use it from Python, install the package **`psycopg2`**.

### Intuition
PostgreSQL is what you graduate to from SQLite when you need a serious, production-ready, feature-rich SQL database that can handle **many simultaneous users** safely.

---

## 15. PostgreSQL System Architecture

### Overall pattern
PostgreSQL has a **client-server model of architecture**. A PostgreSQL service has **2 processes**:

1. **Server-side process** — the **"Postgres" application** that **manages connections, operations, and static & dynamic assets**.
2. **Client-side process** (front-end applications) — the apps that users use to **interact with the database**. Generally has a simple UI and communicates with the database **through APIs**.

### Process-Per-Transaction model
PostgreSQL uses a **Process-Per-Transaction model** — for every connection, it spawns a new backend process to handle that client. This is sometimes called the **Client/Server Model**.

---

## 16. The Postmaster Daemon Process

> The Postmaster is the **central coordinating process** of a running PostgreSQL site. Also known as the **Server Process**.

### What it does
The postmaster daemon process is responsible for:
- **Initializing the server**
- **Shutting down the server**
- **Handling connection requests** from new clients
- **Performing recovery** (after crashes)
- **Running background processes**

### Intuition
The Postmaster is the **hotel manager**. It greets each new guest (client connection), assigns them a private waiter (backend process), and supervises all the background staff (cleaning, laundry, etc.).

---

## 17. Backend Process

- The **Postmaster** is responsible for **handling initial client connections**.
- After performing **authentication of the user**, the postmaster **creates a new "backend" process** for **every connection** it accepts. The connection is then handed over to the new backend process. ← *This is the "process per transaction" model.*
- The **Backend Server** is responsible for **executing queries** submitted by the client by performing necessary specific operations.
- **Each backend server handles only a single query at a time.**
- At any time, **multiple clients may be connected**, hence **multiple backend servers execute queries concurrently**.
- The backend server **accesses data from the main-memory buffer pool** which is placed in **shared memory**.

### Intuition
Each user gets their own **personal waiter** (backend process). All waiters share the same **kitchen counter** (shared memory) where they pick up dishes (data).

---

## 18. Shared Memory in PostgreSQL

> Shared memory is the memory **simultaneously accessed by multiple programs** to provide fast and efficient results with less redundancy.

### 18.1 Shared Disk Buffer
- Purpose: **minimize disk Input/Output**. (Disk I/O is slow → less I/O = faster system.)
- **Frequently used blocks** stay in the buffer **for as long as possible** to **minimize contention** when many users access them.

### Advantages of using a shared buffer
- **Reduce time** (faster reads).
- Can **access a very large amount of data** easily.
- **Minimize heating** when multiple users access at the same time (less disk thrashing).

### 18.2 WAL (Write Ahead Log) Buffer
- The **WAL buffer** temporarily **stores changes to the database**.
- The contents stored in the WAL buffer are **written to the WAL file at a predetermined point in time**.
- From a **backup and recovery point of view**, **WAL buffers and WAL files are very important**.

### Intuition
WAL is PostgreSQL's **insurance policy**. *Before* committing a change to the actual data files, write it to a WAL file first. If the server crashes mid-transaction, on reboot it reads the WAL and **replays the unfinished work** so nothing is lost.

### 18.3 CLOG Buffers
- Log files contain a **log of transaction metadata**.
- This log tells PostgreSQL **which transactions completed and which did not**.
- The CLOG is **small and never has any reason to become bloated**, so you should never need to touch it.

---

## 19. Background Processes

### Mandatory processes (cannot be enabled/disabled)
- **BGWriter** — flushes dirty buffers to disk in the background.
- **WAL Writer** — flushes WAL buffer to disk.
- **Checkpointer** — periodically forces a checkpoint (flush all dirty data, reset WAL pointer).

### Optional processes
- **Stats-collector** — collects database statistics.
- **Autovacuum launcher** — automatic cleanup of dead rows (Postgres' MVCC needs occasional cleanup).
- **Archiver** — archives WAL files for long-term backup.
- **Syslogger** — handles system-level logging.
- **WAL Writer** — (also listed here in optional in the PDF)

> *Note: WAL Writer appears in both lists in the PDF; in real Postgres it's a separate continuously-running process.*

---

## 20. Physical Files

> These provide **physical storage to data on disk**. Data in these files is stored permanently and used for their respective operation.

### The 4 types of physical files

#### Data Files
- Used to **store the actual data**.
- Stores actual data and **no instruction or any kind of code information**.
- When the user requests data, PostgreSQL **first looks in the shared buffer**; if not there, it **loads the data from data files into the shared buffer** and processes further.

#### WAL Files
- Used to **store all changes** from the WAL Buffer **before the commit happens**.
- Primarily used to maintain **durability and consistency** during write operations.

#### Log Files
- Stores **all logs** related to the server: stderr, csvlog, Syslog, error/warning/info messages, etc.
- Helps the **DBA debug issues**.

#### Archive Logs
- Stores the **WAL segment on the disk**.
- Used in case of an **unexpected crash** that caused data loss — to **repair/recover the database**.

### The full PostgreSQL architecture diagram (mental model)
```
   CLIENT                            SERVER
 ┌────────┐  initial conn (5432)  ┌─────────────────┐
 │ Client │ ────────────────────▶ │ Postmaster      │
 │ App    │  forks 1 backend per │ Daemon Process  │
 │        │  connection          └─────────────────┘
 │        │ ◀─SQL queries/results── │ postgres        │
 └────────┘                         │ (backend proc)  │
                                    └─────────────────┘
                                       │       ▲
                                       ▼       │
              ┌──────────────────────────────────────────┐
              │  SYSTEM MEMORY (shared by all backends) │
              │  Shared Buffer | WAL Buffer | CLOG Buf  │
              │  Temp Buffer  | OS Cache               │
              └──────────────────────────────────────────┘
                       │      │       │      │
                       ▼      ▼       ▼      ▼
                    Data    WAL    Archive  Log
                    Files   Files  Files    Files
```

---

# PART D — Flask (Unit 4 main)

## 21. What is Flask? (Micro framework)

### Definition
- Flask is a **micro web application framework** written in Python.
- It is classified as a **microframework** because **it does NOT require particular tools or libraries**.
- It has **no database abstraction layer**, **no form validation**, or **any other components where pre-existing third-party libraries provide common functions**.
- Flask supports **extensions that can add application features** as if they were implemented in Flask itself.
- Developed by **Armin Ronacher**, who leads an international group of Python enthusiasts named **Pocoo**.
- Flask is based on the **Werkzeug WSGI toolkit** and **Jinja2 template engine**.

### Intuition
- **Django** = a fully furnished apartment (everything pre-installed, less freedom).
- **Flask** = an empty room with great floors (you bring your own furniture, total freedom).

### What's "WSGI"?
**WSGI = Web Server Gateway Interface.** It's a Python standard that defines how a web server (like Apache, gunicorn) communicates with a Python web application. **Werkzeug** is a library implementing WSGI; Flask sits on top of Werkzeug.

### What's "Jinja2"?
**Jinja2** is a **template engine** for Python — lets you mix HTML with `{% if %}` / `{{ variable }}` to make HTML dynamic. Used by Flask for templates.

---

## 22. Advantages of Flask

| Advantage | Meaning |
|---|---|
| **Simplicity** | Flask's design philosophy emphasizes simplicity. Easy for developers at any level. **Minimal learning curve** — just learn a few concepts/APIs to get started. |
| **Flexibility** | The micro nature provides only the **core features** of a web framework. Developers have the power to **customize and extend** using Flask extensions or third-party libraries. |
| **Documentation** | Flask documentation is **very comprehensive**, with good coverage from basic to advanced topics, making it very easy for developers to learn. |
| **Compatibility** | Compatible with a **wide range of Python versions**. Easy to use with existing Python codebases. Supports multiple web servers, easy to deploy. |
| **Quick development** | Flask's simplicity and flexibility **reduce the boilerplate** needed to set up an application, allowing developers to get started quickly. |

### When NOT to use Flask
1. **Projects that require built-in functionality** — Flask only provides core bits. If you need an **admin interface, authentication, or an ORM**, **Django is a better option**.
2. **Projects with strict security requirements** — Flask is flexible but you have to rely on **third-party extensions** for security. For high security, prefer a more **battle-tested framework** like **Tornado** or **Twisted**.
3. **Projects that enforce some coding standard** — Flask's flexibility lets developers write apps any way they want. Frameworks like **Django enforce conventions**, making it easier for developers to **move between projects**.

---

## 23. The Smallest Flask App

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return "This is a basic flask application"

if __name__ == '__main__':
    app.run(debug=True)
```

### Line-by-line intuition
- `from flask import Flask` — import the framework class.
- `app = Flask(__name__)` — create an app instance. `__name__` tells Flask where to look for templates and static files.
- `@app.route('/')` — *decorator* that says: when someone visits `/`, run the function below.
- `def index(): return "..."` — the **view function**.
- `if __name__ == '__main__': app.run(debug=True)` — run the dev server with debugging enabled (auto-reload + nice error pages) when the file is executed directly.

---

## 24. Routing in Flask

### Definition
- The routing technique helps a user **remember application URLs**.
- Useful to access the **desired page directly** without having to navigate from the home page.
- The **`route()` decorator** in Flask is used to **bind a URL to a function**.

### Syntax
```python
app.route(rule, options)
```
- The **`rule`** parameter represents the **URL binding** with the function.
- The **`options`** is a list of parameters to be forwarded to the underlying Rule object.

### Example
```python
@app.route('/hello')
def hello_world():
    return 'hello world'
```
URL **`/hello`** is **bound** to the **`hello_world()`** function.

### Alternative: `add_url_rule()`
- Another way to do routing is using the **`add_url_rule()` function** of the Flask class.
- Syntax: `add_url_rule(<url rule>, <endpoint>, <view function>)`
- Mainly used when the **view function is not given**, and we need to connect a view function to an endpoint **externally**.

```python
def hello_world():
    return 'hello world'

app.add_url_rule('/', 'hello_world', hello_world)
```

### Why endpoints? (Blueprints example)
The PDF gives this example to show endpoints are needed when you have **two functions with the same name in different blueprints** (e.g. a `greeting` view in both `faculty` and `student`):

```python
from flask import Flask, Blueprint
from faculty import faculty
from student import student

app = Flask(__name__)
app.register_blueprint(faculty, url_prefix='/faculty')
app.register_blueprint(student, url_prefix='/student')
```

```python
# faculty.py
faculty = Blueprint('faculty', __name__)

@faculty.route('/greeting')
def greeting():
    return 'Hello, faculty!'
```

```python
# student.py
user = Blueprint('user', __name__)

@student.route('/greeting')
def greeting():
    return 'Hello, student!'
```

A **Blueprint** is a way to organize routes into modules. Each blueprint gives its endpoints a *namespace*, so two functions with the same name don't conflict.

---

## 25. Dynamic Routing & Variable Rules

### Why
- Flask enables us to create **dynamic URLs** that respond to various scenarios, user input, and specific requirements.
- Build URLs dynamically by **adding variable parts to the rule parameter**.

### How
- Use **`<variable_name>`** in the URL pattern. By default, these are **strings**.
- To pass other types, use **converters**: **`<converter:variable_name>`**.

### Example
```python
@app.route('/students/<username>')
def show_student(username):
    return f"Return the student profile of {username}"
```
Visit `/students/raj` → the function gets called with `username='raj'`.

### Example with multiple variables + converter
```python
@app.route('/syllabus/<int:semester>/<subject>')
def show_post(semester, subject):
    # carry out some processing like retrieval from a database
    return f"semester :{semester} - subject: {subject}"
```
- Converter for **semester** is `int` (only integers).
- 2 variables: **semester** and **subject**.
- Visit `/syllabus/6/AWT` → fetches syllabus for semester 6, subject AWT.

### The 5 converters Flask provides
| Converter | What it accepts |
|---|---|
| **string** | Default. Any text **without a slash**. |
| **int** | Positive integers. |
| **float** | Positive floating-point values. |
| **path** | Like string, but **also accepts slashes**. |
| **uuid** | UUID strings. |

---

## 26. URL Building with `url_for()`

### Why
- One of the key features of Flask is its ability to **create dynamic URLs** that change based on user input or other parameters.
- A URL **maps to a specific view function** that handles requests and returns responses. Flask uses a routing mechanism to map URLs to view functions.
- Flask provides a convenient function — **`url_for()`** — to **generate URLs from view functions** and other resources.

### Syntax
```python
url_for('<function_name>', <key>=<value>)
```
- First argument: name of the view function or resource.
- Then keyword arguments matching the URL's variable parts.

### Example
```python
from flask import Flask, redirect, url_for
app = Flask(__name__)

@app.route('/admin')
def hello_admin():
    return 'Hello Admin'

@app.route('/guest/<guest>')
def hello_guest(guest):
    return f'Hello {guest} as Guest'

@app.route('/user/<name>')
def hello_user(name):
    if name == 'admin':
        return redirect(url_for('hello_admin'))
    else:
        return redirect(url_for('hello_guest', guest=name))

if __name__ == '__main__':
    app.run(debug=True)
```

Visit `/user/admin` → redirected to `/admin`.
Visit `/user/raj` → redirected to `/guest/raj`.

### Why use `url_for()` instead of hardcoding?
If you ever change a route (e.g. from `/admin` to `/dashboard`), every hardcoded link breaks. With `url_for('hello_admin')`, **Flask figures out the URL automatically**. Always use it.

---

## 27. Flask HTTP Methods

> All web frameworks need to provide several HTTP methods for data communication. We can specify which HTTP method to use to handle the requests **in the `route()` function**. By **default**, requests are handled by the **GET()** method.

### Some methods other than the common ones
| Method | Purpose |
|---|---|
| **HEAD** | Retrieves the **resource's headers without the resource itself**. Like a GET, but no response body. |
| **CONNECT** | Establishes a **tunnel to the server** identified by the target resource. |
| **OPTIONS** | Describes the (HTTP methods) **communication options for the target resource**. |
| **TRACE** | Performs a **message loop-back test** along the path to the target resource. |

### Examples

#### Single HTTP method
```python
@app.route('/', methods=['GET'])
def index():
    return "Hello, World!"
```

#### Multiple HTTP methods
```python
from flask import request

@users_blueprint.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        # Validate request
        return '<p>New user registered!</p>'
    return '<h2>Registration Form</h2>'
```

### Intuition
The same URL can do different things depending on the verb. `GET /register` shows a form. `POST /register` submits the form. Same route, branched by `request.method`.

---

## 28. Error Handling in Flask

### Tools
- Flask makes it easy to handle errors using the **`abort` function** from the flask module.
- The `abort` function **raises an `HTTPException`**, which can be caught by an error handler to return a **custom error response** to the client.
- **`abort()` function** aborts a request with an HTTP error from werkzeug as desired. It also provides a **plain black-and-white error page** with a basic description, but nothing fancy.
- For **400/404/405/500 errors**, **a default error response will be generated** in HTML format with a default message and description.
- **`@app.errorhandler`** decorator can be used to create a **customized error function**.

### Example — calling `abort`
```python
from apiflask import abort   # (PDF uses apiflask)

@app.route('/')
def hello():
    abort(400, message='Something is wrong...', extra_data={
        'docs': 'http://example.com',
        'error_code': 1234
    })
    return 'Hello, world!'
```

### Example — custom error handler (reusable error response)
```python
@app.errorhandler(404)
def not_found(error):
    return "Not Found", 404
```

### Intuition
- `abort(404)` = "stop everything and return a 404."
- `@app.errorhandler(404)` = "if anyone returns 404, render this *nice* page instead of the default."

---

## 29. Templates and Jinja2 Delimiters

### Templates
- Flask facilitates returning the response **in the form of HTML templates**.
- Render external HTML files as templates using **`render_template`**.

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def hello():
    return render_template('index.html')
```

### Where Flask looks for templates
By default Flask looks in a folder called **`templates/`** next to your Python script.

### Delimiters in Jinja2
> Jinja2 template engine provides some delimiters that can be used in HTML to make it capable of **dynamic data representation**. The Jinja2 template engine provides the following delimiters to escape from HTML:

| Delimiter | Use |
|---|---|
| **`{% ... %}`** | For **statements** (if, for, etc.) |
| **`{{ ... }}`** | For **expressions to print to the template output** |
| **`{# ... #}`** | For **comments not included** in the template output |
| **`# ... ##`** | For **line statements** |

### Example — `{% ... %}` for statements
```html
<html>
  <head>
    <title>{{ title }}</title>
  </head>
  <body>
    {% if username == "Rosalia" %}
      <h1>Hello my love</h1>
    {% else %}
      <h1>Hello {{ username }}</h1>
    {% endif %}
  </body>
</html>
```

### Example — `{{ ... }}` for expressions
```html
<html>
  <head><title>Message</title></head>
  <body>
    <h1>hi, {{ name }}</h1>
  </body>
</html>
```

### Example — comments + line statements
```jinja
# for item in seq:
    <li>{{ item }}</li>          ## this is a single-line comment
#endfor

{# this is a multi-line
a comment #}
```

### Intuition
`{% %}` = **logic**. `{{ }}` = **output a value**. `{# #}` = **comment**.

---

# PART E — SQLAlchemy + Data Mapper Pattern

## 30. SQLAlchemy

### Definition
- SQLAlchemy is the **Python SQL toolkit** and **Object Relational Mapper** that gives application developers the **full power and flexibility of SQL**.
- Provides a full suite of well-known **enterprise-level persistence patterns**, designed for **efficient and high-performing database access**, adapted into a **simple and Pythonic domain language**.
- It has adopted the **data mapper pattern** (like Hibernate) rather than the **active record pattern** used by a number of other ORMs. Databases and SQL will be viewed in a different perspective using SQLAlchemy.
- SQLAlchemy core includes **SQL rendering engine, DBAPI integration, transaction integration, and schema description services**.
- **SQLAlchemy is the Python SQL toolkit that allows developers to access and manage SQL databases using Pythonic domain language.**

### Intuition
SQLAlchemy = an ORM toolkit. Flask doesn't ship with an ORM, so when you want one, you usually plug in **Flask-SQLAlchemy**, which wraps SQLAlchemy nicely for Flask apps.

---

## 31. Data Mapper Pattern

### Definition
- A **Data Mapper** is a **Data Access Layer** that performs **bidirectional transfers of data** between a **persistent data store** (often a relational database) and an **in-memory data representation** (the domain layer).
- The goal of the pattern is to keep the **in-memory representation** and the **persistent data store independent of each other** and of the data mapper itself.
- The layer is composed of **one or more mappers** (or Data Access Objects), performing the data transfer.
- Mapper implementations vary in scope:
  - **Generic mappers** handle **many different domain entity types**.
  - **Dedicated mappers** handle **one or a few**.

### Intuition
- Your **business object** (like a `User` class) doesn't know about the database.
- Your **database table** doesn't know about your `User` class.
- The **mapper** is the bridge in between, translating both ways.

---

## 32. Difference between Data Mapper and Active Record

| Aspect | Data Mapper | Active Record |
|---|---|---|
| Where DB code lives | A **separate layer** between business domain and database | **Inside** the business object itself |
| Coupling | Business and DB code are **independent** | Business and DB code are **tightly coupled** |
| Used by | **SQLAlchemy**, Hibernate | **Django ORM**, Rails ActiveRecord |

> The biggest difference between the data mapper pattern and the active record pattern is that the **data mapper is meant to be a layer between the actual business domain of your application and the database that persists its data**. Where active record seeks to **invisibly bridge the gaps** between the two as seamlessly as possible, the role of the data mapper is to allow you to consider the two **more independently**.

### Intuition
- **Active Record** = "I am a User AND I know how to save myself" (`user.save()`).
- **Data Mapper** = "I am a User. The mapper outside knows how to save me" (`session.add(user); session.commit()`).

---

# PART F — MongoDB (Unit 4 NoSQL side)

## 33. What is MongoDB?

### Definition
- MongoDB is a **cross-platform, document-oriented database** that provides **high performance, high availability, and easy scalability**.
- It's **open-source**, the **leading NoSQL database**, and **written in C++**.
- Works on the concept of **collection and document**.

### Intuition
Forget rows and tables. In MongoDB you store **documents** (JSON-like records) inside **collections** (folders of documents). Each document can have a different shape — schema is flexible.

---

## 34. The 3 Building Blocks: Database, Collection, Document

### Database
- **Physical container for collections.**
- Each database gets its own **set of files on the file system**.
- A single MongoDB server typically has **multiple databases**.

### Collection
- A **group of MongoDB documents.**
- The **equivalent of an RDBMS table**.
- A collection exists within a single database.
- Collections **do NOT enforce a schema.** Documents within a collection can have **different fields**.
- Typically, all documents in a collection are of **similar or related purpose**.

### Document
- A **set of key-value pairs.**
- Documents have a **dynamic schema** — documents in the same collection don't need the same set of fields/structure, and common fields can hold **different types of data**.

### Intuition
- **Database** = a binder.
- **Collection** = a tabbed section in that binder.
- **Document** = a single page (which can have any layout).

---

## 35. Sample Document and `_id`

### Example — a blog post document
```json
{
   _id: ObjectId(7df78ad8902c),
   title: 'MongoDB Overview',
   description: 'MongoDB is no sql database',
   by: 'tutorials point',
   url: 'http://www.tutorialspoint.com',
   tags: ['mongodb', 'database', 'NoSQL'],
   likes: 100,
   comments: [
      {
         user: 'user1',
         message: 'My first comment',
         dateCreated: new Date(2011,1,20,2,15),
         like: 0
      },
      {
         user: 'user2',
         message: 'My second comments',
         dateCreated: new Date(2011,1,25,7,45),
         like: 5
      }
   ]
}
```

### Important: the `_id` field
- **`_id`** is a **12-byte hexadecimal number** which assures the **uniqueness of every document**.
- You **can provide `_id`** while inserting; if you don't, MongoDB **generates one automatically**.
- The 12 bytes are:
  - First **4 bytes** → **current timestamp**
  - Next **3 bytes** → **machine id**
  - Next **2 bytes** → **process id** of the MongoDB server
  - Remaining **3 bytes** → **incremental counter**

### Intuition for `_id`
It's MongoDB's way of guaranteeing unique IDs across many machines without needing a central authority. Each piece encodes when/where/by-what-process the document was created.

---

## 36. RDBMS vs MongoDB Terminology

| RDBMS | MongoDB |
|---|---|
| Database | Database |
| Table | **Collection** |
| Tuple / Row | **Document** |
| Column | **Field** |
| Table Join | **Embedded Documents** |
| Primary Key | Primary Key (`_id` provided by MongoDB itself by default) |
| **Database Server and Client** | |
| `mysqld` / Oracle | **`mongod`** |
| `mysql` / `sqlplus` | **`mongo`** |

### Intuition
The biggest mental shift: **No JOINs.** Instead of joining a `Posts` table with a `Comments` table, you **embed comments inside the post document** as an array. One read fetches everything.

---

## 37. Advantages of MongoDB over RDBMS

| Advantage | Meaning |
|---|---|
| **Schema-less** | One collection holds different documents. Number of fields, content, and size of documents can differ. |
| **Structure of a single object is clear** | A document represents one whole entity. |
| **No complex joins** | Embed instead of join. |
| **Deep query-ability** | Supports dynamic queries on documents using a document-based query language nearly as powerful as SQL. |
| **Tuning** | Tunable for performance. |
| **Ease of scale-out** | MongoDB is easy to scale (sharding). |
| **No conversion needed** | No Object↔DB mapping needed (objects ≈ documents). |
| **Internal memory for working set** | Uses internal memory for storing the working set, enabling faster data access. |

---

## 38. Why Use / Where to Use MongoDB

### Why Use MongoDB?
- **Document-oriented storage** (data in JSON-style documents).
- **Index on any attribute.**
- **Replication** and **high availability.**
- **Auto-sharding.**
- **Rich queries.**
- **Fast in-place updates.**
- **Professional support** by MongoDB Inc.

### Where to use MongoDB?
- **Big Data**
- **Content Management and Delivery**
- **Mobile and Social Infrastructure**
- **User Data Management**
- **Data Hub**

### Intuition
Use MongoDB when your data is **document-shaped** (varied fields, nested structures), changes shape often, or is huge and needs horizontal scaling.

---

## 39. Installing MongoDB

### On Windows
1. Download MongoDB from `http://www.mongodb.org/downloads`. Pick the right Windows version.
2. Check architecture: `wmic os get osarchitecture` (e.g. 64-bit).
3. Extract the downloaded file to `C:\` (or any location). Rename folder to e.g. `mongodb-win64-...` then move it: `move mongodb-win64-* mongodb`.
4. Create a data folder MongoDB needs:
   ```
   C:\>md data
   C:\>md data\db
   ```
   Default location is `c:\data\db`.
5. To run from the install folder, navigate to `bin` and run:
   ```
   D:\set up\mongodb\bin>mongod.exe --dbpath "d:\set up\mongodb\data"
   ```
   You'll see **"waiting for connections"** in the output → MongoDB is running.
6. In another command prompt, run the shell:
   ```
   D:\set up\mongodb\bin>mongo.exe
   ```

> 32-bit MongoDB only supports databases smaller than 2GB and is suitable only for testing.

### On Ubuntu
```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
sudo apt-get update
apt-get install mongodb-10gen=2.2.3
```

#### Service control
```bash
sudo service mongodb start     # Start
sudo service mongodb stop      # Stop
sudo service mongodb restart   # Restart
mongo                          # Connect to the running instance
```

---

## 40. MongoDB Shell Basics

- `db.help()` — list of all DB methods (e.g. `db.addUser(userDocument)`, `db.createCollection(name, ...)`, `db.dropDatabase()`, `db.getCollection(cname)`, etc.)
- `db.stats()` — show stats about the current database (number of collections, objects, dataSize, indexes, etc.)

### Sample `db.stats()` output
```json
{
   "db": "test",
   "collections": 3,
   "objects": 5,
   "avgObjSize": 39.2,
   "dataSize": 196,
   "storageSize": 12288,
   ...
   "ok": 1
}
```

---

## 41. Data Modelling in MongoDB

> Data in MongoDB has a **flexible schema**. Documents in the same collection do **not need to have the same set of fields or structure**, and common fields in a collection's documents may **hold different types of data**.

### Considerations while designing a schema
1. **Design your schema according to user requirements.**
2. **Combine objects into one document** if you will use them together. Otherwise separate them — but make sure there should not be a need for joins.
3. **Duplicate the data (but limited)** — disk space is **cheap** compared to compute time.
4. **Do joins while write, not on read.**
5. **Optimize your schema for the most frequent use cases.**
6. **Do complex aggregation in the schema.**

### Worked example — a blog
Requirements:
- Every post has a unique title, description, and url.
- Every post can have one or more tags.
- Every post has a publisher name and total likes.
- Every post has comments with name, message, date-time, likes.
- A post can have zero or more comments.

### RDBMS schema (3 tables)
- `post(id, title, description, url, likes, post_by)`
- `comments(comment_id, post_id, by_user, message, data_time, likes)` *(linked to post by `post_id`)*
- `tag_list(id, post_id, tag)` *(linked to post by `post_id`)*

### MongoDB schema (1 collection)
```json
{
   _id: POST_ID,
   title: TITLE_OF_POST,
   description: POST_DESCRIPTION,
   by: POST_BY,
   url: URL_OF_POST,
   tags: [TAG1, TAG2, TAG3],
   likes: TOTAL_LIKES,
   comments: [
      { user: 'COMMENT_BY', message: TEXT, dateCreated: DATE_TIME, like: LIKES },
      { user: 'COMMENT_BY', message: TEXT, dateCreated: DATE_TIME, like: LIKES }
   ]
}
```

> So while showing the data, in **RDBMS you need to join three tables**, but in **MongoDB data will be shown from one collection only**.

### Intuition
RDBMS = "split data and join it back". MongoDB = "keep related data together so one read returns everything you need".

---

## 42. Creating and Dropping a Database

### `use DATABASE_NAME` — create / switch to a database
```
> use mydb
switched to db mydb
```
- Creates the database if it doesn't exist; otherwise switches to it.
- `db` shows the currently selected database.
- `show dbs` shows the list of databases.
- A new DB **won't appear in `show dbs`** until you **insert at least one document into it**:
  ```
  > db.movie.insert({"name":"tutorials point"})
  > show dbs
  local   0.78125GB
  mydb    0.23012GB
  ```
- **Default database is `test`.** If you didn't create any database, collections will be stored in `test`.

### `db.dropDatabase()` — delete a database
```
> use mydb
> db.dropDatabase()
{ "dropped" : "mydb", "ok" : 1 }
```
- Deletes the **selected** database. If none selected, deletes **`test`**.

---

## 43. Creating and Dropping Collections

### `db.createCollection(name, options)` — create a collection

| Parameter | Type | Description |
|---|---|---|
| **Name** | String | Name of the collection to be created |
| **Options** | Document | (Optional) Specify options about memory size and indexing |

### Options fields

| Field | Type | Description |
|---|---|---|
| **capped** | Boolean | (Optional) If `true`, enables a **capped collection** = a **fixed-size collection** that **automatically overwrites its oldest entries** when it reaches max size. **If `true`, you must also specify `size`.** |
| **autoIndexID** | Boolean | (Optional) If `true`, automatically create an index on the `_id` field. Default: `false`. |
| **size** | number | (Optional) Maximum size in bytes for a capped collection. **If `capped` is `true`, you must specify this.** |
| **max** | number | (Optional) Maximum **number of documents** allowed in the capped collection. |

> While inserting a document, MongoDB **first checks the `size` field of capped collection, then checks `max` field**.

### Examples
```
> use test
switched to db test
> db.createCollection("mycollection")
{ "ok" : 1 }

> show collections
mycollection
system.indexes
```

With options:
```
> db.createCollection("mycol", { capped: true, autoIndexID: true, size: 6142800, max: 10000 })
{ "ok" : 1 }
```

### Auto-creation
> In MongoDB, **you don't need to create collections manually**. MongoDB **creates collections automatically** when you insert a document:
```
> db.tutorialspoint.insert({"name" : "tutorialspoint"})
> show collections
mycol
mycollection
system.indexes
tutorialspoint
```

### Capped collections — intuition
A **capped collection** is like a **bus with fixed seats**. When all seats are full, every new passenger pushes the **oldest one off the bus**. Useful for **logs, recent activity feeds**, or anything where you only care about the latest N entries.

---

# PART G — Big-picture Comparisons + Quick-Recall Sheet

## 44. Django vs Flask

| Aspect | Django | Flask |
|---|---|---|
| Type | **Full-featured framework** ("batteries included") | **Microframework** (minimal core) |
| Pattern | **MVT** | No prescribed pattern |
| Built-in admin? | **Yes** | No (use extensions) |
| Built-in ORM? | **Yes (Django ORM, Active Record-style)** | No (use SQLAlchemy/Flask-SQLAlchemy, Data Mapper-style) |
| Built-in auth? | Yes | No (use Flask extensions) |
| Template engine | Django Template Language (DTL) | **Jinja2** |
| Best for | Large applications with conventions, fast scaffolding | Simple APIs, quick prototypes, total flexibility |
| Forces conventions? | **Yes** — easy to move between Django projects | **No** — every Flask project looks different |
| Learning curve | Steeper | Gentle |
| Built-in security | SQL injection, XSS, CSRF, clickjacking protections | Relies on third-party extensions for security |

### When to pick which
- **Django** = "I'm building a content site / blog / e-commerce / SaaS — give me the toolbox."
- **Flask** = "I'm building a small REST API or a microservice — give me the freedom."

---

## 45. PostgreSQL vs MongoDB

| Aspect | PostgreSQL | MongoDB |
|---|---|---|
| Type | **Relational (SQL)** | **Document (NoSQL)** |
| Schema | Strict, predefined | Flexible, schema-less |
| Storage unit | Table → Row → Column | Collection → Document → Field |
| Joins | Yes | No (embed documents) |
| Query language | SQL | Mongo Query (JSON-style) |
| Strong points | Transactions, complex queries, reliability, ACID, advanced features (table inheritance, function overloading) | Easy scale-out, flexible schema, JSON-style storage, fast iteration |
| Default ID | Primary key (you define) | `_id` (12-byte ObjectId, auto-generated) |
| Architecture | Process-per-transaction (Postmaster + backends) | Single `mongod` process per server |
| Use cases | Banking, ERP, CRM, anything requiring strong consistency | Big Data, CMS, mobile/social apps, content delivery, data hub |

---

## 46. Mental Model — read this last

> A modern Python web stack typically looks like this:
>
> 1. **Choose a framework.** Use **Django** if you want a full toolbox (admin panel, ORM, auth, security all built in) — it follows the **MVT** pattern with **Model = DB classes, View = controller logic, Template = HTML with DTL**, and Django itself handles control flow. Use **Flask** if you want a tiny core to build on — it's a **microframework** built on **Werkzeug + Jinja2** by Armin Ronacher, with no built-in ORM or admin; you add extensions as needed.
>
> 2. **Talk to the database via an ORM.** Django ships with the **Django ORM** (Active Record-style: `User.objects.get()`). Flask typically uses **SQLAlchemy** (Data Mapper pattern, like Hibernate). The ORM **abstracts SQL** — you write Python and the framework writes SQL behind the scenes.
>
> 3. **Manage schema with migrations.** Django has `makemigrations` (write the migration file = a "commit") and `migrate` (apply it to the DB). Plus `sqlmigrate` (preview the SQL) and `showmigrations` (status). Migrations are **version control for your database schema**.
>
> 4. **Pick a database.** For **strong relational** needs, use **PostgreSQL** — open-source, ANSI-compliant, with **table inheritance, function overloading, full data concurrency**, and a **Postmaster Daemon Process** that forks one **backend process per client connection**. Shared memory holds the **shared buffer (data cache), WAL buffer (write-ahead log), CLOG buffer (transaction metadata)**. Mandatory background processes: **BGWriter, WAL Writer, Checkpointer**. Files on disk: **Data Files, WAL Files, Log Files, Archive Logs**. The **WAL** is the durability mechanism — write changes to log first, then to actual data files.
>
> 5. **Or pick a NoSQL DB.** If your data is document-shaped or varies in structure, use **MongoDB** — a cross-platform, document-oriented, schema-less database written in C++. The hierarchy is **Database → Collection → Document**, where documents are JSON-like records with a unique 12-byte `_id` (timestamp + machine + process + counter). No joins — you **embed related data** instead. Manage with `mongod` (server) and `mongo` (shell). Schema design favors **denormalization** and **doing joins at write time**, not read time. Capped collections are useful for logs (FIFO).
>
> 6. **Routing in Flask** uses `@app.route('/path')` decorator (or `add_url_rule`) and supports **dynamic URLs** with **`<variable>`** placeholders and **converters** (`string`, `int`, `float`, `path`, `uuid`). Use `url_for('view_name', key=value)` to build URLs safely. HTTP methods (default GET) are specified via `methods=['GET','POST']`. Templates live in `templates/` and use **Jinja2 delimiters**: `{% %}` for statements, `{{ }}` for expressions, `{# #}` for comments. Errors use `abort(404)` + `@app.errorhandler(404)` for custom error pages.

---

## 47. Quick-Recall One-Liner Sheet

| Topic | One-liner |
|---|---|
| Library vs Framework | Library = your code calls it; Framework = it calls your code |
| Django created | **2003** at **Lawrence Journal-World**, by **Adrian Holovaty** & **Simon Willison**; open-sourced **July 21, 2005** |
| Django named after | **Guitarist Django Reinhardt** |
| Django pattern | **MVT** = Model, View, Template (Django itself = controller) |
| MVT: Model | Data access layer; handles DB |
| MVT: View | Python function with business logic; renders template |
| MVT: Template | HTML + Django Template Language (DTL); presentation layer |
| Django ORM | Lets developers work with DB tables as Python classes; auto-generates SQL |
| QuerySet | Collection of DB queries — filterable, sliceable |
| Migrations | Version control for DB schema |
| `makemigrations` | Creates new migration files |
| `migrate` | Applies migrations to DB |
| `sqlmigrate` | Shows the SQL of a migration |
| `showmigrations` | Lists migrations and status |
| Django default DB | **SQLite** (good for testing, not production) |
| Other Django DBs | **PostgreSQL**, MariaDB, MySQL, Oracle |
| Most schema-capable DB | **PostgreSQL** |
| Django commands | `pip install django` → `django-admin startproject` → `runserver` → `migrate` → `createsuperuser` → `startapp` |
| Django app files | `models.py`, `views.py`, `urls.py`, `tests.py` |
| Django templates folder | `templates/` (root); register in `settings.py` (`DIRS = [BASE_DIR / 'templates']`) |
| PostgreSQL | Open-source relational DB, OO approach, ANSI-based, only DB to fully implement OO basics + data concurrency |
| Python driver for Postgres | **`psycopg2`** |
| Postgres architecture | **Client/Server, Process-Per-Transaction model** |
| Postmaster | **Server process** — initializes/shuts down server, handles new connections, recovery, background processes |
| Backend process | One per client connection; **handles a single query at a time** |
| Shared Buffer | Caches frequently used data blocks → minimize disk I/O |
| WAL | **Write Ahead Log** — durability via log-before-data |
| CLOG | Log of transaction metadata (which committed, which didn't) |
| Mandatory bg procs | **BGWriter, WAL Writer, Checkpointer** |
| Optional bg procs | Stats-collector, Autovacuum launcher, Archiver, Syslogger |
| Postgres physical files | **Data Files, WAL Files, Log Files, Archive Logs** |
| Flask | Python **micro** framework |
| Flask creator | **Armin Ronacher** (group: Pocoo) |
| Flask built on | **Werkzeug WSGI toolkit** + **Jinja2 template engine** |
| Flask: 3 missing things | **DB abstraction, form validation, other components** — add via extensions |
| Flask routing | `@app.route('/path')` or `app.add_url_rule(...)` |
| Default HTTP method | **GET** |
| Multi-method route | `methods=['GET','POST']`, branch with `request.method` |
| Variable rules | `<int:semester>`, `<string:name>` etc. |
| 5 Flask converters | string, int, float, path, uuid |
| URL building | `url_for('view_name', key=value)` |
| Error handling | `abort(404)` + `@app.errorhandler(404)` |
| Template render | `render_template('file.html')` |
| Jinja2 statement | `{% ... %}` |
| Jinja2 expression | `{{ ... }}` |
| Jinja2 comment | `{# ... #}` |
| Jinja2 line statement | `# ... ##` |
| When NOT to use Flask | When you need built-in admin/auth/ORM (use Django), strict security (Tornado/Twisted), or enforced conventions |
| SQLAlchemy | Python SQL toolkit + ORM, **Data Mapper pattern** |
| Data Mapper vs Active Record | Data Mapper keeps DB & business code **independent**; Active Record fuses them |
| Django ORM pattern | Active Record |
| Flask + SQLAlchemy pattern | Data Mapper |
| MongoDB | Cross-platform, document-oriented NoSQL DB written in **C++** |
| Mongo hierarchy | **Database → Collection → Document** |
| Mongo schema | **Schema-less** (flexible) |
| Mongo: Table → | **Collection** |
| Mongo: Row → | **Document** |
| Mongo: Column → | **Field** |
| Mongo: Join → | **Embedded Document** |
| Mongo `_id` | 12-byte ObjectId: 4 timestamp + 3 machine + 2 process + 3 counter |
| Mongo server / shell | `mongod` (server) / `mongo` (shell) |
| Default Mongo DB | `test` |
| Show DBs | `show dbs` |
| Create DB | `use mydb` (creates if missing) |
| New DB visible? | Only after **at least one document is inserted** |
| Drop DB | `db.dropDatabase()` |
| Create collection | `db.createCollection(name, options)` |
| Capped collection | Fixed size, **overwrites oldest** when full (must specify `size`) |
| `autoIndexID` | (default false) auto-index on `_id` |
| Auto-create collection | Inserting a document auto-creates the collection |
| Where to use Mongo | Big Data, CMS, mobile/social, user data, data hub |
| Schema design tips | Combine objects used together; duplicate data (limited); join on write not read; optimize for frequent use cases |

---

*End of Unit 3 & 4 — every PDF concept is covered with intuition, technical detail, and exam-ready bullets. You should now be able to walk into the exam and reconstruct the answer for any topic listed in the source PDFs.*
