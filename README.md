# Movie Booking System

A full-stack web application featuring a **Backend (Spring Boot)** and **Frontend (React TypeScript + Vite)** for online movie ticket booking, supporting theater, screening room, showtime, seat reservation, and payment management.

---

## Tech Stack

### Backend
- **Java 17** / **Spring Boot 3.x**
- **Spring Data JPA & Hibernate**
- **Spring Security & JWT Authentication**
- **MySQL Database**
- **Maven**
- **Lombok & Jakarta Validation**

### Frontend
- **React 19** + **TypeScript**
- **Vite**
- **TailwindCSS**
- **React Router Dom v7**
- **Axios & Lucide React**

---

## Project Structure

```text
movie-booking-system/
├── backend/
│   └── movie-booking/             # Spring Boot backend source code
│       ├── src/
│       ├── database/schema.sql    # Database creation & schema script
│       └── pom.xml
├── frontend/
│   └── movie-booking-client/      # React TypeScript frontend source code
│       ├── src/
│       ├── package.json
│       └── vite.config.js
├── .gitignore
└── README.md
```

---

## Installation & Setup Guide

### 1. Prerequisites
Make sure you have the following installed on your machine:
- **Git**
- **JDK 17** or higher
- **Node.js** (version 18+ or 20+) & **npm**
- **MySQL Server** (version 8.x)

---

### 2. Clone Repository
Open your terminal/cmd and run the following commands:

```bash
git clone [https://github.com/20232512-eng/movie-booking-system.git](https://github.com/20232512-eng/movie-booking-system.git)
cd movie-booking-system
```

---

### 3. Database Configuration (MySQL)
1. Open MySQL Workbench or MySQL CLI and create the database:
   ```sql
   CREATE DATABASE movie_booking;
   ```
2. *(Optional)* You can import `backend/movie-booking/database/schema.sql` or let Hibernate automatically generate the tables (`ddl-auto=update`).
3. Check and update the database connection settings in `backend/movie-booking/src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/movie_booking
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```

---

### 4. Run Backend (Spring Boot)
Open a new terminal at the project root directory:

```bash
cd backend/movie-booking

# On Windows:
.\mvnw.cmd spring-boot:run

# Or on Linux/macOS:
./mvnw spring-boot:run
```

> **Backend API runs at:** http://localhost:8080

---

### 5. Run Frontend (React + Vite)
Open another terminal at the project root directory:

```bash
cd frontend/movie-booking-client

# Install dependencies:
npm install

# Run development server (Development mode):
npm run dev
```

> **Frontend runs at:** http://localhost:5173 (or the port shown in your terminal).

---

## Key Features
- **Authentication:** User registration and login with JWT (`USER` / `ADMIN` roles).
- **Movie Management:** Browse movie list, search movies, and full CRUD operations for Admin.
- **Theaters & Screening Rooms:** View theater listings, manage rooms, and configure seat maps.
- **Showtimes:** View showtimes by movie, room, or theater, and create new showtimes.
- **Seat Selection & Seat Lock:** Real-time seat locking to prevent duplicate booking conflicts.
- **Booking & Payment:** Create ticket booking transactions and manage user tickets.
