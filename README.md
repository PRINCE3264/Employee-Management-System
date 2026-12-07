# 🚀 Employee Management System (EMS)

<p align="center">
  <strong>Full-Stack Employee & Workforce Management Application</strong><br/>
  <em>Employee Management | Attendance Tracking | Leave Automation | Secure Access Control</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-Frontend-DD0031?style=for-the-badge&logo=angular" />
  <img src="https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge&logo=dotnet" />
  <img src="https://img.shields.io/badge/Entity%20Framework-Core-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Authentication-JWT-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Database-SQL%20Server%20%7C%20PostgreSQL-blue?style=for-the-badge&logo=postgresql" />
</p>

## 📌 1. Project Overview

Employee Management System (EMS) is a full-stack web application developed to simplify and automate essential employee and HR management operations.

The platform provides centralized employee administration, department management, attendance tracking, leave management, and role-based access control through a modern and responsive user interface.

Built using Angular and ASP.NET Core Web API, the application follows a structured backend architecture with Entity Framework Core for database operations and JWT authentication for secure API access.

## 🚀 2. Key Features

### 🔐 Authentication & Authorization
- Secure user login and registration.
- JWT-based authentication.
- Role-Based Access Control (Admin & Employee).
- Protected API endpoints.
- Authorized access to application modules.

### 👥 Employee Management
- Create and register employee records.
- View employee information.
- Update employee details.
- Delete employee records.
- Manage employee information centrally.

### 🏢 Department Management
- Create and manage departments.
- View department information.
- Update department details.
- Organize employees by department.

### 🕒 Attendance Management
- Track employee attendance.
- Maintain attendance records.
- Monitor employee attendance information.
- View attendance history.

### 🏖️ Leave Management
- Submit employee leave requests.
- View leave application history.
- Approve or reject leave requests.
- Manage employee leave records.

### 📱 Responsive User Interface
- Modern Angular-based interface.
- Responsive dashboard and layouts.
- User-friendly navigation.
- Structured forms and data tables.
- Mobile and desktop compatibility.

## 🛠️ 3. Technology Stack

| Category | Technologies |
|---|---|
| Frontend Framework | Angular |
| Programming Language | TypeScript |
| UI Technologies | HTML5, CSS3, Bootstrap |
| UI Components | Angular Material / Tailwind CSS |
| Backend Framework | ASP.NET Core Web API |
| Programming Language | C# |
| ORM | Entity Framework Core |
| Database | SQL Server / PostgreSQL |
| Authentication | JWT |
| API Architecture | RESTful Web APIs |
| Development Tools | Visual Studio, VS Code |
| API Testing | Postman |
| Version Control | Git & GitHub |

## 🏗️ 4. Application Architecture

The application follows a modular frontend-backend architecture that separates user interface components, business logic, data access, and database operations.

```text
EmployeeManagementSystem/
│
├── Backend/
│   └── ASP.NET Core Web API
│       │
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── Middleware/
│       ├── Data/
│       └── Program.cs
│
├── Frontend/
│   └── Angular Application
│       │
│       ├── Components/
│       ├── Services/
│       ├── Modules/
│       ├── Guards/
│       ├── Interceptors/
│       ├── Models/
│       └── Assets/
│
└── README.md
```

## ⚙️ 5. Installation & Setup

Follow the instructions below to configure and run the application locally.

### Prerequisites

Make sure the following tools are installed:

- .NET SDK
- Node.js and npm
- Angular CLI
- SQL Server or PostgreSQL
- Visual Studio / Visual Studio Code
- Git

### 🔹 Backend Setup – ASP.NET Core

**Step 1: Navigate to Backend**

```bash
cd Backend
```

**Step 2: Restore Dependencies**

```bash
dotnet restore
```

**Step 3: Configure Database Connection**

Update the connection string in `appsettings.json` according to your database configuration.

**Step 4: Apply Database Migrations**

```bash
dotnet ef database update
```

**Step 5: Run Backend Application**

```bash
dotnet run
```

The ASP.NET Core API will start on the configured application URL.

### 🔹 Frontend Setup – Angular

**Step 1: Navigate to Frontend**

```bash
cd Frontend
```

**Step 2: Install Dependencies**

```bash
npm install
```

**Step 3: Start Angular Development Server**

```bash
ng serve
```

**Step 4: Open Application**

```text
http://localhost:4200
```

## 🔐 6. API Authentication

The application uses JWT (JSON Web Token) authentication to secure communication between the Angular frontend and ASP.NET Core backend.

### Authentication Workflow

1. User submits login credentials.
2. Backend validates the credentials.
3. Backend generates a JWT access token.
4. Frontend receives and stores the token.
5. Token is included in authorized API requests.
6. Backend validates the token before granting access.

### Authorization Header

```http
Authorization: Bearer <your_jwt_token>
```

Role-based authorization ensures that Admin and Employee users access only the functionalities permitted by their assigned roles.

## 🔌 7. Core Application Modules

| Module | Functionality |
|---|---|
| Authentication | Login and registration |
| Employee Management | Employee CRUD operations |
| Department Management | Department administration |
| Attendance Management | Attendance tracking |
| Leave Management | Leave application and approval |
| Admin Panel | Administrative operations |
| Employee Panel | Employee-specific functionality |

## 📸 8. Application Screenshots

The following screenshots demonstrate the application's user interface and key screens.

### Dashboard & Employee Management

![Employee Management Screenshot](https://github.com/user-attachments/assets/2f75c1a3-bd37-4a06-a469-e8fdc81b3552)

### Employee Management Interface

![Employee List Screenshot](https://github.com/user-attachments/assets/1d06fdcd-d0b6-4f0a-809e-e97e1c72c0b4)

### Application Interface

![Application Screenshot](https://github.com/user-attachments/assets/87cf131c-f69a-4525-9767-c5bda6462f1e)

### Management Dashboard

![Management Dashboard Screenshot](https://github.com/user-attachments/assets/89ed98bb-6c0c-47de-bc17-384eaccdd01d)

## 🔒 9. Security & Best Practices

- JWT-based API authentication.
- Role-based authorization.
- Secure password hashing.
- Protected backend endpoints.
- Separation of application responsibilities.
- Centralized data access through Entity Framework Core.
- Database connection configuration through application settings.
- Input validation and error handling.

## 📈 10. Future Enhancements

Planned improvements to extend application capabilities:

- 📊 Advanced Dashboard & Analytics.
- 📧 Automated Email Notifications.
- 📁 Employee Document Management.
- 💰 Payroll Management.
- 📱 Mobile Application Integration.
- ☁️ Cloud Deployment using Azure or AWS.
- 📋 Advanced Reporting and Export Functionality.

## 🎯 11. Project Objectives

This project was developed to:

- Gain practical experience in full-stack application development.
- Understand Angular frontend development.
- Build RESTful APIs using ASP.NET Core.
- Implement secure authentication and authorization.
- Perform database operations using Entity Framework Core.
- Understand employee and HR workflow automation.
- Apply real-world software development practices.

## 🤝 12. Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Commit your changes with meaningful messages.
5. Submit a Pull Request.

## 👨‍💻 13. Developer Information

**Prince Kumar Vidyarthi**

Full-Stack Developer

**Technologies:** Angular | ASP.NET Core | C# | Entity Framework Core | PostgreSQL | SQL Server

📧 Email: vidyarthiprince@gmail.com

🔗 LinkedIn: https://linkedin.com/in/your-profile

🐙 GitHub: https://github.com/PRINCE3264

## ⭐ Support

If you find this project useful or interesting, please consider giving the repository a ⭐ on GitHub.

---

<p align="center">
  <strong>🚀 Employee Management System</strong><br/>
  <em>Building Efficient Workforce Management Through Technology</em>
</p>
