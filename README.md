# Meridian Transit — Online Ticket Booking System

A complete, production-structured **Java 17, Spring Boot, Spring MVC, Spring Security, JDBC, MySQL 8, and Thymeleaf** web application for intercity bus and train ticket reservations.

---

## 1. Demonstration Accounts

The database script and `DatabaseInitializer.java` configure two BCrypt-protected accounts on startup:

| Role | Email | Password | Access |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@ticketbooking.com` | `Admin@123` | `/admin/dashboard` — Manage Users, Buses, Trains, Routes, Schedules, Seats, Bookings, Payments |
| **Normal User** | `user@ticketbooking.com` | `User@123` | Search Tickets, Select Seats, Checkout, Download PDF Ticket, My Bookings, Cancel Bookings |

---

## 2. Java & OOP Concepts Implemented

| Concept | Implementation Location | Details |
| :--- | :--- | :--- |
| **Inheritance** | `model/Ticket.java`, `BusTicket.java`, `TrainTicket.java` | Abstract parent class `Ticket` extended by `BusTicket` and `TrainTicket`. |
| **Polymorphism** | `BusTicket.calculateFare()`, `TrainTicket.calculateFare()`, `TicketService.buildPolymorphicTicket()` | `Ticket` parent reference invokes overridden `calculateFare(int seatCount)` at runtime with mode-specific surcharges. |
| **Encapsulation** | All classes in `com.ticketbooking.model.*` | Private fields accessed strictly via getters/setters and validated inputs. |
| **Abstraction & Interfaces** | `service/payment/Payment.java`, `UpiPayment.java`, `CardPayment.java`, `CounterPayment.java` | `Payment` interface defines `processPayment(double, String)` implemented by three demonstration payment processors. |
| **Custom Exception Handling** | `exception/SeatNotAvailableException.java`, `BookingNotFoundException.java`, `InvalidUserException.java`, `PaymentFailedException.java`, `GlobalExceptionHandler.java` | Meaningful domain exceptions with `try-catch-finally` JDBC rollback handling. |
| **Collections & Generics** | `BookingService.java`, `SeatDAO.java`, `Booking.java` | `ArrayList<Passenger>`, `HashMap<String, Seat>`, `HashSet<String>` (duplicate seat prevention), `List<Schedule>`, `Map<String, List<Booking>>`. |
| **Multithreading & Synchronization** | `BookingService.confirmBooking()`, `BookingService.simulateConcurrentSeatBooking()`, `SeatDAO.lockAndBookSeat()` | `synchronized` per-schedule monitor + `ExecutorService` concurrency race + JDBC transaction (`setAutoCommit(false)` / `commit()` / `rollback()`) + SQL `SELECT ... FOR UPDATE` + conditional `UPDATE`. |
| **Pure JDBC & MySQL 8** | `dao/*.java` (`UserDAO`, `TicketDAO`, `BusDAO`, `TrainDAO`, `RouteDAO`, `SeatDAO`, `BookingDAO`, `PaymentDAO`) | Parameterized `PreparedStatement`, `Connection`, `ResultSet`, `Statement.RETURN_GENERATED_KEYS`, and batch inserts. Zero JPA/Hibernate. |
| **PDF Generation** | `service/PdfTicketService.java` | Generates downloadable electronic boarding pass PDFs via OpenPDF (`com.github.librepdf:openpdf`). |

---

## 3. Windows Step-by-Step Installation & Setup Guide

### Step 1: Install JDK 17 (or later)
1. Download **Eclipse Temurin JDK 17** (`.msi` installer for Windows x64) from `https://adoptium.net/`.
2. Run the installer and enable **Set JAVA_HOME variable** and **Add to PATH**.
3. Open **Command Prompt** (`cmd`) and verify:
   ```cmd
   java -version
   ```
   Expected output: `openjdk version "17.x.x"`.

### Step 2: Install MySQL 8
1. Download **MySQL Installer for Windows** from `https://dev.mysql.com/downloads/installer/`.
2. Choose **Developer Default** or **Server Only** (includes MySQL Server 8.0 and MySQL Workbench).
3. During configuration, set the `root` password (for example, `root`) and keep the default port `3306`.
4. Ensure the Windows service `MySQL80` is running.

### Step 3: Install Apache Maven
1. Download the **Binary zip archive** (`apache-maven-3.9.x-bin.zip`) from `https://maven.apache.org/download.cgi`.
2. Extract it to `C:\Program Files\Apache\maven`.
3. Add `C:\Program Files\Apache\maven\bin` to your Windows **System Environment Variables -> Path**.
4. Open a **new** Command Prompt and verify:
   ```cmd
   mvn -version
   ```

### Step 4: Install IntelliJ IDEA or VS Code
- **IntelliJ IDEA Community Edition**: Download from `https://www.jetbrains.com/idea/download/`, open the project folder, and let Maven sync dependencies automatically.
- **VS Code**: Install the **Extension Pack for Java** and **Spring Boot Extension Pack**, then open the project folder.

### Step 5: Create Database & Import SQL Script
1. Open **MySQL Command Line Client** (or **MySQL Workbench**) and sign in as `root`.
2. Run the provided schema and sample data script:
   ```sql
   SOURCE C:/path/to/project/database/online_ticket_booking.sql;
   ```
   *(Or open `database/online_ticket_booking.sql` in MySQL Workbench and click the Lightning Bolt Execute button.)*
3. Verify the 9 tables exist:
   ```sql
   USE online_ticket_booking;
   SHOW TABLES;
   ```

### Step 6: Configure `application.properties`
Open `src/main/resources/application.properties` and verify your MySQL password:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/online_ticket_booking?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_ROOT_PASSWORD
```
*(Or set the environment variable `MYSQL_PASSWORD=YOUR_MYSQL_ROOT_PASSWORD` before starting the app.)*

### Step 7: Run the Spring Boot Application
In Command Prompt inside the project root directory:
```cmd
mvn clean spring-boot:run
```
Wait until you see:
`Started TicketBookingApplication in ... seconds`

### Step 8: Open in Browser & Test
1. Visit `http://localhost:8080/`
2. Search for **Mumbai** to **Pune** on **tomorrow's date** (auto-selected on the homepage).
3. Sign in as a passenger (`user@ticketbooking.com` / `User@123`) to select seats, complete demonstration payment, print/download PDF boarding pass, or cancel bookings under **My Bookings**.
4. Sign in as administrator (`admin@ticketbooking.com` / `Admin@123`) to access `/admin/dashboard` for fleet, route, schedule, seat, booking, and payment management.

### Step 9: Run Automated JUnit & Concurrency Tests
```cmd
mvn test
```

---

## 4. Solutions to Common Windows Errors

1. **`Access denied for user 'root'@'localhost'`**
   - Update `spring.datasource.password` in `src/main/resources/application.properties` to match the MySQL `root` password you chose during MySQL installation.
2. **`Public Key Retrieval is not allowed`**
   - Ensure `allowPublicKeyRetrieval=true&useSSL=false` is present in `spring.datasource.url` (already configured in `application.properties`).
3. **`Web server failed to start. Port 8080 was already in use.`**
   - Change `server.port=8081` in `src/main/resources/application.properties` or stop the conflicting process using `netstat -ano | findstr :8080`.
4. **`mvn is not recognized as an internal or external command`**
   - Re-check that `C:\Program Files\Apache\maven\bin` is in System `Path` and reopen Command Prompt.
5. **`Communications link failure`**
   - Open Windows **Services** (`services.msc`), locate `MySQL80`, and click **Start**.
