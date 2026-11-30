# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API in Python using the FastAPI framework. You will create endpoints that return data, accept data from clients, and test them in your browser.

## 📝 Tasks

### 🛠️ Task 1: Create Your First Endpoint

#### Description
Install FastAPI and Uvicorn, then create a web application with a single endpoint that returns a greeting.

#### Requirements
Completed program should:

- Install `fastapi` and `uvicorn` with `pip`
- Create a file named `main.py` that defines a FastAPI app
- Provide a `GET /` endpoint that returns a JSON greeting, such as `{"message": "Hello, API!"}`
- Run the server with `uvicorn main:app --reload` and open `http://127.0.0.1:8000/` in your browser to confirm the response


### 🛠️ Task 2: Manage a List of Books

#### Description
Extend your API so it stores a list of books in memory and lets clients read and add books.

#### Requirements
Completed program should:

- Store books in a Python list of dictionaries, each with a `title` and an `author`
- Provide a `GET /books` endpoint that returns the full list
- Provide a `POST /books` endpoint that accepts a new book and adds it to the list
- Return the newly added book from `POST /books`
- Use the interactive docs at `http://127.0.0.1:8000/docs` to test both endpoints
