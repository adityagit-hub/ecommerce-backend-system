# E-commerce Backend System

A RESTful E-commerce Backend System developed using Java, Spring Boot, Spring Data JPA, Hibernate, and PostgreSQL. The project focuses on backend development, relational database management, REST API design, and business logic implementation.

## Project Status

Under active development.

## Technology Stack

- Java 22
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Hibernate
- PostgreSQL
- Jakarta Validation
- Maven
- Postman
- Git and GitHub

## Current Features

### Category Management

- Create and update product categories
- Retrieve all categories
- Retrieve active categories
- Retrieve categories by ID
- Activate and deactivate categories
- Case-insensitive duplicate name checking
- Request validation
- Global exception handling
- Automatic creation and modification timestamps

## Planned Features

- [x] Project setup and database configuration
- [x] Category Management implementation
- [ ] Product and Inventory Management
- [ ] JWT Authentication and Authorization
- [ ] Shopping Cart Management
- [ ] Customer Address Management
- [ ] Order Management
- [ ] Simulated Payment Processing
- [ ] Unit Testing

## Project Architecture

The application follows a layered architecture:

Client → Controller → Service → Repository → PostgreSQL

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Implements business logic |
| Repository | Performs database operations |
| Entity | Represents database tables |
| DTO | Handles request and response data |
| Exception | Provides centralized exception handling |

## API Endpoints

### Category Management

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/categories | Create a category |
| GET | /api/categories | Retrieve all categories |
| GET | /api/categories/active | Retrieve active categories |
| GET | /api/categories/{id} | Retrieve a category by ID |
| PUT | /api/categories/{id} | Update a category |
| PATCH | /api/categories/{id}/status | Update category status |

## Getting Started

### Prerequisites

- Java Development Kit 22
- PostgreSQL
- Maven or Maven Wrapper
- Postman (optional)

### Database Setup

Create a PostgreSQL database named `ecommerce_db`.

### Environment Variables

Configure the following environment variables before starting the application:

- `DB_URL`: PostgreSQL JDBC connection URL
- `DB_USERNAME`: PostgreSQL username
- `DB_PASSWORD`: PostgreSQL password

Refer to `.env.example` for example values.

### Running the Application

Run `EcommerceApplication.java` from your IDE or use the Maven Wrapper:

Windows: `.\mvnw.cmd spring-boot:run`

Linux/macOS: `./mvnw spring-boot:run`

The application runs at `http://localhost:8080`.

## Learning Objectives

- RESTful API development
- Layered backend architecture
- Spring Data JPA and Hibernate
- Database relationships
- Transaction management
- DTO-based request and response handling
- Input validation and exception handling
- Authentication and authorization
- E-commerce business logic

## Author

Developed as a Java backend development portfolio project.