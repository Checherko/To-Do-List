# Task Management REST API

A RESTful API for managing tasks with JWT authentication, built with Flask and PostgreSQL.

## Features

- User registration and authentication with JWT
- CRUD operations for tasks
- Filter tasks by status
- Secure password hashing
- Database migrations with Flask-Migrate
- Environment variable configuration

## Prerequisites

- Python 3.8+
- PostgreSQL
- pip (Python package manager)

## Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd task-management-api
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On Unix or MacOS:
   source venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   - Copy `.env.example` to `.env`
   - Update the database connection string in `.env` with your PostgreSQL credentials
   - Set a strong `SECRET_KEY` and `JWT_SECRET_KEY`

5. Initialize the database:
   ```bash
   flask db upgrade
   ```

## Running the Application

```bash
flask run
```

The API will be available at `http://localhost:5000`

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register a new user
  ```json
  {
    "username": "user1",
    "email": "user1@example.com",
    "password": "securepassword123"
  }
  ```

- `POST /api/auth/login` - Login and get JWT token
  ```json
  {
    "username": "user1",
    "password": "securepassword123"
  }
  ```

### Tasks

- `GET /api/tasks` - Get all tasks (supports `?status=` filter)
- `GET /api/tasks/<task_id>` - Get a specific task
- `POST /api/tasks` - Create a new task
  ```json
  {
    "title": "Complete project",
    "description": "Finish the task management API",
    "status": "in_progress",
    "due_date": "2023-12-31T23:59:59"
  }
  ```
- `PUT /api/tasks/<task_id>` - Update a task
- `DELETE /api/tasks/<task_id>` - Delete a task

## Authentication

All task endpoints require JWT authentication. Include the JWT token in the `Authorization` header:

```
Authorization: Bearer <your-jwt-token>
```

## Database Migrations

To create a new migration:
```bash
flask db migrate -m "Your migration message"
```

To apply migrations:
```bash
flask db upgrade
```

## Testing

To run tests (you'll need to create test files):
```bash
python -m pytest
```

## Environment Variables

- `FLASK_APP` - Application entry point (run.py)
- `FLASK_ENV` - Environment (development/production)
- `SECRET_KEY` - Secret key for Flask
- `DATABASE_URL` - Database connection string
- `JWT_SECRET_KEY` - Secret key for JWT

## License

This project is licensed under the MIT License.
