# MediCare HMS — Hospital Management System

A full-stack, responsive **Hospital Management System** built with **Java 17**, **Jakarta Servlets & JSP**, **MySQL**, **JDBC (`PreparedStatement`)**, and **Bootstrap 5**, designed for **Apache Tomcat 10.1** using a clean **MVC + Service + DAO** architecture.

## Technology Stack

- **Language:** Java (JDK 17)
- **Web Layer:** Jakarta Servlet API 6.0, Jakarta Server Pages (JSP 3.1), JSTL 3.0
- **Database:** MySQL 8.0+
- **Connectivity:** JDBC with `PreparedStatement` and explicit transaction management
- **Application Server:** Apache Tomcat 10.1
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5.3, Bootstrap Icons
- **Build Tool:** Apache Maven 3.8+

## Project Structure

```
hospital-management-system/
├── pom.xml
├── README.md
├── sql/
│   └── hospital_management.sql
└── src/main/
    ├── resources/
    │   └── db.properties
    ├── java/com/hms/
    │   ├── model/         # POJOs (User, Patient, Doctor, Appointment, MedicalRecord, Bill, DashboardStats)
    │   ├── util/          # DBConnection, PasswordUtil (PBKDF2), ValidationUtil
    │   ├── dao/           # JDBC PreparedStatement & transactional DAOs
    │   ├── service/       # Business logic, validation, and role rules
    │   └── controller/    # Jakarta Servlets + AuthFilter (RBAC)
    └── webapp/
        ├── WEB-INF/web.xml
        ├── css/style.css
        ├── js/app.js
        └── jsp/           # Role-based dashboards & functional pages
```

## Database Setup

1. Ensure MySQL 8.0+ is running.
2. Import the schema and sample data:
   ```bash
   mysql -u root -p < sql/hospital_management.sql
   ```
3. Update `src/main/resources/db.properties` with your MySQL username and password:
   ```properties
   db.url=jdbc:mysql://localhost:3306/hospital_management?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
   db.username=root
   db.password=your_mysql_password
   ```

## Build & Run on Apache Tomcat 10.1

### Option 1: Maven WAR Deployment
1. Build the WAR file:
   ```bash
   mvn clean package
   ```
2. Copy `target/hospital-management-system.war` into `<TOMCAT_10_HOME>/webapps/`.
3. Start Tomcat:
   - Linux/macOS: `<TOMCAT_10_HOME>/bin/startup.sh`
   - Windows: `<TOMCAT_10_HOME>\bin\startup.bat`
4. Open in browser:
   `http://localhost:8080/hospital-management-system/`

### Option 2: IntelliJ IDEA / Eclipse
1. Import as an **Existing Maven Project**.
2. Configure **Apache Tomcat 10.1** as the application server.
3. Deploy the `hospital-management-system:war exploded` artifact and run.

## Test Login Credentials

| Role | Username | Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `Admin@123` |
| **Doctor (Cardiology)** | `dr.sharma` | `Doctor@123` |
| **Doctor (Pediatrics)** | `dr.menon` | `Doctor@123` |
| **Doctor (Orthopedics)** | `dr.reddy` | `Doctor@123` |
| **Receptionist** | `reception` | `Reception@123` |

## Key Security & Architecture Highlights

- **Password Security:** Passwords are salted and hashed with `PBKDF2WithHmacSHA256` (65,536 iterations) and verified in constant time via `MessageDigest.isEqual`.
- **SQL Injection Prevention:** Every query uses JDBC `PreparedStatement` with parameterized inputs.
- **Role-Based Access Control (RBAC):** `AuthFilter` enforces session authentication, prevents post-logout caching, and restricts routes by role (`ADMIN`, `DOCTOR`, `RECEPTIONIST`).
- **ACID Transactions:**
  - Creating/updating a doctor atomically writes to both `users` and `doctors`.
  - Booking an appointment locks matching `(doctor_id, appointment_date, time_slot)` rows with `FOR UPDATE` to prevent double-booking.
  - Saving a medical record atomically inserts into `medical_records` and marks the appointment `COMPLETED`.
