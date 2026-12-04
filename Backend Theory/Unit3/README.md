# Backend Development — Unit 3

This folder contains the practical implementations covered in **Unit 3 of Backend Development**.

Unit 3 focuses on backend application development using **Express.js and Django**, with emphasis on routing, JSON responses, Django project structure, URL configuration and custom middleware.

---

## 📚 Topics Covered

- Express.js
- Express server creation
- JSON middleware
- Basic API routing
- Django
- Django project structure
- Django applications
- Views
- URL routing
- Path parameters
- JSON responses
- Django middleware
- Request/response lifecycle
- Custom request logging
- Response status logging
- Request processing time

---

# 📂 Folder Structure

```text id="0mmntb"
Unit3/
│
├── Lecture25/
│   └── express-api/
│       ├── app.js
│       ├── package.json
│       ├── package-lock.json
│       └── .gitingnore
│
└── Lecture26/
    └── student_system/
        ├── manage.py
        ├── db.sqlite3
        │
        ├── student_system/
        │   ├── __init__.py
        │   ├── settings.py
        │   ├── urls.py
        │   ├── asgi.py
        │   └── wsgi.py
        │
        └── students/
            ├── __init__.py
            ├── admin.py
            ├── apps.py
            ├── middleware.py
            ├── models.py
            ├── tests.py
            ├── urls.py
            ├── views.py
            └── migrations/
```

---

# 🔹 Lecture 25 — Express Student Management API

Lecture 25 introduces a basic backend API using **Node.js and Express.js**.

The application creates an Express server running on:

```text id="u5i6pf"
http://localhost:3000
```

---

## Express Setup

The Express module is imported and an application is initialized:

```javascript id="vwq2cr"
const express = require('express');
const app = express();

const PORT = 3000;
```

---

## JSON Middleware

The application uses Express's built-in JSON middleware:

```javascript id="pq0h30"
app.use(express.json());
```

This allows the server to parse incoming requests containing JSON data.

---

## Basic Route

The application currently defines a basic GET route:

```text id="ry7we1"
GET /
```

It returns:

```text id="mjffdf"
Welcome to the Student Management API
```

The route is implemented using:

```javascript id="aq6v5b"
app.get('/', (req, res) => {
    res.send('Welcome to the Student Management API');
});
```

---

## Starting the Server

The Express server listens on port `3000`:

```javascript id="1gbw4q"
app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
});
```

### Concepts Practiced

- Node.js
- Express.js
- Creating an Express application
- Starting a web server
- Port configuration
- GET routes
- Request and response handling
- `express.json()`
- JSON request parsing
- Basic API structure

---

# 🔹 Lecture 26 — Django Student Management API

Lecture 26 implements a **Student Management API using Django**.

The project demonstrates how Django organizes backend applications into separate projects and apps.

The main Django project is:

```text id="st4e6g"
student_system
```

and the application is:

```text id="jqm8zg"
students
```

---

# 🏗️ Django Project Structure

The Django implementation separates configuration from application logic.

```text id="m61olc"
student_system/
│
├── manage.py
│
├── db.sqlite3
│
├── student_system/     ← Project configuration
│
└── students/           ← Student application
```

### `student_system/`

Contains project-level configuration such as:

- Settings
- Root URL configuration
- ASGI configuration
- WSGI configuration

### `students/`

Contains application-specific functionality such as:

- Views
- URLs
- Models
- Middleware
- Admin configuration
- Tests
- Migrations

---

# 🔗 Django URL Routing

The root URL configuration connects incoming URLs to the appropriate views or application routes.

The project contains:

```text id="b3cltq"
/admin/
/api/students/
/
```

The student routes are included using:

```python id="t4i27q"
path("api/students/", include("students.urls"))
```

This keeps application-specific URLs inside the `students` app instead of placing every route in the main project configuration.

---

# 🏠 Root API Endpoint

The root endpoint is:

```text id="ek3b0z"
GET /
```

It returns a JSON response:

```json id="f8c24s"
{
  "message": "Welcome to the Student Management API",
  "version": "1.0",
  "status": "running"
}
```

This acts as a simple status endpoint for the application.

---

# 👨‍🎓 Student List Endpoint

The students application defines:

```text id="g98v13"
GET /api/students/
```

The endpoint currently returns:

```json id="wotj9q"
{
  "students": [],
  "message": "Student list endpoint"
}
```

This provides the basic structure for a student-list API.

---

# 🔍 Student Detail Endpoint

A specific student can be accessed using a student ID:

```text id="2p5s14"
GET /api/students/<student_id>/
```

For example:

```text id="3gmqfd"
GET /api/students/5/
```

returns:

```json id="dz65cl"
{
  "student_id": 5,
  "message": "Student detail endpoint"
}
```

The route is defined using Django's integer path converter:

```python id="ef48nm"
path("<int:student_id>/", views.student_detail)
```

### Concepts Practiced

- URL parameters
- Django path converters
- Dynamic routes
- Passing URL values to views
- JSON API responses

---

# 📤 JSON Responses

The Django API uses:

```python id="hp3vx2"
from django.http import JsonResponse
```

Views return Python dictionaries as JSON responses.

Example:

```python id="6g98cr"
def index(request):
    return JsonResponse({
        "message": "Welcome to the Student Management API",
        "version": "1.0",
        "status": "running"
    })
```

This demonstrates how Django can be used to create API endpoints without rendering HTML templates.

---

# ⚙️ Custom Django Middleware

One of the main concepts demonstrated in Lecture 26 is **custom middleware**.

The project defines:

```text id="9p5oaw"
students/middleware.py
```

with a custom class:

```python id="md7o3k"
class SimpleLoggingMiddleware:
```

The middleware runs during the Django request-response cycle.

---

# 🔄 Request–Response Lifecycle

The middleware works between the incoming request and the final response.

```text id="xl9pbv"
Client Request
      ↓
SimpleLoggingMiddleware
      ↓
Django URL Routing
      ↓
View
      ↓
JsonResponse
      ↓
SimpleLoggingMiddleware
      ↓
Client Response
```

Before the view executes, the middleware records information about the incoming request.

After the view returns a response, the middleware records information about the response.

---

# 📝 Request Logging

Before processing the request, the middleware logs:

```python id="vby6l6"
logger.info(
    "Request: %s %s",
    request.method,
    request.get_full_path()
)
```

This records information such as:

```text id="4s9v23"
Request: GET /api/students/
```

The logged information includes:

- HTTP method
- Requested URL/path

---

# ⏱️ Request Processing Time

The middleware also measures how long Django takes to process the request.

Before processing:

```python id="r21lmg"
start_time = time.perf_counter()
```

After receiving the response:

```python id="9t7j9a"
duration_ms = (time.perf_counter() - start_time) * 1000
```

The result is measured in **milliseconds**.

---

# 📥 Response Logging

After the request has been processed, the middleware logs:

- HTTP response status
- Processing duration

```python id="m5bl92"
logger.info(
    "Response: %s in %.2f ms",
    response.status_code,
    duration_ms,
)
```

An example log could look like:

```text id="rqj44e"
Request: GET /api/students/
Response: 200 in 2.31 ms
```

This makes middleware useful for monitoring application requests and performance.

---

# 🔧 Registering Custom Middleware

The custom middleware is registered inside Django's `MIDDLEWARE` configuration:

```python id="vyazk4"
MIDDLEWARE = [
    "students.middleware.SimpleLoggingMiddleware",
    ...
]
```

Once registered, the middleware automatically runs for requests handled by the Django application.

---

# 🗄️ SQLite Database

The Django project also contains:

```text id="yx16nl"
db.sqlite3
```

SQLite is Django's default lightweight relational database.

The current `Student Management API` implementation mainly demonstrates **routing, JSON responses and middleware**, while the included database provides the standard Django database environment for further development.

---

# 🔄 Express vs Django in Unit 3

| Express.js | Django |
|---|---|
| JavaScript / Node.js | Python |
| Minimal web framework | Full web framework |
| Routes defined directly in `app.js` | URLs separated into URL configuration files |
| `res.send()` used for responses | `JsonResponse` used for JSON responses |
| `express.json()` handles JSON payloads | Django provides request handling through its framework |
| Application structure is flexible | Uses project and app structure |
| Middleware can be added with `app.use()` | Middleware is registered in `settings.py` |

Unit 3 therefore shows two different approaches to creating backend applications.

---

# 🛠️ Technologies Used

### Languages

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)

### Database

![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

### Other Concepts

- REST API basics
- JSON
- URL routing
- Middleware
- Logging
- Request/response lifecycle
- HTTP methods

---

# ▶️ Running the Projects

## Lecture 25 — Express API

Navigate to:

```text id="grcb1h"
Lecture25/express-api/
```

Install dependencies:

```bash id="r5p5tk"
npm install
```

Run the application:

```bash id="hnszk4"
node app.js
```

Open:

```text id="dv25n2"
http://localhost:3000
```

The response should be:

```text id="d27wp9"
Welcome to the Student Management API
```

---

## Lecture 26 — Django Student System

Navigate to:

```text id="n7qprr"
Lecture26/student_system/
```

Run database migrations if required:

```bash id="pz0kpt"
python manage.py migrate
```

Start the Django development server:

```bash id="g4q1oq"
python manage.py runserver
```

Open:

```text id="4nx35d"
http://127.0.0.1:8000/
```

### Available Endpoints

```text id="og6b0a"
GET /
GET /api/students/
GET /api/students/<student_id>/
```

Examples:

```text id="c5t09y"
http://127.0.0.1:8000/

http://127.0.0.1:8000/api/students/

http://127.0.0.1:8000/api/students/1/
```

The Django admin interface is also available at:

```text id="ou3fwd"
http://127.0.0.1:8000/admin/
```

---

# 📈 Unit 3 Learning Progression

```text id="h6g3pu"
Express.js
     ↓
Basic API Server
     ↓
Routing & JSON Middleware
     ↓
Django Framework
     ↓
Django Project & App Structure
     ↓
URL Configuration
     ↓
Views
     ↓
JsonResponse
     ↓
Dynamic URL Parameters
     ↓
Request/Response Lifecycle
     ↓
Custom Middleware
     ↓
Request Logging & Timing
```

---

# 🎯 Learning Outcomes

After completing Unit 3, we are able to:

- Create a basic API server using Express.js
- Use Express JSON middleware
- Define backend routes
- Understand basic request and response handling
- Create a Django project and application
- Understand Django's project structure
- Configure URLs at project and application level
- Create function-based Django views
- Return JSON responses using `JsonResponse`
- Create dynamic routes using path parameters
- Understand the Django request-response lifecycle
- Create custom Django middleware
- Register middleware in Django settings
- Log HTTP request information
- Log response status codes
- Measure request processing time
- Understand the differences between Express and Django backend structure

---

## 📖 Course

**Backend Development — Unit 3**

Express.js, Django backend development, routing, JSON APIs and custom middleware.

---

## 👩‍💻 Author

**Tanvi Bangre**
