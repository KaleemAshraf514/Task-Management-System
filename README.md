# Task Management System

Task Management System is a full-stack web application built to help users manage their tasks efficiently.
It provides secure authentication, task creation and tracking, and a responsive user interface for managing productivity.

---

## Features

* User authentication (register/login with JWT)
* Create, update, and delete tasks
* Track task completion status
* Role-based access with secure routes
* Responsive UI for both desktop and mobile
* RESTful API backend for scalability

---

## Tech Stack

**Frontend:**

* React.js (Vite)
* Context API for state management
* CSS for styling

**Backend:**

* Node.js, Express.js
* MongoDB with Mongoose models
* JWT authentication and middleware
* REST API with modular routes

---

## Project Structure

* `backend/` – Node.js + Express API for authentication and tasks
* `frontend/` – React-based user interface
* `backend/src/models/` – User and Task schemas (MongoDB)
* `backend/src/controllers/` – Authentication and task handling logic
* `frontend/src/pages/` – UI pages such as Login, Register, Dashboard

---

## Getting Started

### Prerequisites

* Node.js >= 16
* MongoDB instance (local or cloud, e.g., MongoDB Atlas)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/Task-Management-System.git
   cd Task-Management-System
   ```

2. Setup backend:

   ```bash
   cd backend
   npm install
   npm start
   ```

3. Setup frontend:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

4. Open your browser and visit:

   ```
   http://localhost:5173
   ```

---

## API Endpoints (Backend)

### Authentication

* `POST /api/auth/register` – Register a new user
* `POST /api/auth/login` – Login and receive JWT

### Tasks

* `GET /api/tasks` – Get all tasks (for logged-in user)
* `POST /api/tasks` – Create a new task
* `PUT /api/tasks/:id` – Update a task
* `DELETE /api/tasks/:id` – Delete a task

---

## Objectives

* Provide a simple yet powerful task management solution
* Demonstrate full-stack development using the MERN stack
* Implement JWT authentication and secure APIs
* Build a foundation for a scalable productivity application

---

## License

This project is licensed under the MIT License.
