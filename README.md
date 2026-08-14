# book-management

# Book Management API

A simple RESTful Book Management API built using Spring Boot, Spring Data JPA, MySQL, and Maven. This project follows a basic layered architecture:

**Controller → Service → Repository → Database**

## Technologies Used

* Java 17
* Spring Boot
* Spring Web
* Spring Data JPA
* MySQL
* Maven
* IntelliJ IDEA
* Postman
* Git & GitHub

## Project Structure

```text
src
└── main
    └── java
        └── com.example.bookmanagement
            ├── controller
            │   └── BookController.java
            ├── service
            │   └── BookService.java
            ├── repository
            │   └── BookRepository.java
            ├── entity
            │   └── Book.java
            └── BookManagementApplication.java
```

## Book Entity

The `Book` entity contains the following fields:

| Field    | Type   |
| -------- | ------ |
| id       | Long   |
| title    | String |
| author   | String |
| price    | Double |
| category | String |

## REST API Endpoints

### 1. Create a Book

**POST** `/books`

Request Body:

```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "price": 450.00,
  "category": "Programming"
}
```

### 2. Get All Books

**GET** `/books`

Returns all books stored in the database.

### 3. Get Book By ID

**GET** `/books/{id}`

Example:

```text
GET /books/1
```

Returns the book with the specified ID.

### 4. Delete a Book

**DELETE** `/books/{id}`

Example:

```text
DELETE /books/1
```

Deletes the book with the specified ID.

## Database Configuration

This project uses MySQL as the database.

Create a database before running the application:

```sql
CREATE DATABASE book_management;
```

Update the database configuration in:

```text
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/book_management
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080
```

Replace `YOUR_PASSWORD` with your MySQL password.

## How to Run the Project

1. Clone the repository.
2. Open the project in IntelliJ IDEA.
3. Make sure Java 17 is configured.
4. Make sure MySQL is running.
5. Create the `book_management` database.
6. Update the MySQL username and password in `application.properties`.
7. Allow Maven to download the required dependencies.
8. Run `BookManagementApplication.java`.
9. The application will start on:

```text
http://localhost:8080
```

## Testing With Postman

The APIs were tested using Postman for both successful and unsuccessful scenarios.

### Successful Scenarios

* Create a book with valid details.
* Retrieve all books.
* Retrieve an existing book by ID.
* Delete an existing book.

### Unsuccessful Scenarios

* Get a book using an invalid/non-existing ID.
* Delete a book using an invalid/non-existing ID.
* Send invalid or incomplete book details.

## IntelliJ IDEA Learning

During this project, the following IntelliJ IDEA features were practiced:

* Creating and opening Spring Boot projects.
* Understanding project structure.
* Creating packages, classes, interfaces, and methods.
* Running and stopping Spring Boot applications.
* Managing Maven dependencies.
* Using Run and Debug options.
* Setting and using breakpoints.
* Basic Git and GitHub integration.
* Using common IntelliJ IDEA shortcuts.

## Git & GitHub

The project was managed using Git and pushed to GitHub.

Example meaningful commits:

```text
Initial Spring Boot project setup
Added Book entity and repository
Implemented Book service
Implemented Book REST controller
Added MySQL database configuration
Tested Book Management APIs
Updated README documentation
```

## API Summary

| Method | Endpoint      | Description       |
| ------ | ------------- | ----------------- |
| POST   | `/books`      | Create a new book |
| GET    | `/books`      | Get all books     |
| GET    | `/books/{id}` | Get book by ID    |
| DELETE | `/books/{id}` | Delete a book     |

## Learning Outcome

This project provides practical experience with Spring Boot REST API development, layered architecture, Spring Data JPA, MySQL database integration, Maven dependency management, Postman API testing, IntelliJ IDEA debugging, and Git/GitHub workflow.
