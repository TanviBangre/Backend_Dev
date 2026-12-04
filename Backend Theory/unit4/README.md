# Backend Development — Unit 4

This folder contains the practical implementation covered in **Unit 4 of Backend Development**.

Unit 4 introduces **Docker and containerization** by packaging a FastAPI Student API inside a Docker container. The implementation demonstrates how an application, its Python environment and its dependencies can be bundled together and executed consistently using Docker.

---

## 📚 Topics Covered

- Docker fundamentals
- Containerization
- Docker images
- Docker containers
- Dockerfile
- `.dockerignore`
- Python base images
- Dependency management
- `requirements.txt`
- FastAPI
- Uvicorn
- REST API endpoints
- Port exposure
- Port mapping
- Docker image building
- Running containers
- Containerized backend applications

---

# 📂 Folder Structure

```text
unit4/
│
└── docker-student-api/
    │
    └── fastapi-app/
        ├── .dockerignore
        ├── Dockerfile
        ├── main.py
        └── requirements.txt
```

---

# 🐳 Docker Student API

The Unit 4 implementation contains a simple **Student API built using FastAPI and containerized using Docker**.

The application is located inside:

```text
docker-student-api/fastapi-app/
```

The project combines:

**Python + FastAPI + Uvicorn + Docker**

---

# ⚡ FastAPI Application

The main backend application is defined in:

```text
main.py
```

A FastAPI application is created to provide simple API endpoints for testing the containerized backend.

The application contains student data and exposes endpoints that return JSON responses.

---

# 🔗 API Endpoints

The application provides the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Basic API welcome/status response |
| `GET` | `/health` | Check whether the API is running |
| `GET` | `/students` | Return the student list |

---

## Root Endpoint

```text
GET /
```

The root route provides a basic response confirming that the API is available.

It can be used as the main entry point of the application.

---

## Health Check Endpoint

```text
GET /health
```

The health endpoint is used to check whether the backend service is running correctly.

Health endpoints are useful in containerized applications because they provide a simple way to verify that the application is available.

---

## Students Endpoint

```text
GET /students
```

This endpoint returns the student data from the FastAPI application as a JSON response.

It demonstrates how a normal backend API continues to work when executed inside a Docker container.

---

# 🐳 Dockerfile

The `Dockerfile` contains the instructions required to create the Docker image for the FastAPI application.

A Dockerfile generally defines:

```text
Base Image
     ↓
Working Directory
     ↓
Copy Dependency File
     ↓
Install Dependencies
     ↓
Copy Application Files
     ↓
Expose Application Port
     ↓
Start Application
```

---

## Python Base Image

The Docker image uses a Python base environment so that the FastAPI application can execute inside the container.

The base image provides the Python runtime required by the backend.

---

## Working Directory

A working directory is defined inside the container.

Application files are copied into this directory and subsequent commands execute from there.

This keeps the application organized inside the Docker image.

---

## Installing Dependencies

The dependency file is copied into the image and the required Python packages are installed.

```text
requirements.txt
```

This ensures that the container contains all libraries required by the FastAPI application.

---

# 📦 requirements.txt

The `requirements.txt` file defines the Python dependencies required by the project.

The main dependencies are:

```text
fastapi
uvicorn
```

### FastAPI

FastAPI is used to create the backend API.

### Uvicorn

Uvicorn acts as the ASGI server responsible for running the FastAPI application.

---

# 🚫 .dockerignore

The project contains:

```text
.dockerignore
```

A `.dockerignore` file works similarly to `.gitignore`.

It tells Docker which files and directories should **not be copied into the Docker build context**.

This can help:

- Reduce image size
- Avoid unnecessary files
- Improve build speed
- Keep development-specific files outside the image

---

# 🖼️ Docker Image

A **Docker image** is the packaged version of the application.

It contains everything required to run the project, including:

```text
Python Runtime
      +
FastAPI Application
      +
Python Dependencies
      +
Application Configuration
```

The Dockerfile acts as the instructions for creating this image.

---

# 📦 Docker Container

A **container** is a running instance of a Docker image.

```text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Docker Container
    ↓
FastAPI Application
```

The same image can be used to create multiple containers.

---

# 🔌 Port Exposure & Mapping

The FastAPI application runs on a port inside the container.

Docker port mapping makes that application accessible from the host computer.

For example:

```bash
docker run -p 8000:8000 fastapi-student-api
```

Here:

```text
8000:8000
  │     │
  │     └── Container Port
  │
  └──────── Host Port
```

The API can then be accessed from the host browser.

---

# 🏗️ Building the Docker Image

Navigate to the directory containing the `Dockerfile`:

```text
docker-student-api/fastapi-app/
```

Build the Docker image:

```bash
docker build -t fastapi-student-api .
```

### Command Breakdown

```text
docker build
```

Builds a Docker image.

```text
-t fastapi-student-api
```

Assigns the image the name `fastapi-student-api`.

```text
.
```

Uses the current directory as the Docker build context.

---

# ▶️ Running the Docker Container

After building the image, run:

```bash
docker run -p 8000:8000 fastapi-student-api
```

The FastAPI application will run inside the Docker container.

Open:

```text
http://localhost:8000
```

---

# 🧪 Testing the API

### Root Endpoint

```text
http://localhost:8000/
```

### Health Endpoint

```text
http://localhost:8000/health
```

### Students Endpoint

```text
http://localhost:8000/students
```

### FastAPI Documentation

FastAPI automatically provides Swagger UI documentation at:

```text
http://localhost:8000/docs
```

This interface can be used to view and test the available API endpoints.

---

# 🔍 Useful Docker Commands

### Build Image

```bash
docker build -t fastapi-student-api .
```

### View Docker Images

```bash
docker images
```

### Run Container

```bash
docker run -p 8000:8000 fastapi-student-api
```

### View Running Containers

```bash
docker ps
```

### View All Containers

```bash
docker ps -a
```

### Stop a Container

```bash
docker stop <container_id>
```

### Remove a Container

```bash
docker rm <container_id>
```

### Remove an Image

```bash
docker rmi fastapi-student-api
```

---

# 🔄 Normal Execution vs Docker

### Without Docker

```text
Source Code
     ↓
Install Python
     ↓
Install Dependencies
     ↓
Configure Environment
     ↓
Run FastAPI
```

The host machine must have the required runtime and dependencies installed.

### With Docker

```text
Docker Image
     ↓
Docker Container
     ↓
FastAPI Application
```

The application's runtime and dependencies are packaged with the image.

This makes it easier to run the same application consistently across different environments.

---

# 🏗️ Application Architecture

```text
             Client / Browser
                    │
                    │ HTTP Request
                    ▼
            Host Port :8000
                    │
                    │ Docker Port Mapping
                    ▼
        ┌─────────────────────────┐
        │    Docker Container     │
        │                         │
        │      Uvicorn Server     │
        │            │            │
        │            ▼            │
        │       FastAPI App       │
        │            │            │
        │     ┌──────┴──────┐     │
        │     ▼             ▼     │
        │  /health      /students │
        │                         │
        └─────────────────────────┘
```

---

# 🛠️ Technologies Used

### Language

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

### Backend

![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-ASGI-499848)

### Containerization

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

### Concepts

- REST APIs
- Containerization
- Docker images
- Docker containers
- Dependency management
- Port mapping
- ASGI server
- API health checks

---

# 📈 Unit 4 Learning Progression

```text
FastAPI Application
        ↓
Application Dependencies
        ↓
requirements.txt
        ↓
Docker Fundamentals
        ↓
Dockerfile
        ↓
Docker Image
        ↓
Docker Container
        ↓
Port Exposure & Mapping
        ↓
Containerized FastAPI API
```

---

# 🎯 Learning Outcomes

After completing Unit 4, we are able to:

- Understand the purpose of containerization
- Understand the difference between Docker images and containers
- Write a basic Dockerfile
- Use a Python base image
- Define application dependencies using `requirements.txt`
- Use `.dockerignore`
- Build Docker images
- Run Docker containers
- Map host and container ports
- Run a FastAPI application inside Docker
- Use Uvicorn as the FastAPI ASGI server
- Access API endpoints running inside a container
- Use health-check endpoints
- Test FastAPI endpoints through Swagger UI
- Use common Docker commands
- Understand how Docker provides a consistent application environment

---

## 📖 Course

**Backend Development — Unit 4**

Docker, containerization and deployment of a FastAPI backend application.

---

## 👩‍💻 Author

**Tanvi Bangre**
