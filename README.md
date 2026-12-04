# MARRIAGE HALL BOOKING MANAGEMENT SYSTEM

## 1. Project Overview

The Marriage Hall Booking Management System is a web-based application developed using Java, Spring Boot and MySQL. It helps manage marriage hall reservations efficiently through a simple and user-friendly interface.

The system allows users to add, view, edit, cancel and delete marriage hall bookings.

## 2. Project Features

- Add new marriage hall bookings.
- View all booking records.
- Edit existing booking details.
- Cancel bookings with confirmation.
- Permanently delete bookings with confirmation.
- Five predefined marriage halls with fixed rent and capacity.
- Automatically assign hall rent and capacity.
- Validate event dates.
- Prevent duplicate bookings for the same hall and date.
- Generate booking reports.
- Filter bookings by date range, capacity and status.

## 3. Technologies Used

**Frontend**
- HTML
- CSS
- JavaScript
- Bootstrap

**Backend**
- Java
- Spring Boot 3.4.2
- Spring Data JPA
- Hibernate

**Database**
- MySQL 8.x

**Development Tools**
- Eclipse IDE
- Maven
- MySQL Workbench
- Git and GitHub

## 4. System Requirements

1. JDK 17 or later
2. Eclipse IDE with Spring Tools or Maven support
3. MySQL Server 8.x
4. Internet connection for Maven dependencies and Bootstrap CDN

## 5. Sample Marriage Halls and Prices

| Hall Name | Capacity | Rent |
|---|---:|---:|
| Royal Palace Convention Hall | 500 | ₹85,000 |
| Grand Lotus Wedding Hall | 350 | ₹65,000 |
| Maharaja Banquet Hall | 250 | ₹50,000 |
| Green Garden Function Hall | 180 | ₹35,000 |
| Sree Lakshmi Kalyana Mantapa | 120 | ₹25,000 |

## 6. Booking Validation Rules

- Event date must be in the future.
- Hall capacity must be above 50.
- Rent and capacity are assigned automatically by the backend.
- The same hall cannot be booked twice for the same date.
- A cancelled booking does not prevent a new booking for that date.
- Cancellation preserves the booking record.
- Permanent deletion removes the booking record.

## 7. Database Configuration

Database Name: `marriage_hall_db`

Database: MySQL 8.x

Configuration file:

`src/main/resources/application.properties`

Update the following properties with your MySQL credentials:

```properties
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

Hibernate automatically creates or updates the database table using:

`spring.jpa.hibernate.ddl-auto=update`

A manual database schema is also included at:

`src/main/resources/schema.sql`

## 8. How to Import and Run in Eclipse

1. Extract the MarriageHallBookingManagement ZIP file.
2. Open Eclipse IDE.
3. Select File → Import.
4. Select Maven → Existing Maven Projects.
5. Browse to the extracted project folder.
6. Select `pom.xml` and click Finish.
7. Wait for Maven dependencies to download.
8. Open `application.properties`.
9. Configure your MySQL username and password.
10. Start MySQL Server.
11. Right-click `MarriageHallBookingApplication.java`.
12. Select Run As → Java Application.
13. Open your browser and visit:

`http://localhost:8080`

## 9. Application Pages

**Home Page**

Displays the VIVAHA logo and wedding hall illustration.

**Booking Management Dashboard**

Provides booking creation, viewing, editing, cancellation and deletion features.

Home Page: http://localhost:8080/

Booking Dashboard: http://localhost:8080/booking.html

## 10. REST API Endpoints

The Marriage Hall Booking Management System provides RESTful APIs for managing marriage hall bookings.

**Base URL:**

`https://marriage-hall-booking-production.up.railway.app/api/v1/hall-bookings`

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/hall-bookings` | Create a new booking |
| GET | `/api/v1/hall-bookings` | Retrieve all bookings |
| GET | `/api/v1/hall-bookings/{id}` | Retrieve booking by ID |
| PUT | `/api/v1/hall-bookings/{id}` | Update booking details |
| DELETE | `/api/v1/hall-bookings/{id}` | Permanently delete a booking |
| GET | `/api/v1/hall-bookings/reports/dates` | Generate date range report |
| GET | `/api/v1/hall-bookings/reports/capacity` | Filter bookings by minimum capacity |
| GET | `/api/v1/hall-bookings/reports/status` | Filter bookings by status |
| GET | `/api/v1/hall-bookings/halls` | Retrieve available marriage halls |

### API Request Examples

**1. Create Booking**

`POST /api/v1/hall-bookings`

**2. View All Bookings**

`GET /api/v1/hall-bookings`

**3. Get Booking by ID**

`GET /api/v1/hall-bookings/1`

**4. Update Booking**

`PUT /api/v1/hall-bookings/1`

**5. Delete Booking**

`DELETE /api/v1/hall-bookings/1`

**6. Filter by Date Range**

`GET /api/v1/hall-bookings/reports/dates?start=2027-01-01&end=2027-12-31`

**7. Filter by Capacity**

`GET /api/v1/hall-bookings/reports/capacity?minCapacity=100`

**8. Filter by Status**

`GET /api/v1/hall-bookings/reports/status?status=CANCELLED`

**9. View Available Halls**

`GET /api/v1/hall-bookings/halls`

### API Response Information

- POST returns HTTP 201 Created.
- DELETE returns HTTP 204 No Content.
- GET returns booking or hall information.
- PUT returns the updated booking information.

The APIs use JSON for booking request and response data. Booking creation and update requests use validation through Jakarta Bean Validation.

## 11. Live Demo

The project is deployed on Railway.

**Live Application:**

https://marriage-hall-booking-production.up.railway.app/

### Home Page
![Home Page](https://raw.githubusercontent.com/prashantbadavagol/MARRIAGE-BOOKING/master/screenshots/home-page.png)

### Booking Management Dashboard
![Booking Dashboard](https://raw.githubusercontent.com/prashantbadavagol/MARRIAGE-BOOKING/master/screenshots/booking-dashboard.png)

### Booking Records
![Booking Records](https://raw.githubusercontent.com/prashantbadavagol/MARRIAGE-BOOKING/master/screenshots/booking-records.png)

### Booking Reports
![Booking Reports](https://raw.githubusercontent.com/prashantbadavagol/MARRIAGE-BOOKING/master/screenshots/booking-reports.png)

## 13. Project Limitations

- This is a local mini-project demonstration with a Railway deployment.
- User authentication is not included.
- Real payment processing is not included.
- Sample hall names and prices are demonstration values.

## 14. Author Details

**Name:** Prashant Badavagol

**College:** Alva's Institute of Engineering and Technology

**Department:** Computer Science and Engineering

**Project Title:** Marriage Hall Booking Management System
