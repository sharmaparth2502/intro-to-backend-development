# Intro to Backend Development

A beginner-friendly project designed to help anyone understand the fundamentals of backend development using Node.js, Express.js, and MongoDB.

This repository provides a practical introduction to how backend applications work. It covers setting up a server, connecting to a database, creating REST APIs, handling user data, and performing CRUD operations.

The code and project structure are kept simple so that beginners can follow along, understand the logic, and use this project as a starting point for learning backend development.

## Project Status

**Completed — Beginner Learning Resource**

This project is complete and maintained as a reference for anyone starting their backend development journey.

No further feature development is planned.

## Technologies Used

- **Node.js** – JavaScript runtime used to run the backend.
- **Express.js** – Framework used to create the server and API routes.
- **MongoDB** – Database used to store application data.
- **Mongoose** – Used to interact with MongoDB.
- **bcryptjs** – Used for password hashing.
- **dotenv** – Used to manage environment variables.
- **Postman** – Used to test API endpoints.

## Project Structure

```text
intro-to-backend-development/
│
├── src/
│   ├── config/
│   │   └── database.js
│   │
│   ├── controllers/
│   │   ├── user.controller.js
│   │   └── post.controller.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   └── post.model.js
│   │
│   ├── routes/
│   │   ├── user.routes.js
│   │   └── post.routes.js
│   │
│   ├── app.js
│   └── index.js
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### Understanding the Folders

- **config/** – Contains the MongoDB database connection setup.
- **controllers/** – Contains the logic that handles API requests.
- **models/** – Defines the structure of data stored in MongoDB.
- **routes/** – Contains the API endpoints.
- **app.js** – Configures Express and connects the routes.
- **index.js** – Connects to the database and starts the server.

## Getting Started

Follow these steps to run the project on your computer.

### 1. Install the Requirements

Before starting, make sure you have:

- Node.js and npm installed.
- A MongoDB connection (MongoDB Atlas or a local MongoDB instance).
- Postman for testing APIs.

### 2. Clone the Repository

```bash
git clone https://github.com/sharmaparth2502/intro-to-backend-development.git
```

### 3. Open the Project Folder

```bash
cd intro-to-backend-development
```

### 4. Install Dependencies

```bash
npm install
```

### 5. Set Up Environment Variables

Create a `.env` file in the root folder.

Use `.env.example` as a reference:

```env
PORT=8000
MONGODB_URI=your_mongodb_connection_string
```

Replace the MongoDB URI with your own database connection string.

**Important:** Never upload your actual `.env` file or database credentials to GitHub.

### 6. Start the Backend Server

```bash
npm start
```

The server starts on port `8000` after successfully connecting to MongoDB.

## API Endpoints

The project includes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users/register` | Register a new user |
| GET | `/api/users` | Get all registered users |
| POST | `/api/posts` | Create a new post |
| GET | `/api/posts` | Get all posts |
| PUT | `/api/posts/:id` | Update an existing post |
| DELETE | `/api/posts/:id` | Delete a post |

## Understanding the APIs

### 1. Register a User

**POST** `/api/users/register`

Example request body:

```json
{
  "username": "Parth",
  "email": "parth@example.com",
  "password": "password123"
}
```

The password is hashed using bcryptjs before it is stored in MongoDB.

### 2. Get All Users

**GET** `/api/users`

Returns the registered users without exposing their passwords.

### 3. Create a Post

**POST** `/api/posts`

Example request body:

```json
{
  "title": "My First Post",
  "content": "Learning backend development.",
  "owner": "USER_MONGODB_OBJECT_ID"
}
```

Replace `USER_MONGODB_OBJECT_ID` with the MongoDB ID of an existing user.

### 4. Get All Posts

**GET** `/api/posts`

Returns all posts along with their owner details.

### 5. Update a Post

**PUT** `/api/posts/POST_ID`

Example request body:

```json
{
  "title": "Updated Post Title",
  "content": "Updated post content."
}
```

Replace `POST_ID` with the actual MongoDB ID of the post.

### 6. Delete a Post

**DELETE** `/api/posts/POST_ID`

Replace `POST_ID` with the ID of the post you want to delete.

## Testing with Postman

You can test all the APIs using Postman.

1. Start the backend server using `npm start`.
2. Open Postman.
3. Select the required HTTP method.
4. Enter the endpoint using `http://localhost:8000`.
5. For POST and PUT requests, select **Body → raw → JSON**.
6. Enter the required JSON data.
7. Click Send and check the response.

## Important Backend Concepts to Learn

If you are new to backend development, explore these concepts in the following order:

1. **Node.js** – Understand how JavaScript runs outside the browser.
2. **Express.js** – Learn how to create a backend server.
3. **Routes** – Understand how different API URLs work.
4. **Controllers** – Learn how request-handling logic is written.
5. **Models** – Understand how data is structured in MongoDB.
6. **MongoDB and Mongoose** – Learn how applications store and retrieve data.
7. **REST APIs** – Understand GET, POST, PUT, and DELETE requests.
8. **CRUD Operations** – Practise creating, reading, updating, and deleting data.
9. **Validation and Error Handling** – Learn how to handle incorrect requests.
10. **Password Hashing** – Understand why passwords should not be stored as plain text.

## Security and Current Limitations

This project includes some basic security and validation practices:

- Passwords are hashed using bcryptjs.
- Duplicate email registration is prevented.
- Email format and required fields are validated.
- User input is trimmed where appropriate.
- Password fields are excluded from user retrieval responses.
- Environment variables are used to keep database credentials private.
- Common errors are handled with appropriate HTTP status codes.

### Limitations

- User registration is implemented, but login and logout are not included.
- Authentication and authorization are not implemented.
- Post ownership is checked during creation, but update and delete operations do not require authentication.
- Role-based access control is not included.

This is an introductory learning project, not a production-ready backend application.

## Conclusion

This repository provides a practical starting point for understanding backend development with Node.js, Express.js, and MongoDB.

Beginners can explore the source code, run the project locally, test APIs using Postman, and experiment with different files to understand how backend applications work.

The goal is to make backend development easier to understand through simple code and practical examples.

**Happy Learning!**

**Created by:** Parth Sharma

**GitHub:** [@sharmaparth2502](https://github.com/sharmaparth2502)