# Online Ticket Booking System

## Project Overview

The Online Ticket Booking System is a Java-based web application developed as part of my academic coursework. The project provides a convenient platform for users to search and book bus and train tickets online.

Users can register, log in, search for available journeys, select seats, book tickets, and manage their reservations. The system also includes an administrator dashboard to manage users, vehicles, routes, schedules, and bookings.

The application uses Java for backend development, JDBC for database connectivity, and MySQL for storing and managing application data.

## Objectives

- Develop a functional and user-friendly online ticket booking application.
- Implement Java Object-Oriented Programming concepts.
- Understand JDBC connectivity with MySQL.
- Provide an easy-to-use ticket search and booking system.
- Implement secure user registration and login.
- Prevent duplicate seat reservations.
- Apply Collections, Generics, Exception Handling, Multithreading, and Synchronization.
- Develop practical problem-solving and software development skills.

## Features

- User Registration and Login
- Secure Authentication
- Bus and Train Ticket Search
- Search by Source, Destination, and Journey Date
- Interactive Seat Selection
- Passenger Details Management
- Online Booking Management
- Simulated Payment System
- Booking Confirmation
- Digital Ticket Generation
- Download and Print Tickets
- View Booking History
- Ticket Cancellation
- Admin Dashboard
- Manage Buses and Trains
- Manage Routes and Schedules
- Manage Users and Bookings
- Database Storage Using MySQL
- Prevention of Duplicate Seat Booking
- Responsive and Professional User Interface

## Technologies Used

**Programming Language**
- Java 17+

**Backend Framework**
- Spring Boot
- Spring MVC

**Frontend**
- HTML5
- CSS3
- Thymeleaf
- Bootstrap 5

**Database**
- MySQL 8

**Database Connectivity**
- JDBC
- JdbcTemplate
- PreparedStatement

**Build Tool**
- Maven

**Development Tools**
- IntelliJ IDEA / Visual Studio Code
- MySQL Workbench
- Git and GitHub

## Java Concepts Implemented

- **Inheritance:** BusTicket and TrainTicket inherit common properties from the Ticket class.
- **Polymorphism:** Method overriding is used to calculate different fares for bus and train tickets.
- **Encapsulation:** Private variables and getters/setters are used to protect data.
- **Abstraction:** Interfaces are used to define common payment operations.
- **Exception Handling:** Custom exceptions handle booking and payment errors.
- **Collections:** ArrayList, HashMap, HashSet, and List are used to manage application data.
- **Generics:** Used for type-safe data management.
- **Multithreading:** Supports concurrent booking operations.
- **Synchronization:** Prevents two users from booking the same seat simultaneously.
- **JDBC:** Connects Java application logic with the MySQL database.

## Project Structure

```text
Online-Ticket-Booking-System/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/ticketbooking/
│       │       ├── TicketBookingApplication.java
│       │       │
│       │       ├── controller/
│       │       ├── service/
│       │       ├── dao/
│       │       ├── model/
│       │       ├── exception/
│       │       ├── config/
│       │       └── util/
│       │
│       └── resources/
│           ├── templates/
│           ├── static/
│           │   ├── css/
│           │   └── images/
│           └── application.properties
│
├── database/
│   └── online_ticket_booking.sql
│
├── pom.xml
├── README.md
└── .gitignore
```

**Folder Description:**

- `controller/` – Handles incoming application requests.
- `service/` – Contains application business logic.
- `dao/` – Handles database operations using JDBC.
- `model/` – Contains Java model classes.
- `exception/` – Contains custom exception classes.
- `config/` – Contains application configuration.
- `util/` – Contains utility classes.
- `templates/` – Contains HTML Thymeleaf pages.
- `static/` – Contains CSS, images, and other static resources.
- `database/` – Contains the MySQL database script.

## Installation and Setup

### Prerequisites

Before running the project, install:

- Java JDK 17 or later.
- MySQL 8.
- Apache Maven.
- IntelliJ IDEA or Visual Studio Code.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project

Open the downloaded project folder in IntelliJ IDEA or Visual Studio Code.

### 3. Create the MySQL Database

Open MySQL Workbench and execute the SQL file:

```text
database/online_ticket_booking.sql
```

This will create the required database, tables, relationships, and sample records.

### 4. Configure Database Connection

Open:

```text
src/main/resources/application.properties
```

Configure your MySQL credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/online_ticket_booking
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

Use your actual MySQL username and password.

### 5. Install Dependencies

Open the terminal in the project directory and execute:

```bash
mvn clean install
```

### 6. Start the Application

Run the following command:

```bash
mvn spring-boot:run
```

Alternatively, run `TicketBookingApplication.java` from your IDE.

### 7. Open the Application

Open your browser and visit:

```text
http://localhost:8080
```

The application should now be running.

## How to Use

1. Start the Java Spring Boot application.
2. Open the website in your browser.
3. Register a new user account.
4. Log in using your registered credentials.
5. Select Bus or Train.
6. Enter your source, destination, and journey date.
7. Search for available tickets.
8. Select your preferred seats.
9. Enter passenger details.
10. Complete the demonstration payment process.
11. Confirm your booking.
12. View, download, or print your ticket.
13. Manage your bookings through the user dashboard.

Administrators can log in through the admin account to manage the booking system.

## Demo Login Credentials

**Administrator Account**

```text
Email: admin@ticketbooking.com
Password: Admin@123
```

**User Account**

```text
Email: user@ticketbooking.com
Password: User@123
```

Note: These credentials are for local project demonstration only. The corresponding accounts must be initialized in the database.

## Screenshots

Add screenshots of your completed application below.

### 1. Home Page

Add your homepage screenshot here.

### 2. User Login and Registration

Add your login and registration screenshots here.

### 3. Ticket Search Page

Add your ticket search screenshot here.

### 4. Seat Selection Page

Add your seat selection screenshot here.

### 5. Booking Confirmation

Add your booking confirmation screenshot here.

### 6. Admin Dashboard

Add your admin dashboard screenshot here.

## Author

**Parav Bansal**

## Acknowledgement

Developed as part of an academic Java project.

This project helped me understand and implement Java programming, Object-Oriented Programming, JDBC, MySQL database connectivity, Collections, Exception Handling, Multithreading, and Synchronization through a practical real-world application.

---

**Online Ticket Booking System**

*Built with Java, Spring Boot, JDBC, and MySQL.*
