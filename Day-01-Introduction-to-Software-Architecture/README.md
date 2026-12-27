# Day 01 – Introduction to Software Architecture and Design

## Learning Objectives

After completing this lesson, we should understand:

- What Software Architecture is.
- What Software Design is.
- The difference between Architecture and Design.
- Why Software Architecture is important.
- How architecture is used in real-world software development.
- How a MERN Stack application is structured.
- What Authentication and Authorization mean.
- What Role-Based Access Control (RBAC) is.
- How to protect routes and resources.
- How frontend and backend security work together.

---

# 1. What is Software Architecture?

### Definition

Software Architecture is the high-level structure of a software system. It defines the major components, their responsibilities, how they communicate, and how they work together.

In simple words, Software Architecture explains how the entire software system is organized.

### Understanding with a Real-World Example

Suppose we want to develop a University Management System.

A university has different departments and operations. We cannot manage everything inside one component.

We divide the system into different modules:

1. Student Management
2. Teacher Management
3. Course Management
4. Attendance Management
5. Examination Management
6. Fee Management
7. Administration

Each module has a specific responsibility, but all modules work together to create one complete system.

This overall organization is part of Software Architecture.

### Main Responsibilities of Software Architecture

- Defines the overall structure of the application.
- Identifies major components and modules.
- Defines communication between components.
- Establishes important technical decisions.
- Helps developers understand the complete system.

---

# 2. What is Software Design?

### Definition

Software Design is the process of defining the internal structure, behavior, and implementation details of individual software components.

In simple words, Software Design explains how a particular component will work internally.

### Example: Student Management Module

Suppose our University Management System contains a Student Management Module.

We need to decide:

- How students will register.
- What information a student profile contains.
- How student information will be stored.
- How students can update their profiles.
- How the system retrieves student records.
- How validation will work.

These are examples of Software Design decisions.

### Example Student Data

```json
{
  "name": "Abdullah",
  "email": "abdullah@example.com",
  "registrationNumber": "UOP-2026-101",
  "department": "Software Engineering",
  "semester": 3
}
```

This represents a possible design of student information.

---

# 3. Difference Between Software Architecture and Software Design

Both concepts are closely related, but they operate at different levels.

| Software Architecture | Software Design |
|---|---|
| High-level structure | Detailed implementation |
| Defines major components | Defines internal component structure |
| Focuses on the complete system | Focuses on individual components |
| Defines component relationships | Defines how components work |
| Makes major structural decisions | Makes detailed implementation decisions |

### Simple Example

For an e-commerce application:

**Architecture:**
- Frontend
- Backend
- Database
- Payment Service
- Authentication Service

**Design:**
- Product card design.
- Shopping cart logic.
- Order processing logic.
- Database schema for products.
- API validation rules.

### Important Point

Architecture and Design are not completely separate activities.

Architecture establishes the overall direction, while detailed design develops the components within that structure. Both influence each other during software development.

---

# 4. Why is Software Architecture Important?

Good architecture helps developers build software that is easier to develop, maintain, secure, and scale.

## 4.1 Scalability

Scalability means the system can handle an increase in users, data, or workload.

**Example:**

Suppose a university initially has 500 students.

After a few years, the university grows to 10,000 students.

The software should be designed so that it can handle this growth without requiring a complete redesign.

## 4.2 Maintainability

Maintainability means developers can easily understand, modify, fix, and improve the software.

**Example:**

Suppose we need to update the Attendance Module.

If the application has properly separated modules, developers can work on attendance functionality without unnecessarily changing the entire application.

## 4.3 Security

Security means protecting the system and its data against unauthorized access and misuse.

**Example:**

- Students can view their own results.
- Teachers can upload marks for their assigned courses.
- Admins can manage user accounts.

A student should not be able to access administrative functionality.

## 4.4 Performance

Performance describes how efficiently a software system responds to requests and processes data.

**Example:**

When a student opens the result page, the system should retrieve the required information efficiently.

## 4.5 Reliability

Reliability means the system should perform its required functions correctly and consistently.

**Example:**

If a student submits a fee payment, the system should correctly record the payment and avoid inconsistent payment records.

---

# 5. Software Architecture in Real-World Development

Software Architecture is not only a theoretical university subject.

It is used when developers plan and build real applications.

Examples include:

- Banking Systems
- E-commerce Applications
- University Management Systems
- Hospital Management Systems
- Social Media Platforms
- Online Learning Platforms
- Enterprise Applications

Before writing large amounts of code, developers need to understand the system's components, their responsibilities, and how they communicate.

Architecture helps establish that structure.

---

# 6. MERN Stack Architecture

MERN is a JavaScript-based technology stack used to develop full-stack web applications.

MERN stands for:

1. MongoDB
2. Express.js
3. React.js
4. Node.js

## 6.1 React.js – Frontend

React is a JavaScript library used to build user interfaces.

Responsibilities:

- Display pages and components.
- Collect user input.
- Manage frontend state.
- Send requests to backend APIs.
- Display responses to users.

Example:

A student logs in and sees their dashboard, attendance, and examination results.

## 6.2 Node.js – Runtime Environment

Node.js allows JavaScript to run outside the browser, including on the server.

It provides the runtime environment for our backend application.

## 6.3 Express.js – Backend Framework

Express.js is a web framework for Node.js.

Responsibilities:

- Define API routes.
- Handle incoming HTTP requests.
- Execute middleware.
- Connect requests to controllers.
- Return HTTP responses.

Example API routes:

```text
POST   /api/auth/login
GET    /api/students/profile
GET    /api/students/results
POST   /api/attendance
```

## 6.4 MongoDB – Database

MongoDB is a NoSQL document database.

It stores application data in documents.

Example:

```json
{
  "name": "Abdullah",
  "email": "abdullah@example.com",
  "role": "student"
}
```

## 6.5 How MERN Components Communicate

```text
             USER
               |
               v
        REACT FRONTEND
               |
               | HTTP Request
               v
       EXPRESS.JS BACKEND
               |
               v
          NODE.JS
               |
               v
           MONGODB
               |
               | Data Response
               v
       EXPRESS.JS BACKEND
               |
               v
        REACT FRONTEND
               |
               v
             USER
```

### Example: Student Login

1. Student enters email and password in React.
2. React sends a login request to the backend.
3. Express receives the request.
4. Backend verifies the credentials.
5. Backend retrieves the user's information from MongoDB.
6. Backend creates a secure authentication session or token.
7. React receives the response and displays the appropriate dashboard.

---

# 7. Authentication

### Definition

Authentication is the process of verifying the identity of a user.

It answers the question:

**Who are you?**

### Example

A student opens the university website.

The system asks for:

- Email
- Password

The student submits the credentials.

The backend checks whether the credentials match the account.

If they are valid, the user is authenticated.

### Important Security Point

Passwords should never be stored as plain text in the database.

Instead, passwords should be stored using secure password hashing algorithms such as Argon2 or bcrypt.

Example user document:

```json
{
  "name": "Abdullah",
  "email": "abdullah@example.com",
  "password": "secure_hashed_password",
  "role": "student"
}
```

The example password value represents a hash, not the original password.

---

# 8. Authorization

### Definition

Authorization determines what an authenticated user is allowed to access or perform.

It answers the question:

**What are you allowed to do?**

### Example

After login, different users have different permissions.

- Student can view results.
- Teacher can upload marks.
- Admin can manage users.

All three users may be authenticated, but they do not have the same permissions.

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies user identity | Checks user permissions |
| Who are you? | What can you access? |
| Happens before protected access | Happens after identity is established |
| Example: Login | Example: Admin permission check |

### Real-World Example

A student logs into the university application.

The system verifies their identity. This is Authentication.

The system checks whether the student can manage teacher accounts. This is Authorization.

The student does not have that permission.

---

# 9. Role-Based Access Control (RBAC)

### Definition

Role-Based Access Control (RBAC) is an access control approach in which permissions are assigned to roles, and users receive permissions through their assigned roles.

Instead of assigning every permission individually to every user, we define roles.

### Example: University Management System

| Role | Permissions |
|---|---|
| Student | View profile, attendance, and results |
| Teacher | Manage assigned courses and upload marks |
| Admin | Manage users, departments, and system settings |

### How It Works

1. A user creates or receives an account.
2. The system assigns an authorized role.
3. The user logs in.
4. The backend identifies the user's role.
5. The backend checks the required permission.
6. The requested operation is allowed or denied.

### Example Database Record

```json
{
  "name": "Abdullah",
  "email": "abdullah@example.com",
  "password": "hashed_password",
  "role": "student"
}
```

The `role` field tells the application which role is assigned to this account.

### Important Security Rule

A normal user must not be able to select `admin` during public registration and become an administrator.

Possible account creation rules:

- Students may register through an approved registration process.
- Teacher accounts are created or approved by authorized university staff.
- Admin accounts are created by an existing authorized administrator or through a controlled provisioning process.

The backend must validate role assignment.

---

# 10. Frontend vs Backend Security

One of the most important lessons from today's practical discussion is that hiding an interface does not provide complete security.

## Frontend Protection

Frontend protection controls what the user sees.

Example:

- Student sees the Student Dashboard.
- Teacher sees the Teacher Dashboard.
- Admin sees the Admin Dashboard.

A student should not see admin navigation links.

However, frontend code runs on the user's device and cannot be trusted as the only security layer.

## Backend Protection

Backend protection checks whether the user has permission to perform an operation.

Even if a student manually sends a request to an admin API, the backend must reject it.

### Example

```text
GET /api/admin/users
```

If a student tries to access this endpoint, the backend should check the user's permissions.

If the student does not have the required permission, the server returns:

```text
403 Forbidden
```

### Main Rule

Frontend protection improves the user experience.

Backend authorization provides the actual security enforcement.

Both are important, but backend enforcement is essential.

---

# 11. Protected Routes

A protected route is a route that requires specific authentication or authorization before access is granted.

### Example

```text
/login
/student/dashboard
/teacher/dashboard
/admin/dashboard
```

Different routes may require different roles.

### Scenario: Student Accesses Admin Dashboard

Suppose a student manually enters:

```text
university.com/admin/dashboard
```

The application must not trust the URL or frontend navigation.

The backend must verify the user's identity and permissions before returning protected admin data.

If the student is authenticated but lacks admin permission:

```text
403 Forbidden
```

The frontend can then display an Access Denied page.

### Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request completed successfully |
| 201 Created | A resource was created |
| 401 Unauthorized | Authentication is missing or invalid |
| 403 Forbidden | User is authenticated but lacks permission |
| 404 Not Found | Requested resource does not exist |
| 500 Internal Server Error | Unexpected server-side error |

**Remember:**

401 and 403 are not the same.

- 401: The system cannot establish a valid authenticated identity.
- 403: The identity is established, but access is not permitted.

---

# 12. Day 1 Practical Exercise

### Project: University Management System

We considered building a University Management System using the MERN Stack.

Our suggested modules:

1. Student Management
2. Teacher Management
3. User Management
4. Course Management
5. Attendance Management
6. Examination Management
7. Fee Management
8. Administration

### Practical Security Scenario

A student manually enters the admin dashboard URL.

**Expected behavior:**

The backend checks the student's permissions and rejects unauthorized access.

The frontend displays an Access Denied page.

**Expected HTTP response:**

`403 Forbidden`

---

# 13. Important Terminology

| Term | Meaning |
|---|---|
| Architecture | Overall system structure |
| Design | Detailed component implementation |
| Module | A separate functional part of an application |
| Frontend | User-facing part of an application |
| Backend | Server-side application logic |
| Database | Stores application data |
| API | Allows software components to communicate |
| Authentication | Verifies user identity |
| Authorization | Checks user permissions |
| RBAC | Access control based on roles |
| Middleware | Software that processes requests between stages |
| Protected Route | A route requiring authentication or permissions |
| Hashing | One-way transformation used to protect passwords |

---

# 14. Day 1 Summary

Today we learned that:

1. Software Architecture defines the high-level structure of a system.
2. Software Design defines the internal implementation of components.
3. Both Architecture and Design are essential in software development.
4. Good architecture supports scalability, maintainability, security, performance, and reliability.
5. MERN applications use React, Node.js, Express.js, and MongoDB.
6. Authentication verifies the identity of a user.
7. Authorization determines what an authenticated user can do.
8. RBAC assigns permissions through roles.
9. Frontend protection alone is not enough.
10. Backend authorization must protect sensitive resources.
11. A student attempting to access an admin resource should receive a 403 Forbidden response when authenticated but unauthorized.

---

# 15. Day 1 Completion Checklist

- [x] Software Architecture
- [x] Software Design
- [x] Architecture vs Design
- [x] Importance of Software Architecture
- [x] Real-World Architecture Example
- [x] MERN Stack Architecture
- [x] Authentication
- [x] Authorization
- [x] Role-Based Access Control
- [x] Frontend and Backend Security
- [x] Protected Routes
- [x] HTTP Status Codes
- [x] University Management System Exercise

**Status: Completed**

**Next Lesson:** Day 02 – Core Software Architecture Principles
