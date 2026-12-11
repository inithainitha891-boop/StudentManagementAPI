# Student Management REST API

## Project Description
The Student Management REST API is a backend application developed using Node.js, Express.js, and MySQL. It helps manage student information through RESTful API operations.

## Technologies Used
- Node.js
- Express.js
- MySQL
- Postman

## Key Features
- Register a new student
- Retrieve all student details
- Retrieve student details by ID
- Update student information
- Delete student records
- MySQL database connectivity

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check server |
| GET | `/test-db` | Test database connection |
| POST | `/students` | Register student |
| GET | `/students` | Get all students |
| GET | `/students/:id` | Get student by ID |
| PUT | `/students/:id` | Update student |
| DELETE | `/students/:id` | Delete student |

## Installation Steps

1. Clone the repository.
2. Open the project folder.
3. Install dependencies:

```bash
npm install
```

4. Configure your MySQL database and `.env` file locally.
5. Start the server:

```bash
node server.js
```

6. Open Postman and test the API endpoints.

## Testing
All CRUD operations were tested using Postman.

## Project Status
Completed – Module 03, Week 3.

## Developed By
Initha D

B.Tech Artificial Intelligence and Machine Learning
