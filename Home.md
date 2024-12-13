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

2.Install Backend Dependencies:
cd backend
npm install

3.Install Frontend Dependencies:
cd ..
npm install

4.Setup MongoDB:
Create a free MongoDB cluster on [MongoDB Atlas](https://www.mongodb.com/atlas/database).
Add your MongoDB URI to the backend/.env file:
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/todolist?retryWrites=true&w=majority

5.Start the Servers:
Backend: