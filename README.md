# Role-Based Cab Booking System

A full-stack employee cab booking management application with role-based access control. This system allows employees to book cabs, drivers to manage rides, HR to manage bookings, and IT/Admin to manage the entire system.

## 📋 Project Overview

This is an enterprise-level cab booking and management platform designed for organizations to manage employee transportation efficiently. The application features:
- **Role-Based Access Control (RBAC)** - Different users (Employee/HR/Driver/Admin/IT) have different permissions
- **Real-time Cab Booking** - Employees can book cabs with pickup and drop-off locations
- **Driver Management** - Admins can add and manage drivers
- **Booking Status Tracking** - Track booking status from pending to completed
- **Dashboard Views** - Each role has a customized dashboard
- **Cab Type Management** - Support for different cab types (Economy, Premium, etc.)

## 🏗️ Project Structure

```
rollbasedlogin/
├── backend/                           # Spring Boot REST API
│   ├── src/main/java/com/example/rollbasedlogin/
│   │   ├── RollbasedloginApplication.java    # Main application entry point
│   │   ├── config/                          # Configuration classes (CORS, Security)
│   │   ├── controller/                      # REST API controllers
│   │   ├── model/                           # Entity classes (JPA models)
│   │   ├── repository/                      # Spring Data JPA repositories
│   │   ├── service/                         # Business logic services
│   │   └── util/                            # Utility classes
│   ├── src/main/resources/
│   │   └── application.properties           # Application configuration
│   ├── pom.xml                              # Maven dependencies
│   └── target/                              # Compiled JAR and classes
│
├── frontend/                          # React + Vite frontend application
│   ├── src/
│   │   ├── components/                      # React components
│   │   │   ├── Login.jsx                    # Login page
│   │   │   ├── Register.jsx                 # Registration page
│   │   │   ├── AdminDashboard.jsx           # Admin dashboard
│   │   │   ├── DriverDashBoard.jsx          # Driver dashboard
│   │   │   ├── HrDashBoard.jsx              # HR dashboard
│   │   │   ├── ItDashboard.jsx              # IT dashboard
│   │   │   ├── admin/                       # Admin-specific components
│   │   │   ├── driver/                      # Driver-specific components
│   │   │   └── hr/                          # HR-specific components
│   │   ├── App.jsx                          # Main React app component
│   │   ├── index.jsx                        # React entry point
│   │   └── App.css                          # Global styles
│   ├── package.json                         # NPM dependencies
│   ├── vite.config.js                       # Vite configuration
│   └── index.html                           # HTML template
│
└── README.md                          # This file
```

## 🛠️ Tech Stack

### Backend
- **Framework**: Spring Boot 3.4.7
- **Language**: Java 21
- **Database**: MySQL 8.0
- **ORM**: Hibernate/JPA
- **Build Tool**: Maven
- **API**: RESTful API
- **Security**: Spring Security
- **CORS**: Enabled for frontend integration

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: CSS
- **HTTP Client**: Axios (typically used)
- **State Management**: React Hooks

### Database
- **DBMS**: MySQL 8.0.43
- **Connection Pool**: HikariCP
- **Tables**:
  - `users` - User accounts with roles
  - `booking` - Cab booking records
  - `driver` - Driver information
  - Other supporting tables

## 📦 Key Features

### User Roles & Permissions
1. **Employee** - Can book cabs, view booking history
2. **HR** - Can manage all bookings, track employee rides
3. **Driver** - Can view assigned rides, update status
4. **Admin** - Can manage drivers, view all data
5. **IT** - System administration and maintenance

### Core Functionality
- User Registration & Login with role selection
- Cab Booking with:
  - Pickup location
  - Drop-off location
  - Preferred cab type
  - Booking date and time
- Booking Status Tracking:
  - Pending
  - Accepted
  - In Progress
  - Completed
  - Cancelled
- Driver Management:
  - Add new drivers
  - Update driver availability
  - Assign cab types
- Dashboard Analytics:
  - Booking statistics
  - Driver performance
  - Usage reports



## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Bookings
- `GET /api/bookings` - Get all bookings (with role-based filtering)
- `POST /api/bookings` - Create new booking
- `GET /api/bookings/{id}` - Get booking details
- `PUT /api/bookings/{id}` - Update booking status
- `DELETE /api/bookings/{id}` - Cancel booking

### Drivers
- `GET /api/drivers` - Get all drivers
- `POST /api/drivers` - Add new driver
- `GET /api/drivers/{id}` - Get driver details
- `PUT /api/drivers/{id}` - Update driver info
- `DELETE /api/drivers/{id}` - Remove driver

### Users
- `GET /api/users/profile` - Get current user profile
- `PUT /api/users/profile` - Update profile
- `GET /api/users` - Get all users (Admin only)

## 🔐 Security Features

- Spring Security for authentication & authorization
- Role-based access control (RBAC)
- CORS configuration for frontend integration
- Password encryption
- Generated security passwords for development
- JWT support (can be implemented)
