# 🧠 Synapse API

A RESTful Task Management API built with **Node.js**, **Express.js**, and a clean architecture approach inspired by the concept of the human nervous system.

This project demonstrates backend API development principles including routing, validation, middleware, error handling, CRUD operations, and RESTful design.

---

## 🚀 Features

### ✅ Complete CRUD Operations
- Create Tasks
- Read Tasks
- Update Tasks
- Delete Tasks

### 🔒 Input Validation
- Request body validation
- Parameter validation
- Meaningful error messages
- Data integrity enforcement

### 🛡️ Error Handling
- Global error handling middleware
- Custom 404 responses
- Consistent JSON error structure

### 📡 RESTful Architecture
- Resource-based endpoints
- Semantic HTTP methods
- Proper status codes
- JSON-based communication

### 🔍 Filtering Support
Filter tasks using query parameters:

```http
GET /api/tasks?completed=true
GET /api/tasks?priority=high
```

---

# 🏗️ Project Structure

```bash
synapse-api/
│
├── server.js
├── package.json
│
├── routes/
│   └── tasks.js
│
├── middleware/
│   ├── validate.js
│   └── errorHandler.js
│
└── data/
    └── store.js
```

---

# 🛠️ Tech Stack

- Node.js
- Express.js
- JavaScript (ES6+)
- REST API
- Middleware Architecture

---

# 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/synapse-api.git
```

Move into the project directory:

```bash
cd synapse-api
```

Install dependencies:

```bash
npm install
```

---

# ▶️ Running the Project

Start the server:

```bash
npm start
```

Development mode:

```bash
npm run dev
```

Server runs at:

```bash
http://localhost:3000
```

---

# 📖 API Endpoints

## Health Check

### GET

```http
/api/health
```

Response:

```json
{
  "status": "success",
  "message": "Synapse API is online and responding."
}
```

---

## Get All Tasks

### GET

```http
/api/tasks
```

Response:

```json
{
  "status": "success",
  "count": 3,
  "data": [...]
}
```

---

## Get Task By ID

### GET

```http
/api/tasks/:id
```

Example:

```http
/api/tasks/1
```

---

## Create Task

### POST

```http
/api/tasks
```

Request Body:

```json
{
  "title": "Learn Express",
  "description": "Build a REST API",
  "priority": "high",
  "completed": false
}
```

Response:

```json
{
  "status": "success",
  "data": {
    "id": 4
  }
}
```

---

## Update Task

### PUT

```http
/api/tasks/:id
```

Request Body:

```json
{
  "completed": true
}
```

---

## Delete Task

### DELETE

```http
/api/tasks/:id
```

Response:

```http
204 No Content
```

---

# 📋 Validation Rules

### Title
- Required
- Must be a string
- Minimum 3 characters

### Description
- Optional
- Must be a string

### Priority
Allowed values:

```text
low
medium
high
```

### Completed

```text
true
false
```

---

# 📊 HTTP Status Codes

| Status Code | Meaning |
|------------|---------|
| 200 | Success |
| 201 | Created |
| 204 | Deleted Successfully |
| 400 | Bad Request |
| 404 | Resource Not Found |
| 500 | Internal Server Error |

---

# 🧪 Example Requests

### Create Task

```bash
curl -X POST http://localhost:3000/api/tasks \
-H "Content-Type: application/json" \
-d '{
"title":"Build API",
"description":"Create Express backend",
"priority":"high"
}'
```

### Get Tasks

```bash
curl http://localhost:3000/api/tasks
```

---

# 🔮 Future Improvements

- MongoDB Integration
- PostgreSQL Support
- JWT Authentication
- User Accounts
- Pagination
- Search Functionality
- Swagger Documentation
- Docker Deployment

---

# 👩‍💻 Author

**Sonakshi Sharma**

B.Tech CSE Student | Full Stack Developer Aspirant

---

# 📜 License

This project is licensed under the MIT License.

---

⭐ If you found this project useful, consider giving it a star on GitHub!
