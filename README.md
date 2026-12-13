# Library Management System (CLI)

A console-based library management system built with Java 21, JDBC, and MySQL.

I built this to practice structuring a backend application from scratch without frameworks like Spring Boot or Hibernate—using raw SQL, a DAO layer for database queries, and a service layer to keep business logic separate from the console UI.

## What It Does
* **Books:** Add books, list the full catalog, search by title or author, and track availability (`Available` / `Issued`).
* **Users:** Register users (name and email), view user details, and verify a user exists before issuing a book.
* **Loans:** Issue and return books, block double-issuing an already loaned book, and log issue/return timestamps.

## Tech Stack
* Java 21
* MySQL 8
* JDBC (raw SQL, no ORM)
* Maven
* Docker (optional, for running MySQL locally)

## Project Structure
All source code lives under `src/main/java/org/example/`:

| Package / File | Responsibility |
| :--- | :--- |
| `db/DBConnection.java` | Manages the JDBC connection to MySQL |
| `model/` | Data classes (`Book`, `User`, `LoanRecord`) |
| `dao/` | Raw SQL queries (`BookDAO`, `UserDAO`, `LoanDAO`) |
| `service/LibraryService.java` | Business logic, validation, and issue/return rules |
| `Main.java` | Console menu and user input handling |

## Getting Started

### 1. Start MySQL
Use a local MySQL installation or spin up a Docker container:

```bash
docker run --name library-mysql \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -p 3306:3306 -d mysql:latest
```

### 2. Set Up the Database
Run this SQL in MySQL Workbench, DBeaver, or the MySQL CLI:

```sql
CREATE DATABASE library_db;
USE library_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150),
    author VARCHAR(100),
    year INT,
    is_issued BOOLEAN DEFAULT FALSE
);

CREATE TABLE loans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    book_id INT,
    issued_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    returned_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (book_id) REFERENCES books(id)
);
```

### 3. Configure Database Credentials
Update the connection details in `src/main/java/org/example/db/DBConnection.java`:

```java
private static final String URL =
    "jdbc:mysql://localhost:3306/library_db?useSSL=false&allowPublicKeyRetrieval=true";
private static final String USER = "root";
private static final String PASSWORD = "your_password";
```

### 4. Run the App
Open the project in IntelliJ IDEA, let Maven load the dependencies, and run `Main.java`.

```text
=== Library Management System ===
1. Add Book
2. Add User
3. View All Books
4. Search Books
5. Issue Book
6. Return Book
7. View Active Loans
8. Exit
```

## Things I Want to Improve Next
* Add due dates and overdue fine calculations.
* Add a UI and deploy a complete application


## License
MIT
