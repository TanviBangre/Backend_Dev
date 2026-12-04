# Backend Development Lab

A collection of hands-on experiments and practical implementations completed as part of the **Backend Development Lab**.

This folder documents the practical progression from **web fundamentals, CSS, responsive design, and modern JavaScript** to **server-side development, templating, state management, database integration, Django applications, APIs, and full-stack backend projects**.

---

## 📌 About the Lab

The Backend Development Lab focuses on learning backend concepts through practical implementation.

Rather than working with a single framework, the experiments explore different parts of web and backend development using technologies such as **HTML5, CSS3, Bootstrap, Tailwind CSS, JavaScript, Node.js, Express.js, EJS, MongoDB, Mongoose, Django, and SQLite**.

The experiments gradually move from frontend web fundamentals to complete server-side applications with routing, databases, sessions, APIs, and persistent data.

---

## 🧪 Experiments

| Experiment | Topic | Key Concepts / Technologies |
|---|---|---|
| **Experiment 1** | HTML5 Web Page | Semantic HTML, forms, tables, multimedia, accessibility |
| **Experiment 2** | CSS Styling & Layout | Inline, internal & external CSS, selectors, Flexbox, Grid, transitions, animations |
| **Experiment 3** | Responsive Web Design | Media queries, CSS Grid, Flexbox, responsive layouts |
| **Experiment 4** | Bootstrap & Tailwind CSS | Bootstrap grid, components, Tailwind utilities, responsive frameworks |
| **Experiment 5** | JavaScript Fundamentals | Arrays, objects, functions, string methods, data operations |
| **Experiment 7 & 8** | JavaScript Todo Application | ES6, classes, DOM, event handling, array methods |
| **Experiment 12** | Node.js & Express | Routing, HTTP methods, parameters, JSON, EJS |
| **Experiment 12B** | Cookies & Sessions | Express Session, Cookie Parser, state management |
| **Experiment 13** | MongoDB & Mongoose | NoSQL, schemas, models, database operations |
| **Experiment 15** | Django Todo Application | Django, models, views, templates, SQLite |
| **Experiment 15B** | Extended Django Practice | Django apps, API handling, external data |
| **Exam 01B** | Eisenhower Matrix Todo App | Express, EJS, MongoDB, SSR, CRUD |

---

# 🔹 Experiment 1 — HTML5 Web Page

The first experiment establishes the web foundation required for backend development by creating a comprehensive **HTML5 webpage**.

### Concepts Covered

- HTML5 document structure
- Semantic elements
- Headers, navigation and sections
- Text formatting
- Ordered, unordered and description lists
- Tables
- HTML5 forms
- Advanced input types
- Images and responsive media
- Audio and video
- Progress and meter elements
- `details` and `summary`
- `datalist`
- Dialog boxes
- Basic JavaScript interaction
- Accessibility and SEO-friendly structure

The experiment demonstrates how structured frontend data and forms can later interact with backend servers.

---

# 🔹 Experiment 2 — CSS Styling & Layout

Experiment 2 introduces **CSS3 styling techniques** used to control the appearance, structure, and visual behavior of webpages.

The experiment is divided into multiple parts demonstrating different CSS concepts.

### Concepts Covered

- External CSS
- Internal CSS
- Inline CSS
- CSS selectors
- Universal selector
- Element/type selector
- Class selector
- ID selector
- Descendant selector
- Child selector
- Adjacent sibling selector
- General sibling selector
- Attribute selector
- Pseudo-classes
- Pseudo-elements
- Flexbox
- CSS Grid
- Responsive layouts
- CSS transitions
- CSS animations
- `@keyframes`
- Bounce, pulse, spin and slide effects

The experiment demonstrates different ways of applying CSS before progressing toward modern layouts, transitions, and animations.

---

# 🔹 Experiment 3 — Responsive Web Design

Experiment 3 focuses on designing a **responsive webpage** that automatically adjusts according to the available screen size.

### Concepts Covered

- Responsive web design
- CSS media queries
- Responsive breakpoints
- CSS Grid
- Flexbox
- Responsive navigation
- Card-based layouts
- Desktop layouts
- Tablet layouts
- Mobile layouts

### Responsive Behaviour

The webpage uses:

- **3-column layout** for larger desktop screens
- **2-column layout** for tablet screens
- **1-column layout** for mobile screens
- Vertical navigation on smaller devices

The experiment demonstrates how a single webpage can provide an effective user experience across multiple screen sizes without requiring separate versions of the website.

---

# 🔹 Experiment 4 — Bootstrap & Tailwind CSS

Experiment 4 explores responsive webpage development using two popular CSS frameworks: **Bootstrap** and **Tailwind CSS**.

## Part A — Bootstrap

The first implementation uses **Bootstrap 5** to build a responsive webpage.

### Concepts Practiced

- Bootstrap containers
- Bootstrap Grid System
- Responsive navbar
- Collapsible navigation
- Cards
- Buttons
- Responsive images
- Rows and columns
- Spacing utilities
- Typography utilities
- Responsive breakpoints

Bootstrap provides predefined components and classes that allow responsive interfaces to be developed quickly.

## Part B — Tailwind CSS

The second implementation creates a responsive webpage using **Tailwind CSS**.

### Concepts Practiced

- Utility-first CSS
- Flexbox
- CSS Grid
- Responsive utility classes
- Responsive breakpoints
- Spacing utilities
- Typography utilities
- Background and text utilities
- Rounded corners
- Shadows
- Hover effects

The experiment demonstrates the difference between Bootstrap's **component-based approach** and Tailwind's **utility-first approach**.

---

# 🔹 Experiment 5 — JavaScript Fundamentals

Experiment 5 introduces fundamental **JavaScript programming concepts** used to add logic and dynamic behaviour to webpages.

### Concepts Covered

- JavaScript arrays
- JavaScript objects
- Functions
- Function parameters
- Return values
- String manipulation
- `toUpperCase()`
- `toLowerCase()`
- `split()`
- Array `push()`
- Adding data
- Reading data
- Updating data
- Object property manipulation
- Browser developer console

### Array Operations

Basic operations are performed on JavaScript arrays, including:

- Creating arrays
- Accessing values
- Adding elements
- Updating elements

### Object Operations

JavaScript objects are used to store information as key-value pairs.

The experiment demonstrates:

- Creating objects
- Accessing object properties
- Adding new properties
- Updating existing properties

### Functions and Strings

Reusable functions are created using parameters and return values.

Common string methods are also demonstrated to manipulate text.

The output of the programs can be inspected using the **browser developer console**.

---

# 🔹 Experiment 7 & 8 — ES6 Todo Application

A browser-based **Todo application** developed using modern JavaScript concepts.

### Features

- Add new tasks
- Mark tasks as completed
- Delete tasks
- Dynamically render task lists
- Add tasks using the Enter key

### JavaScript Concepts Practiced

- ES6 classes
- Arrow functions
- Template/data objects
- Spread operator
- Destructuring
- `map()`
- `filter()`
- `forEach()`
- DOM manipulation
- Event listeners
- Event delegation

A `Task` class is used to represent individual tasks with an ID, title, and completion state.

---

# 🔹 Experiment 12 — Node.js, Express & EJS

This experiment introduces **server-side development using Node.js and Express.js**.

It demonstrates how an Express server handles different HTTP requests and returns different response formats.

### Concepts Covered

- Express server creation
- Routing
- GET and POST requests
- Plain-text responses
- HTML responses
- JSON responses
- Route parameters
- Query parameters
- Request body processing
- Basic authentication flow
- HTTP status codes
- Dynamic server-side rendering
- EJS templates

### Example Routes

```text
GET  /
GET  /text
GET  /html
GET  /json

GET  /user/:id
GET  /search
GET  /calculate

POST /register
POST /login

GET  /home
GET  /users
GET  /profile/:id
```

### EJS Templating

Dynamic pages are rendered through EJS templates including:

```text
home.ejs
users.ejs
profile.ejs
```

This experiment connects Express routing with dynamic HTML generation.

---

# 🔹 Experiment 12B — Cookies & Sessions

Experiment 12B explores **state management in web applications**.

HTTP itself is stateless, so cookies and sessions are used to maintain information between multiple requests.

### Technologies

- Node.js
- Express.js
- `express-session`
- `cookie-parser`

### Concepts Practiced

- Creating cookies
- Reading cookies
- Managing cookie expiration
- Creating sessions
- Storing session data
- Accessing session information
- Login sessions
- Logout functionality
- Session destruction

This experiment demonstrates how web applications can remember users across multiple HTTP requests.

---

# 🔹 Experiment 13 — MongoDB & Mongoose

This experiment introduces **database-backed backend development using MongoDB and Mongoose**.

A User Management application connects an Express server to MongoDB.

### Functionality

- Register users
- Store user information
- Find users
- Authenticate login details
- Display registered users
- Handle duplicate records
- Perform database operations asynchronously

### Concepts Covered

- MongoDB
- NoSQL databases
- Mongoose
- Database connections
- Schemas
- Models
- Documents
- CRUD-style operations
- `async/await`
- Error handling
- Unique fields
- Database queries

The experiment demonstrates how persistent data replaces temporary in-memory application data.

---

# 🔹 Experiment 15 — Django Todo Application

A complete **Todo application built using Django**.

The application stores tasks in an SQLite database and uses Django's Model–View–Template architecture to manage the application.

### Task Model

Each task contains:

```text
title
completed
created_at
```

### Features

- View all tasks
- Add a task
- Mark a task as complete/incomplete
- Delete a task
- Persist tasks using SQLite

### Django Concepts Practiced

- Django projects
- Django applications
- Models
- Views
- URL routing
- Templates
- ORM
- Database migrations
- Form processing
- Redirects
- SQLite

### Main Operations

```text
Task List
   ↓
Add Task
   ↓
Save to Database
   ↓
Toggle Completion
   ↓
Delete Task
```

This experiment demonstrates a complete database-backed web application using Django.

---

# 🔹 Experiment 15B — Extended Django Practice

Experiment 15B expands the Django work through multiple applications and additional backend concepts.

The implementation contains Django applications such as:

```text
todo
tasks
student_api
```

### Concepts Explored

- Multiple Django apps
- URL organization
- Views
- Models
- Utility modules
- JSON responses
- API endpoints
- External data retrieval
- Error handling
- SQLite database integration

The `student_api` implementation also demonstrates returning external data through a Django `JsonResponse` and handling failed external requests.

The folder additionally contains Django experimentation using a `uv`-managed Python project environment.

---

# 🧩 Lab Examination Project — Eisenhower Matrix Todo Application

One of the most complete projects in the lab is the **Eisenhower Matrix Todo Application**, developed for the Backend Development Lab Examination.

It is a server-side rendered task-management application built using:

**Node.js + Express.js + EJS + MongoDB**

---

## Eisenhower Matrix

Tasks are automatically organized according to their **urgency** and **importance**.

| Quadrant | Urgent | Important | Purpose |
|---|---:|---:|---|
| **Do** | ✅ | ✅ | Complete immediately |
| **Schedule** | ❌ | ✅ | Plan for later |
| **Delegate** | ✅ | ❌ | Assign or delegate |
| **Eliminate** | ❌ | ❌ | Remove unnecessary tasks |

---

## Application Features

The application supports:

- Creating tasks
- Adding task descriptions
- Selecting urgency
- Selecting importance
- Automatic quadrant classification
- Marking tasks complete
- Redoing completed tasks
- Deleting tasks
- Persistent MongoDB storage
- Server-side rendered interfaces

The dashboard displays tasks using a **2 × 2 Eisenhower Matrix layout**.

---

## Architecture

```text
             Browser
                │
                ▼
          Express Server
                │
       ┌────────┴────────┐
       ▼                 ▼
 Express Routes      EJS Views
       │                 │
       ▼                 ▼
 Business Logic      HTML Response
       │
       ▼
    MongoDB
       │
       ▼
 Persistent Tasks
```

The project combines routing, server-side rendering, database operations, form processing, and task-management logic into a single backend application.

---

# 📁 Repository Structure

```text
Backend Lab/
│
├── Experiment1/
│   ├── index.html
│   └── README.md
│
├── Experiment2/
│   ├── PartA/
│   ├── PartB/
│   ├── PartC/
│   ├── PartD/
│   ├── PartE/
│   ├── PartF/
│   └── README.md
│
├── Experiment3/
│   ├── index.html
│   └── README.md
│
├── Experiment4/
│   ├── PartA/
│   │   └── index.html
│   ├── PartB/
│   │   └── index.html
│   └── README.md
│
├── Experiment5/
│   ├── index.html
│   ├── script.js
│   ├── script2.js
│   └── README.md
│
├── Experiment7,8/
│   ├── index.html
│   └── app.js
│
├── Experiment12/
│   └── nodejs-express-lab/
│       ├── app.js
│       ├── package.json
│       └── views/
│           ├── home.ejs
│           ├── users.ejs
│           └── profile.ejs
│
├── Experiment12B/
│   ├── session-cookie-demo/
│   │   └── server.js
│   └── source/
│       ├── cookie-example.js
│       └── session-example.js
│
├── Experiment13/
│   └── mongoose-demo/
│       ├── server.js
│       └── package.json
│
├── Experiment15/
│   └── django_todo_app/
│       ├── manage.py
│       ├── db.sqlite3
│       ├── todo/
│       └── todo_project/
│
├── Experiment15B/
│   ├── django todo app/
│   │   ├── todo/
│   │   ├── tasks/
│   │   ├── student_api/
│   │   └── todo_project/
│   └── uv exp/
│
├── Exam01B/
│   ├── app.js
│   ├── package.json
│   ├── public/
│   │   └── style.css
│   ├── views/
│   │   ├── index.ejs
│   │   └── new.ejs
│   └── README.md
│
└── README.md
```

---

# 🛠️ Technology Stack

### Languages

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-blue?logo=css3&logoColor=white)

### Frontend & Styling

![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?logo=bootstrap&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Utility_First-blue?logo=tailwindcss&logoColor=white)

- Responsive Web Design
- CSS Grid
- Flexbox
- Media Queries

### Backend

![Node.js](https://img.shields.io/badge/Node.js-Backend-green?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-Web_Framework-black?logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-Web_Framework-darkgreen?logo=django&logoColor=white)

### Database

![MongoDB](https://img.shields.io/badge/MongoDB-NoSQL-green?logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-blue?logo=sqlite&logoColor=white)

### Other Tools & Libraries

- EJS
- Mongoose
- Express Session
- Cookie Parser
- Django ORM
- npm
- Git & GitHub

---

# 🧠 Core Concepts Practiced

Across these experiments, the lab covers:

### Web Fundamentals

- HTML5
- Semantic HTML
- Forms and multimedia
- CSS styling
- CSS selectors
- Flexbox
- CSS Grid
- Responsive web design
- Media queries
- Bootstrap
- Tailwind CSS

### JavaScript

- JavaScript fundamentals
- Arrays and objects
- Functions
- String methods
- Modern JavaScript / ES6
- Classes
- Array methods
- DOM manipulation
- Event handling

### Backend Development

- Client–server architecture
- Node.js runtime
- Express server development
- HTTP methods
- Routing
- Route and query parameters
- Request and response handling
- Form processing
- JSON APIs
- Server-side rendering
- EJS templates
- Cookies
- Sessions
- State management
- Authentication basics

### Databases & Frameworks

- NoSQL databases
- MongoDB
- Mongoose ODM
- Database persistence
- Django architecture
- Django ORM
- SQLite
- URL routing
- External API handling
- CRUD operations
- Asynchronous programming
- Error handling

---

# 📈 Learning Progression

```text
HTML5 & Web Fundamentals
          │
          ▼
CSS Styling & Layout
          │
          ▼
Responsive Web Design
          │
          ▼
Bootstrap & Tailwind CSS
          │
          ▼
JavaScript Fundamentals
          │
          ▼
Modern JavaScript / ES6
          │
          ▼
Node.js & Express
          │
          ▼
Routing & HTTP
          │
          ▼
EJS Server-Side Rendering
          │
          ▼
Cookies & Sessions
          │
          ▼
MongoDB & Mongoose
          │
          ▼
Database-Backed Applications
          │
          ▼
Django & SQLite
          │
          ▼
APIs & External Data
          │
          ▼
Full Backend Applications
```

---

# ▶️ Running the Projects

Because the lab contains projects built using different technologies, setup depends on the experiment.

## HTML, CSS & JavaScript Experiments

For the frontend experiments, navigate to the required experiment directory and open its `index.html` file in a modern web browser.

These include:

```text
Experiment1
Experiment2
Experiment3
Experiment4
Experiment5
Experiment7,8
```

Some experiments, such as the Bootstrap and Tailwind implementations, may require an internet connection when external libraries are loaded through a CDN.

---

## Node.js / Express Projects

Navigate to the required project directory:

```bash
npm install
node app.js
```

For projects using `server.js`:

```bash
npm install
node server.js
```

Then open:

```text
http://localhost:3000
```

---

## Django Projects

Navigate to the directory containing `manage.py` and run:

```bash
python manage.py migrate
python manage.py runserver
```

Then open:

```text
http://127.0.0.1:8000/
```

> Some experiments may require additional setup such as a running MongoDB instance or experiment-specific dependencies.

---

# 🎯 Learning Outcomes

Through these experiments, the lab develops practical understanding of how modern web applications evolve from simple webpages into complete backend systems.

The implementations demonstrate how to:

- Structure webpages using semantic HTML5
- Style webpages using CSS3
- Create layouts using Flexbox and CSS Grid
- Build responsive webpages using media queries
- Use Bootstrap for component-based responsive development
- Use Tailwind CSS for utility-first styling
- Work with JavaScript arrays, objects, functions, and strings
- Apply modern JavaScript and ES6 concepts
- Manipulate the DOM and handle browser events
- Build and structure web applications
- Develop servers using Node.js and Express
- Process HTTP requests and form data
- Create dynamic server-rendered interfaces
- Maintain user state using cookies and sessions
- Connect applications to databases
- Work with MongoDB through Mongoose
- Build database-driven applications using Django
- Implement CRUD operations
- Organize applications using routes, models, views, and templates
- Handle APIs and external data
- Combine frontend and backend technologies into complete working applications

---

## 📖 Course

**Backend Development Lab**

Practical implementations covering **web development, responsive design, JavaScript, server-side programming, databases, APIs, state management, and backend frameworks**.

---

## 👩‍💻 Author

**Tanvi Bangre**

This repository represents hands-on coursework and experimentation carried out while learning and applying web and backend development concepts.
