## Objective
Create a simple RESTful API to manage a collection of books. This API should support basic Create, Read, Update, and Delete (CRUD) operations.

---

## Project Description

Each book in the collection should have the following fields:

- `id`
- `title`
- `author`
- `year`
- `genre`

---

## Requirements

### API Endpoints

| Method | Endpoint       | Description         |
|--------|----------------|---------------------|
| GET    | `/books`       | Get all books       |
| GET    | `/books/:id`   | Get book by ID      |
| POST   | `/books`       | Add new book        |
| PUT    | `/books/:id`   | Update book by ID   |
| DELETE | `/books/:id`   | Delete book by ID   |

### Storage

- Use `Postgres`

### Technology

- Node.js + Express
- You may choose various web framework: i.e `express`, `hono`, `fastapi`, etc

---

## Submission

Please submit the following:

- Create branch with your name from the repo and push to origin
- A `README.md` file containing how to install and run the API