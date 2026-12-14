# Task 3: Books REST API (Node.js and Express)

A simple REST API for CRUD operations on books. Data is stored in memory (no database), so it resets when the server restarts.

## Setup
```bash
npm install
npm start
```
The server runs at `http://localhost:3000`.

## Endpoints
| Method | URL | Body (JSON) | Success |
|--------|-----|-------------|---------|
| GET | `/books` | - | 200, list of books |
| GET | `/books/:id` | - | 200, one book |
| POST | `/books` | `{ "title": "...", "author": "..." }` | 201, new book |
| PUT | `/books/:id` | `{ "title": "...", "author": "..." }` | 200, updated book |
| DELETE | `/books/:id` | - | 200, deleted book |

Errors: `400` for missing or invalid data, `404` when the book or route is not found.

## Testing with Postman
1. Start the server with `npm start`.
2. Create a request, pick the method and enter the URL.
3. For POST and PUT, open **Body → raw → JSON** and enter the book data.
4. Screenshots of the tests are in `screenshots/`.

## Tools
Node.js, Express, VS Code, Postman
