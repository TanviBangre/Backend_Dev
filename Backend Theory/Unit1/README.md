# Backend Development — Unit 1

This folder contains the practical implementations and examples covered in **Unit 1 of Backend Development**.

The unit introduces different approaches to backend development using **Node.js, Express.js, Flask and FastAPI**, along with templating, API development, cookies, sessions and browser storage.

---

## 📚 Topics Covered

- Node.js & Express.js
- Express routing
- EJS templating
- Flask
- Flask JSON APIs
- FastAPI
- REST API basics
- CRUD operations
- Path parameters
- Query parameters
- Pydantic models
- Request validation
- HTTP status codes
- Cookies
- Sessions
- Local Storage
- Session Storage
- Jinja2 templates
- Server-side rendering

---

# 📂 Folder Structure

```text
Unit1/
│
├── Assignment1_notesApp/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── README.md
│
├── demo1/
│   ├── server.js
│   ├── package.json
│   └── views/
│       ├── home.ejs
│       └── students.ejs
│
├── demo2/
│   └── backend-project/
│       └── app.py
│
├── demo3/
│   └── main.py
│
├── lecture06/
│   ├── cookies/
│   │   └── app.js
│   ├── session/
│   │   └── app.js
│   └── package.json
│
├── lecture07_to do list/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── lecture08/
    ├── main.py
    └── templates/
        ├── home.html
        └── students.html
```

---

# 📝 Assignment 1 — Notes Application

`Assignment1_notesApp` contains a browser-based **Notes Application** built using HTML, CSS and JavaScript.

### Files

- `index.html` — application structure
- `style.css` — application styling
- `app.js` — notes functionality
- `README.md` — detailed assignment documentation

This assignment provides practice with JavaScript and frontend application logic before moving further into server-side development.

---

# 🔹 Demo 1 — Express.js & EJS

The first backend demo creates a simple **Student application using Express.js and EJS**.

### Technologies

- Node.js
- Express.js
- EJS

### Routes

```text
GET /
GET /students
```

The application stores sample student data:

```text
ID    Name     Branch
1     Aarav    CSE
2     Diya     ECE
3     Rohan    IT
```

The `/` route renders the `home.ejs` template, while `/students` passes the student data to `students.ejs`.

### Concepts Practiced

- Express server creation
- Routing
- EJS view engine
- Server-side rendering
- Passing data from Express to templates
- Dynamic HTML generation

---

# 🔹 Demo 2 — Flask Student API

Demo 2 introduces backend API development using **Flask**.

The application creates a simple Student Management API using Python.

### Routes

```text
GET /
GET /students
GET /students/<student_id>
```

### Functionality

`GET /`

Returns:

```text
Student Management API
```

`GET /students`

Returns all students as JSON.

`GET /students/<student_id>`

Returns a specific student using the supplied ID.

If the student does not exist, the server returns:

```json
{
  "error": "Student not found"
}
```

with HTTP status code `404`.

### Concepts Practiced

- Flask application creation
- Python backend development
- API routes
- Path parameters
- JSON responses
- Searching data
- HTTP 404 responses

---

# 🔹 Demo 3 — FastAPI Student Management API

Demo 3 develops a more complete **Student Management REST API using FastAPI**.

### Technologies

- Python
- FastAPI
- Pydantic

### Student Model

```python
class Student(BaseModel):
    id: int
    name: str
    branch: str
```

A separate `StudentCreate` model is used when creating or updating student records.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/students` | Get all students |
| `GET` | `/students/{student_id}` | Get a student by ID |
| `POST` | `/students` | Create a new student |
| `PUT` | `/students/{student_id}` | Update a student |
| `DELETE` | `/students/{student_id}` | Delete a student |

### Query Parameters

Students can also be filtered according to their branch:

```text
GET /students?branch=CSE
```

### Concepts Practiced

- FastAPI application creation
- Pydantic models
- Data validation
- Path parameters
- Query parameters
- GET requests
- POST requests
- PUT requests
- DELETE requests
- CRUD operations
- Response models
- HTTP status codes
- Exception handling
- `HTTPException`

FastAPI also provides interactive API documentation, making the endpoints easy to test during development.

---

# 🍪 Lecture 06 — Cookies

The cookies example demonstrates how information can be stored in the client's browser and accessed during later HTTP requests.

### Routes

```text
GET /setcookie
GET /getcookie
GET /deletecookie
```

### Operations

**Set Cookie**

```text
/setcookie
```

Creates a `username` cookie with an expiry time.

**Read Cookie**

```text
/getcookie
```

Reads the stored username using:

```javascript
req.cookies.username
```

**Delete Cookie**

```text
/deletecookie
```

Removes the stored cookie using `clearCookie()`.

### Concepts Practiced

- `cookie-parser`
- Creating cookies
- Reading cookies
- Deleting cookies
- Cookie expiration
- `httpOnly`
- Cookie configuration

---

# 🔐 Lecture 06 — Sessions

The session example demonstrates how a server can maintain user information between multiple requests.

### Routes

```text
GET /login
GET /profile
GET /logout
```

### Login

The `/login` route stores the username in the session:

```javascript
req.session.username = 'JohnDoe';
```

### Profile

The `/profile` route checks whether the user has an active session before displaying the profile response.

### Logout

The `/logout` route destroys the current session.

### Concepts Practiced

- `express-session`
- Session creation
- Session variables
- Accessing session data
- Session expiration
- Session destruction
- Basic login/logout flow

---

# 💾 Lecture 07 — Todo List & Browser Storage

Lecture 07 contains a simple **Todo List application** that demonstrates browser-side storage.

### Features

- Add tasks
- Display tasks
- Delete tasks
- Clear all tasks
- Preserve tasks after page refresh

### Local Storage

Tasks are stored using:

```javascript
localStorage.setItem("tasks", JSON.stringify(tasks));
```

The stored tasks are retrieved when the page loads:

```javascript
JSON.parse(localStorage.getItem("tasks"))
```

This allows tasks to remain available even after the page is refreshed.

### Session Storage

The most recently added task is also stored using:

```javascript
sessionStorage.setItem("lastTask", task);
```

### Concepts Practiced

- `localStorage`
- `sessionStorage`
- JSON serialization
- `JSON.stringify()`
- `JSON.parse()`
- DOM manipulation
- JavaScript arrays
- Dynamic task rendering

---

# 🔹 Lecture 08 — FastAPI with Jinja2 Templates

Lecture 08 combines **FastAPI with Jinja2 templates** to generate dynamic HTML pages on the server.

### Technologies

- FastAPI
- Jinja2
- HTML
- Uvicorn

The application maintains a list of students and passes that information to an HTML template.

### Main Route

```text
GET /
```

The route renders:

```text
students.html
```

and supplies the student data to the template.

### Concepts Practiced

- FastAPI
- `HTMLResponse`
- Jinja2
- `Jinja2Templates`
- Template rendering
- Passing backend data to HTML
- Server-side rendering
- Uvicorn

This demonstrates the difference between returning raw JSON from an API and generating a complete HTML page using backend data.

---

# 🛠️ Technologies Used

### Languages

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

### Other

- EJS
- Jinja2
- Pydantic
- Uvicorn
- Express Session
- Cookie Parser
- Local Storage
- Session Storage

---

# ▶️ Running the Examples

## Express / EJS

Navigate to `demo1`:

```bash
npm install
node server.js
```

Open:

```text
http://localhost:3000
```

---

## Flask

Navigate to:

```text
demo2/backend-project
```

Run:

```bash
python app.py
```

The Flask development server will display the local URL in the terminal.

---

## FastAPI

For `demo3`, run the FastAPI application using Uvicorn:

```bash
uvicorn main:app --reload
```

The API can then be accessed at:

```text
http://127.0.0.1:8000
```

Interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

---

## Cookies & Sessions

Navigate to the required example inside `lecture06` and install the required Node.js dependencies:

```bash
npm install
```

Run the appropriate application:

```bash
node app.js
```

Then access its routes through:

```text
http://localhost:3000
```

---

## Lecture 07 Todo List

Open:

```text
lecture07_to do list/index.html
```

directly in a web browser.

---

## FastAPI + Jinja2

Navigate to `lecture08` and run:

```bash
python main.py
```

Then open:

```text
http://127.0.0.1:8000
```

---

# 📈 Unit 1 Learning Progression

```text
Frontend JavaScript Practice
          ↓
Node.js & Express
          ↓
EJS Templates
          ↓
Flask APIs
          ↓
FastAPI
          ↓
Pydantic & Validation
          ↓
REST / CRUD Operations
          ↓
Cookies & Sessions
          ↓
Browser Storage
          ↓
FastAPI + Jinja2
          ↓
Dynamic Server-Side Rendering
```

---

# 🎯 Learning Outcomes

After completing Unit 1, we are able to:

- Understand the basic working of backend applications
- Create servers using Express, Flask and FastAPI
- Define and handle application routes
- Return text, JSON and HTML responses
- Work with path and query parameters
- Build basic REST APIs
- Implement CRUD operations
- Validate request data using Pydantic
- Handle errors and HTTP status codes
- Render dynamic pages using EJS
- Use cookies to store client-side information
- Maintain server-side state using sessions
- Understand local storage and session storage
- Render HTML templates using FastAPI and Jinja2
- Understand the basic request-response flow of web applications

---

## 📖 Course

**Backend Development — Unit 1**

Backend fundamentals, web frameworks, APIs, state management and server-side rendering.

---

## 👩‍💻 Author

**Tanvi Bangre**
