# Task Management System

A Spring Boot REST API for managing tasks and categories.

## Architecture

The project follows a layered architecture:

```
Controller → Service → Repository → Entity → Database
```

### Layers

- **Controller** - REST endpoints (`/api/tasks`, `/api/categories`)
- **Service** - Business logic, DTO/Entity conversion, validation
- **Repository** - Spring Data JPA interfaces for database access
- **Entity** - JPA entities mapped to database tables
- **DTO** - Data transfer objects for API requests/responses

## Tech Stack

- Java 8
- Spring Boot 2.7.18
- Spring Data JPA (Hibernate)
- Spring Validation (javax.validation)
- H2 Database (development)
- MySQL (production)
- Maven

## Project Structure

```
src/main/java/com/taskmanagement/
├── TaskManagementApplication.java   # Entry point
├── controller/
│   ├── TaskController.java          # /api/tasks endpoints
│   └── CategoryController.java      # /api/categories endpoints
├── dto/
│   ├── TaskDto.java                 # Task request/response DTO
│   └── CategoryDto.java             # Category request/response DTO
├── entity/
│   ├── Task.java                    # Task JPA entity
│   ├── TaskStatus.java              # TODO, IN_PROGRESS, DONE
│   ├── TaskPriority.java            # LOW, MEDIUM, HIGH
│   └── Category.java                # Category JPA entity
├── exception/
│   ├── ErrorResponse.java           # Standard error response
│   ├── GlobalExceptionHandler.java  # Global exception handler
│   └── ResourceNotFoundException.java # 404 exception
├── repository/
│   ├── TaskRepository.java          # Task data access
│   └── CategoryRepository.java      # Category data access
└── service/
    ├── TaskService.java             # Task business logic
    └── CategoryService.java         # Category business logic
```

## Getting Started

### Prerequisites

- Java 8 or higher
- Maven 3.6+

### Build and Run

```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run
```

The server starts on port **9090**.

- H2 Console: http://localhost:9090/h2-console
- JDBC URL: `jdbc:h2:mem:taskdb`

## API Endpoints

### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/{id}` | Get task by ID |
| GET | `/api/tasks/search?title=` | Search tasks by title |
| GET | `/api/tasks/by-category/{categoryId}` | Get tasks by category |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |
| POST | `/api/tasks/{taskId}/assign/{categoryId}` | Assign task to category |
| DELETE | `/api/tasks/{taskId}/remove-category` | Remove task from category |

### Categories

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/categories` | Get all categories |
| GET | `/api/categories/{id}` | Get category by ID |
| POST | `/api/categories` | Create a new category |
| PUT | `/api/categories/{id}` | Update a category |
| DELETE | `/api/categories/{id}` | Delete a category |
| GET | `/api/categories/{id}/tasks` | Get tasks by category |

## Example Requests

### Create a Task

```bash
curl -X POST http://localhost:9090/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Implement login page",
    "description": "Create the login page with email and password fields",
    "status": "TODO",
    "priority": "HIGH",
    "dueDate": "2025-12-31"
  }'
```

### Create a Category

```bash
curl -X POST http://localhost:9090/api/categories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Frontend",
    "code": "FE",
    "description": "Frontend development tasks"
  }'
```

### Assign Task to Category

```bash
curl -X POST http://localhost:9090/api/tasks/1/assign/1
```

## Validation Rules

- **Task title**: required, must be unique
- **Task status**: defaults to TODO
- **Task priority**: defaults to MEDIUM
- **Category name**: required, must be unique
- **Category code**: required, must be unique

## Database

- **Development**: H2 in-memory database (auto-configured)
- **Production**: Uncomment MySQL configuration in `application.yml`

### Switching to MySQL

Uncomment the MySQL section in `src/main/resources/application.yml` and update credentials. Create the database manually:

```sql
CREATE DATABASE task_db;
```
