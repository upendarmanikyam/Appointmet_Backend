# Appointment Backend

## Overview
Backend service for an appointment scheduling system built using Spring Boot. It handles user authentication, role-based access, and appointment booking operations through REST APIs.

---

## Core Functionality
- User and provider registration and login
- JWT-based authentication for securing endpoints
- Role-based access control
- Appointment booking and slot management
- Request validation and centralized exception handling

---

## Architecture
The application follows a layered architecture:

Controller → handles incoming HTTP requests  
Service → contains business logic  
Repository → interacts with database using JPA  

---

## Tech Stack
- Java
- Spring Boot
- Hibernate (JPA)
- MySQL
- REST APIs
- JWT Authentication

---

## Database Design
- Users (authentication and roles)
- Providers (service providers)
- Slots (availability management)
- Appointments (booking records)

Relationships are managed using JPA mappings (OneToMany, ManyToOne).

---

## Sample API Endpoints
- POST /api/auth/login  
- POST /api/auth/register  
- GET /api/slots  
- POST /api/appointments  

---

## How to Run

### Prerequisites
- Java 17+
- Maven
- MySQL

### Steps

mvn clean install
mvn spring-boot:run


---

## Configuration
Update database details in:

application.properties


---

## Author
Upendar Manikyam
