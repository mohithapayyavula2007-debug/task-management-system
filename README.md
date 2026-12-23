# Task Management System

## Project Overview
A Task Management System built using Node.js, Express.js, and MongoDB. It allows users to create, view, update, delete, search, filter, and sort tasks.

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Features
- Create a new task
- Get all tasks
- Get a single task by ID
- Update tasks
- Delete tasks
- Search tasks by title or description
- Filter tasks by status and priority
- Sort tasks by creation date
- Error handling

## Installation

1. Clone the repository.
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

4. Start the development server:

```bash
npm run dev
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get single task |
| PUT | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |

## Author
Mohitha P