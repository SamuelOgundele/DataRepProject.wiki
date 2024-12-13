# MERN To-Do App

## Overview
The MERN To-Do App is a task management web application built using the MERN stack:
- **MongoDB**: Database for storing tasks.
- **Express.js**: Backend framework for API routes.
- **React**: Frontend library for user interface.
- **Node.js**: Runtime environment for the server.

### Features
- Add tasks with title, description, due date, and priority.
- Edit existing tasks.
- Mark tasks as completed or delete them.
- Search and filter tasks by priority.

---

## Getting Started
Follow the steps below to install, configure, and run the application.

# Installation Guide

## Prerequisites
Ensure the following software is installed on your system:
- Node.js (v16 or later)
- MongoDB (cloud or local setup)
- Git

---

## Steps to Install
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/yourusername/your-repository.git
   cd your-repository

## Install Backend Dependencies:
2. **Creating Backend**:
   ```bash
   cd backend
   npm install

## Install Frontend Dependencies:
2. **Creating Frontend**:
   ```bash
   cd ..
   npm install

## Setup MongoDB:
4. Create a free MongoDB cluster on [MongoDB Atlas](https://www.mongodb.com/atlas/database).
Add your MongoDB URI to the backend/.env file:
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/todolist?retryWrites=true&w=majority

## Start the Servers:
5. **Running mongoDB & App**:
   ```bash
   - Backend:
   cd backend
   npm run dev

   -Frontend:
   ```bash
   cd frontend
   npm start

6. Open your browser at http://localhost:3000 to use the app.


---

#### **Page 3: Usage Instructions**
Create a user guide for the application.

```markdown
# User Guide

## Adding a Task
1. Click the "Add Task" button on the navbar.
2. Fill in the title, description, due date, and priority.
3. Click "Add Task" to save the task.

---

## Editing a Task
1. On the Task List page, click the "Edit" button next to a task.
2. Update the task details in the form.
3. Click "Update Task" to save changes.

---

## Deleting a Task
1. On the Task List page, click the "Delete" button next to a task.
2. Confirm the deletion if prompted.

---

## Searching and Filtering Tasks
1. Use the search bar to find tasks by title.
2. Filter tasks by priority using the dropdown menu.

---

## Marking a Task as Completed
- A completed task can be visually distinguished or updated in the future version.

Page 4: API Documentation
Create a technical API documentation page.
# API Documentation

## Base URL
`http://localhost:4000`

---

## Routes

### 1. Fetch All Tasks
- **Endpoint**: `/tasks`
- **Method**: `GET`
- **Response**:
  ```json
  [
      {
          "_id": "task_id",
          "title": "Task Title",
          "description": "Task Description",
          "priority": "High",
          "dueDate": "2024-12-12",
          "completed": false
      }
  ]
Features:

- Fetch Task by ID
Endpoint: /tasks/:id
Method: GET
Response:
{
    "_id": "task_id",
    "title": "Task Title",
    "description": "Task Description",
    "priority": "Medium",
    "dueDate": "2024-12-15",
    "completed": false
}

- Add Task
Endpoint: /tasks
Method: POST
Body:
{
    "title": "New Task",
    "description": "Task details",
    "priority": "Low",
    "dueDate": "2024-12-20"
}

- Update Task
Endpoint: /tasks/:id
Method: PUT
Body:
{
    "title": "Updated Task Title",
    "description": "Updated details",
    "priority": "High"
}

-  Delete Task
Endpoint: /tasks/:id
Method: DELETE
Response:
{
    "message": "Task deleted successfully"
}


---

### **4. Save and Publish**
After creating the pages, click **"Save Page"** to publish the documentation.

---

Let me know if you need help setting this up or have additional sections to include! 😊

