# CarRent Backend – Car Rental Management System

**Project:** CarRent – Car Rental Management System  
**Developer:** Sebeza Mutware Brian  
**Student ID:** 24753  
**Institution:** Adventist University of Central Africa (AUCA)  
**Course:** Web Technology

---

## 1. Project Overview

CarRent Backend is the server-side component of the CarRent Car Rental Management System.

It provides REST API services that support the customer-facing and administrative applications. The backend handles application logic, authentication, data processing, rental operations, payment records, and communication with the PostgreSQL database.

The application is developed using Java and Spring Boot.

## 2. Technologies Used

| Component | Technology |
|---|---|
| Programming language | Java |
| Backend framework | Spring Boot |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Build tool | Maven |
| API communication | REST / JSON |
| Authentication security | Password hashing |
| Database connectivity | PostgreSQL JDBC Driver |

## 3. Main Features

The backend provides services for:

- Customer registration and management.
- Customer authentication.
- Administrator account initialization.
- Secure password hashing.
- Vehicle and fleet management.
- Rental and booking management.
- Payment record management.
- Vehicle availability information.
- PostgreSQL database integration.
- Persistent data storage using Spring Data JPA and Hibernate.

## 4. Project Structure

```text
car-rent-backend/
├── .mvn/
│   └── wrapper/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── .../
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## 5. Requirements

Before running the application, ensure you have:

- Java Development Kit (JDK).
- PostgreSQL.
- Git.
- A terminal or command-line interface.

## 6. Database Configuration

CarRent Backend uses PostgreSQL as its relational database.

Create the database:

```sql
CREATE DATABASE car_rental_db;
```

The database schema includes tables for:

- Admins
- Customers
- Cars
- Rentals
- Payments
- Addresses
- Branches
- Categories
- Car categories
- Maintenance

For a fresh database, use the `database_setup.sql` file in the main CarRent repository:

https://github.com/sebeza-br/carrent-car-rental-system

Do not execute the setup script against an existing database without checking its contents first.

## 7. Environment Configuration

The backend uses environment variables to configure database access.

Set the database connection details:

```bash
export DB_URL='jdbc:postgresql://localhost:5432/car_rental_db'
export DB_USERNAME='postgres'
export DB_PASSWORD='your_postgresql_password'
```

Replace the example password with your actual PostgreSQL password.

### Administrator Configuration

To initialize the first administrator account, configure:

```bash
export ADMIN_EMAIL='your_admin_email'
export ADMIN_NAME='Administrator Name'
export ADMIN_PASSWORD='your_admin_password'
```

The application uses these variables to create the initial administrator account if it does not already exist.

Administrator passwords are hashed before being stored in the database.

**Security note:** Never commit actual passwords, access tokens, or other sensitive credentials to GitHub.

## 8. Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/sebeza-br22/car-rent-backend.git
```

### Step 2: Enter the project directory

```bash
cd car-rent-backend
```

### Step 3: Configure environment variables

Set the database and administrator environment variables as described above.

### Step 4: Run the application

On macOS or Linux:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend runs on:

`http://localhost:8080`

The API base URL is:

`http://localhost:8080/api`

## 9. Testing

Run the backend tests using:

```bash
./mvnw test
```

To build the application:

```bash
./mvnw clean package
```

A successful test or build confirms that the relevant compilation and configured tests pass. It does not independently verify every API endpoint or feature.

## 10. Database and Application Notes

- PostgreSQL must be running before starting the backend.
- Database credentials should be provided through environment variables.
- Administrator initialization requires the appropriate environment variables.
- The database setup script is intended for a fresh database.
- The backend communicates with frontend applications through REST API requests.
- Payment records are supported, but the customer application's mobile-money payment process is simulated and does not perform real MTN or Airtel transactions.

## 11. Author Information

**Developer:** Sebeza Mutware Brian  
**Student ID:** 24753  
**Institution:** Adventist University of Central Africa (AUCA)  
**Course:** Web Technology  
**Project:** CarRent – Car Rental Management System

---

*CarRent Backend – Supporting the Car Rental Management System.*