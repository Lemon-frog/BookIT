<div align="center">

# 📚 BookIT

### A Java desktop library management system

**BookIT** is a TESDA programming project for managing library operations, including books, member accounts, loans, reservations, fines, and QR-based attendance.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/UI-JavaFX-2f6f9f)
![Maven](https://img.shields.io/badge/build-Maven-c71a36?logo=apachemaven&logoColor=white)
![MySQL](https://img.shields.io/badge/database-MySQL-4479A1?logo=mysql&logoColor=white)

</div>

## ✨ Features

- 📖 Library book and copy management
- 👥 Member and administrator accounts
- 🔄 Loan, renewal, and reservation workflows
- 💸 Fine tracking and automated fine calculations
- 📷 QR-code scanning for library attendance
- 📊 Administrative dashboards and reports

## 🧰 Built with

- **Java 21** and **JavaFX** for the desktop application
- **Maven** for dependency and build management
- **MySQL** for persistent data
- **ZXing**, **BoofCV**, and webcam-capture libraries for QR scanning and camera support

## 🚀 Getting started

### Prerequisites

- JDK 21
- Maven
- A MySQL database configured for the application

### Configure the database

The application reads database settings from environment variables or a `.env` file in the project directory. For the default online mode, configure:

```dotenv
DB_MODE=ONLINE
DB_URL=jdbc:mysql://localhost:3306/bookit
DB_USER=your_mysql_user
DB_PASS=your_mysql_password
```

To use local database settings instead, set `DB_MODE=LOCAL` and provide `LOCAL_DB_URL`, `LOCAL_DB_USER`, and `LOCAL_DB_PASS`.

> Keep database credentials private. Do not commit real passwords or secrets to the repository.

### Run

From the repository root, start the JavaFX application with Maven:

```bash
mvn javafx:run
```

## 📁 Project structure

```text
src/main/java/       Java application source
src/main/resources/  Application resources
pom.xml              Maven build and dependency configuration
```

## 🎓 Project

Created as a TESDA programming project using Java. Contributions and suggestions are welcome.
