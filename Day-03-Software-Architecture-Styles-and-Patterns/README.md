# Day 03 – Software Architecture Styles and Patterns

## Learning Objectives

By the end of this lesson, you will understand:

1. Architecture Style and Architecture Pattern.
2. Layered Architecture.
3. Client-Server Architecture.
4. Monolithic Architecture.
5. Microservices Architecture.
6. Monolithic vs Microservices.
7. Event-Driven Architecture.
8. Service-Oriented Architecture (SOA).
9. MVC Pattern.
10. Repository Pattern.
11. Dependency Injection.
12. Comparison of Architecture Styles and Patterns.

---

# 1. Architecture Style vs Architecture Pattern

## 1.1 Architecture Style

An Architecture Style defines the overall structural organization of a software system.

It describes:
- How major components are organized.
- How components communicate.
- How responsibilities are distributed.
- How different parts of the system work together.

**Examples:**
- Layered Architecture
- Client-Server Architecture
- Monolithic Architecture
- Microservices Architecture
- Event-Driven Architecture
- Service-Oriented Architecture (SOA)

## 1.2 Architecture Pattern

An Architecture Pattern is a reusable, proven solution to a commonly occurring architectural problem.

It provides a structured approach to organizing components and their responsibilities.

**Examples:**
- MVC Pattern
- Repository Pattern
- Dependency Injection

## 1.3 Difference Between Architecture Style and Pattern

| Architecture Style | Architecture Pattern |
|---|---|
| Defines overall system structure. | Provides a reusable solution to a recurring design problem. |
| Focuses on major components and their communication. | Focuses on organizing responsibilities and interactions. |
| Helps organize the complete system. | Helps solve specific structural or design problems. |
| Example: Microservices. | Example: Repository Pattern. |

**Important:** In software engineering literature, the terms architecture style and architecture pattern sometimes overlap. Their exact distinction can depend on the context.

---

# 2. Layered Architecture

## 2.1 What is Layered Architecture?

Layered Architecture is an architectural style in which an application is divided into multiple logical layers.

Each layer has a specific responsibility.

The main purpose is to separate different responsibilities and make the application easier to maintain, test, and understand.

## 2.2 Four Common Layers

### 1. Presentation Layer

The Presentation Layer is responsible for interacting with users and displaying information.

Responsibilities:
- Display user interfaces.
- Receive user input.
- Show application responses.
- Communicate with backend APIs.

**MERN Example:**

React components, forms, dashboards, and profile pages.

### 2. Business Logic Layer

The Business Logic Layer contains the application's business rules and operations.

Responsibilities:
- Validate business conditions.
- Apply application rules.
- Process user requests.
- Handle business decisions.

**Example:**

A student can submit an examination form only if their fee has been paid.

This rule belongs to the Business Logic Layer.

**MERN Example:**

Node.js and Express controllers or service modules.

### 3. Data Access Layer

The Data Access Layer is responsible for communicating with the database through data access operations.

Responsibilities:
- Retrieve records.
- Insert records.
- Update records.
- Delete records.
- Execute database queries.

**MERN Example:**

Mongoose queries and repository modules.

### 4. Database Layer

The Database Layer stores and manages application data.

Responsibilities:
- Store records.
- Organize data.
- Retrieve stored information.
- Maintain data persistence.

**MERN Example:**

MongoDB.

## 2.3 Layered Architecture Diagram

```text
+---------------------------+
|    Presentation Layer     |
|       React UI            |
+---------------------------+
             |
             v
+---------------------------+
|    Business Logic Layer   |
|      Node.js / Express    |
+---------------------------+
             |
             v
+---------------------------+
|     Data Access Layer     |
|   Mongoose / Repository   |
+---------------------------+
             |
             v
+---------------------------+
|      Database Layer       |
|         MongoDB           |
+---------------------------+
```

## 2.4 How Layered Architecture Works

Suppose a student opens their profile.

1. The student clicks the Profile button in React.
2. The Presentation Layer sends an API request.
3. The Business Logic Layer checks authentication and authorization.
4. The Data Access Layer retrieves the student record.
5. The Database Layer returns the stored information.
6. The response travels back to the frontend.
7. React displays the student's profile.

## 2.5 Advantages

- Separation of responsibilities.
- Easier maintenance.
- Better organization.
- Easier testing.
- Changes in one layer can have less impact on other layers.
- Supports clear boundaries between application responsibilities.

## 2.6 Disadvantages

- Additional layers can increase complexity.
- Requests may pass through multiple layers.
- Poorly designed layers can create unnecessary overhead.
- Strict layer dependencies can make some operations less flexible.

## 2.7 Real-World Example

In a University Management System:

- React displays student information.
- Express processes university business rules.
- Mongoose handles database operations.
- MongoDB stores student records.

Each layer has a different responsibility.

---

# 3. Client-Server Architecture

## 3.1 What is Client-Server Architecture?

Client-Server Architecture is an architectural style in which clients request services or resources from a server.

The server receives requests, processes them, and sends responses.

### Client

A client is an application or device that requests services from a server.

Examples:
- Web browser.
- React application.
- Mobile application.

### Server

A server receives requests and provides the required services or resources.

Examples:
- Express backend.
- Node.js server.
- API server.

## 3.2 Client-Server Diagram

```text
+--------------------+
|       Client       |
|    React App       |
+--------------------+
          |
          | HTTP Request
          v
+--------------------+
|       Server       |
|   Express / Node   |
+--------------------+
          |
          | Database Query
          v
+--------------------+
|      Database      |
|      MongoDB       |
+--------------------+
          |
          | Data
          v
+--------------------+
|       Server       |
+--------------------+
          |
          | HTTP Response
          v
+--------------------+
|       Client       |
|    React App       |
+--------------------+
```

## 3.3 How It Works in MERN

Suppose a student wants to retrieve their profile.

**Step 1: Client Request**

React sends an HTTP request:

```http
GET /api/students/123
```

**Step 2: Server Receives Request**

Express receives the request.

```javascript
app.get("/api/students/:id", async (req, res) => {
  // Process the request
});
```

**Step 3: Server Processes Request**

The backend retrieves the student record from MongoDB.

**Step 4: Server Sends Response**

The server returns a JSON response:

```json
{
  "id": "123",
  "name": "Abdullah",
  "semester": 3
}
```

**Step 5: Client Displays Data**

React receives the response and displays the student's information.

## 3.4 HTTP Methods

HTTP methods describe the operation a client wants the server to perform.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data. | Get student profile. |
| POST | Create a resource. | Register a student. |
| PUT | Replace a resource. | Replace student information. |
| PATCH | Partially update a resource. | Update student email. |
| DELETE | Delete a resource. | Delete a student. |

## 3.5 Authentication and Authorization

The backend is responsible for enforcing authentication and authorization.

**Authentication:** Verifies who the user is.

**Authorization:** Determines what the authenticated user is allowed to do.

For example:

A student tries to access:

```text
/admin/dashboard
```

The frontend may hide the admin dashboard from students, but hiding a UI element is not a security mechanism.

The backend must check the user's role and permissions.

If the student is authenticated but does not have permission, the server can return:

```http
403 Forbidden
```

## 3.6 What Happens If the Database Is Unavailable?

If MongoDB becomes unavailable:

1. The server cannot retrieve the requested data.
2. The backend handles the database error.
3. The server returns an appropriate error response.
4. React displays a user-friendly error message.

For example:

```json
{
  "message": "Unable to retrieve student information."
}
```

## 3.7 Advantages

- Clear separation between client and server.
- Centralized backend processing.
- Multiple clients can use the same backend API.
- Easier backend maintenance.
- Supports distributed applications.

## 3.8 Disadvantages

- Depends on network communication.
- Server failures can affect clients.
- Network latency can impact performance.
- Requires proper security and request handling.

---

# 4. Monolithic Architecture

## 4.1 What is Monolithic Architecture?

Monolithic Architecture is an architectural style in which multiple application modules are developed and deployed as one application.

A monolithic application can still have a well-organized internal structure.

It does not mean writing the entire application in one file.

## 4.2 University Management System Example

Suppose we are developing a University Management System.

It contains the following modules:

- Authentication Module.
- Student Module.
- Teacher Module.
- Fee Module.
- Attendance Module.
- Examination Module.

In a monolithic architecture, these modules can exist inside one backend application.

## 4.3 Monolithic Architecture Diagram

```text
       University Management System
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Student       Teacher        Fee
    Module        Module       Module
       |            |            |
       +------------+------------+
                    |
       +------------+------------+
       |            |            |
       v            v            v
  Attendance    Examination   Auth
    Module        Module      Module
                    |
                    v
              One Application
                    |
                    v
                 Database
```

## 4.4 MERN Project Structure

```text
university-management-system/
│
├── client/
│   └── React Application
│
└── server/
    │
    ├── models/
    ├── controllers/
    ├── routes/
    ├── middleware/
    ├── services/
    │
    └── server.js
```

The backend contains multiple modules, but they are part of one application and are generally deployed together.

## 4.5 Advantages

### 1. Simple Initial Development

Developers can work within one application and use a relatively straightforward structure.

### 2. Simple Deployment

The backend is deployed as one application.

### 3. Easier Initial Testing

Developers can test the application within one deployment environment.

### 4. Less Infrastructure Complexity

It generally requires fewer infrastructure components than a distributed microservices system.

## 4.6 Disadvantages

### 1. Scaling Challenges

If one module needs more resources, the entire application may need to be scaled.

### 2. Maintenance Complexity

As the application grows, the codebase can become difficult to understand and maintain.

### 3. Deployment Impact

A change in one module may require redeploying the entire application.

### 4. Failure Impact

A serious application-level failure can affect multiple modules.

However, not every failure in one module automatically crashes the entire application. Good error handling and fault isolation still matter.

## 4.7 When Should We Use Monolithic Architecture?

It is often a reasonable choice when:

- The project is small or medium-sized.
- The development team is small.
- Requirements are relatively simple.
- The application does not need independent service deployment.
- Infrastructure simplicity is important.

**Example:** A small university developing its first student management application.

---

# 5. Microservices Architecture

## 5.1 What is Microservices Architecture?

Microservices Architecture is an architectural style in which an application is divided into multiple small, independent services.

Each service is responsible for a specific business capability.

Services can be developed, deployed, and scaled independently.

## 5.2 University Management System Example

A large University Management System may contain:

- Student Service.
- Teacher Service.
- Fee Service.
- Attendance Service.
- Examination Service.
- Authentication Service.

Each service manages a specific responsibility.

## 5.3 Microservices Architecture Diagram

```text
             Client Application
                    |
                    v
               API Gateway
                    |
       +------------+------------+
       |            |            |
       v            v            v
 Student         Fee          Teacher
 Service        Service        Service
       |            |            |
       v            v            v
 Student DB      Fee DB       Teacher DB

       +------------+------------+
                    |
                    v
              Other Services
```

## 5.4 Communication Between Services

Microservices communicate through different mechanisms.

### 1. HTTP / REST APIs

One service sends an HTTP request to another service.

Example:

Student Service requests payment status from Fee Service.

### 2. Message Queues

Services exchange messages through a messaging system.

Examples:
- RabbitMQ.
- Apache Kafka.

### 3. Events

A service publishes an event when something happens.

Other services consume the event and perform their own operations.

## 5.5 Database per Service

A common microservices pattern is Database per Service.

Each service owns its data and controls access to it.

Example:

- Student Service owns student data.
- Fee Service owns payment data.
- Teacher Service owns teacher data.

Other services should access this information through the owning service's API or events rather than directly accessing its database.

The databases do not necessarily need separate physical database servers. What matters is clear ownership and access boundaries.

## 5.6 Advantages

### 1. Independent Deployment

A service can be updated and deployed without redeploying every other service.

### 2. Independent Scaling

Services can be scaled according to their individual resource requirements.

### 3. Fault Isolation

A failure in one service does not necessarily bring down every other service.

However, dependent operations may still fail.

### 4. Technology Flexibility

Different services can use different technologies or programming languages when there is a genuine reason.

Using different technologies is optional, not mandatory.

### 5. Team Independence

Different teams can develop and maintain different services.

## 5.7 Disadvantages

### 1. Architectural Complexity

Managing multiple independent services requires careful planning.

### 2. Network Failures

Communication between services depends on the network.

### 3. Data Consistency

Keeping data synchronized across services can be challenging.

### 4. Monitoring and Debugging

Tracing a request across multiple services can be difficult.

### 5. Infrastructure Requirements

Microservices often require more deployment, monitoring, networking, and operational infrastructure.

## 5.8 Important Reliability Techniques

Microservices need techniques to handle communication failures.

**Timeout:** Stop waiting when a service takes too long to respond.

**Retry:** Try a failed operation again when appropriate.

**Circuit Breaker:** Temporarily stop calling a failing service to prevent repeated failures and cascading problems.

---

# 6. Monolithic vs Microservices Architecture

Both architectural styles are useful, but they solve different organizational and technical problems.

## 6.1 Comparison Table

| Feature | Monolithic | Microservices |
|---|---|---|
| Structure | One application. | Multiple independent services. |
| Deployment | Generally one deployment unit. | Services can deploy independently. |
| Scaling | Often scales the whole application. | Services can scale independently. |
| Communication | Often internal function calls. | Network calls, APIs, or messages. |
| Database | May use a shared database. | Services commonly own their data. |
| Complexity | Usually simpler initially. | Higher operational complexity. |
| Testing | Easier initial integration setup. | Requires service and integration testing. |
| Maintenance | Can become difficult as it grows. | Services can be maintained independently, but coordination is harder. |
| Failure | A serious application failure may affect multiple modules. | Fault isolation is possible, but dependencies can still cause failures. |
| Infrastructure | Generally simpler. | Generally more infrastructure. |

## 6.2 When to Choose Monolithic?

Choose Monolithic when:

- You are building a small application.
- The team is small.
- Requirements are straightforward.
- Independent service deployment is unnecessary.
- You want a simpler initial architecture.

## 6.3 When to Choose Microservices?

Consider Microservices when:

- The system is large.
- Different business capabilities need independent deployment.
- Some services require independent scaling.
- Multiple teams work on different services.
- The organization can manage distributed system complexity.

## 6.4 Important Lesson

Microservices are not automatically better than Monolithic Architecture.

The best architecture depends on:

- Project requirements.
- Application size.
- Team structure.
- Scalability needs.
- Infrastructure capabilities.
- Maintenance requirements.

Start with the simplest architecture that satisfies the actual requirements.

---

# 7. Event-Driven Architecture

## 7.1 What is Event-Driven Architecture?

Event-Driven Architecture is an architectural style in which components communicate through events.

An event represents something that has happened in the system.

Examples:

- FeePaid.
- StudentRegistered.
- OrderPlaced.
- PaymentCompleted.
- UserCreated.

A component publishes an event, and other components can subscribe to and react to it.

## 7.2 Main Components

### 1. Event Producer

The component that creates and publishes an event.

Example:

Fee Service publishes `FeePaid`.

### 2. Event Broker

A system responsible for receiving and distributing events or messages.

Examples:

- RabbitMQ.
- Apache Kafka.

### 3. Event Consumer

A component that receives an event and performs an operation.

Example:

Notification Service receives `FeePaid` and sends a payment confirmation.

## 7.3 Event-Driven Architecture Diagram

```text
              Fee Service
                   |
                   |
            Publish Event
                   |
                   v
             Event Broker
                   |
          +--------+--------+
          |                 |
          v                 v
   Notification Service  Examination Service
          |                 |
          v                 v
    Send Message       Update Eligibility
```

## 7.4 University Management System Example

Suppose a student pays their examination fee.

1. Fee Service confirms the successful payment.
2. Fee Service publishes a `FeePaid` event.
3. Event Broker receives the event.
4. Notification Service receives the event and sends a confirmation.
5. Examination Service receives the event and updates examination eligibility.

The Fee Service does not need to wait for every consumer to finish its work.

This supports asynchronous communication.

## 7.5 Advantages

- Loose coupling between components.
- Asynchronous communication.
- Better scalability for event consumers.
- New consumers can be added without changing the producer's core logic.
- Supports distributed workflows.

## 7.6 Disadvantages

### 1. Difficult Debugging

A request may trigger multiple events across different services.

### 2. Eventual Consistency

Different services may temporarily have different views of the data.

### 3. Duplicate Events

The same event may sometimes be delivered more than once.

### 4. Event Ordering

Events may not always be processed in the order expected.

## 7.7 Eventual Consistency

Eventual Consistency means that different parts of a distributed system may temporarily have inconsistent data, but they are expected to become consistent after successful processing and synchronization.

Example:

After a student pays a fee, the Fee Service may immediately show the payment as successful.

The Examination Service may update the student's eligibility slightly later.

For a short period, the services may show different states.

## 7.8 Idempotency

Idempotency means that processing the same operation multiple times produces the same final result as processing it once.

It helps prevent duplicate processing.

Example:

If the `FeePaid` event is delivered twice, the Examination Service should not update the student's payment record incorrectly or perform the same business action twice.

A unique event ID can help identify duplicate events.

## 7.9 Reliable Event Processing

Systems should use appropriate mechanisms for reliable event processing.

Examples:
- Message persistence.
- Acknowledgments.
- Retry mechanisms.
- Dead-letter queues.
- Idempotent consumers.

Important: Kafka and RabbitMQ do not automatically guarantee zero message loss in every configuration. Reliability depends on their configuration and application design.

---

# 8. Service-Oriented Architecture (SOA)

## 8.1 What is SOA?

Service-Oriented Architecture (SOA) is an architectural style in which software functionality is provided through reusable services.

These services can be used by different applications or systems.

The goal is to improve service reuse, integration, and interoperability.

## 8.2 University Management System Example

Suppose a university has multiple applications:

- Student Portal.
- Library Management System.
- Fee Management System.
- Examination System.

All these applications need student information.

Instead of implementing separate student information functionality in every application, they can use a shared Student Information Service.

This is an example of service reuse.

## 8.3 Main Components of SOA

### 1. Service Provider

The system that provides a service.

Example: Student Information Service.

### 2. Service Consumer

The application or system that uses the service.

Example: Library Management System.

### 3. Service Registry

A directory where service information can be published and discovered.

### 4. Enterprise Service Bus (ESB)

An Enterprise Service Bus is an integration infrastructure that can help different services communicate.

Its responsibilities may include:

- Message routing.
- Message transformation.
- Protocol mediation.
- Integration between different systems.

## 8.4 SOA Diagram

```text
         Service Registry
                 |
                 |
          Service Discovery
                 |
                 v
          Enterprise Service Bus
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Student    Library    Fee
    Service    System    System
```

## 8.5 Advantages

- Service reusability.
- Integration between different applications.
- Interoperability.
- Better organization of enterprise systems.
- Easier integration of existing systems.

## 8.6 Disadvantages

- Integration complexity.
- Network communication overhead.
- Service governance requirements.
- An ESB can become a bottleneck or single point of failure if not designed with redundancy and appropriate scaling.

## 8.7 Service Contract and Versioning

A service contract defines how other applications can interact with a service.

It describes:
- Available operations.
- Request formats.
- Response formats.
- Error responses.
- Communication rules.

Suppose Student Information Service changes its API response.

If existing consumers are not updated, their integration may fail.

Solutions include:

- API versioning.
- Backward compatibility.
- Contract testing.
- Integration testing.

---

# 9. MVC Pattern

## 9.1 What is MVC?

MVC stands for:

- Model.
- View.
- Controller.

MVC is a design pattern that separates an application's responsibilities into three main components.

Its purpose is to make applications easier to organize, maintain, and test.

## 9.2 Model

The Model manages application data and data-related operations.

Responsibilities:
- Represent data.
- Define data structure.
- Perform data-related operations.

**MERN Example:**

Mongoose Student Model.

```javascript
const mongoose = require("mongoose");

const studentSchema = new mongoose.Schema({
  name: String,
  email: String,
  semester: Number
});

module.exports = mongoose.model("Student", studentSchema);
```

## 9.3 View

The View is responsible for displaying information to the user.

Responsibilities:
- Display data.
- Show forms and buttons.
- Present application information.
- Handle user-facing interactions.

**MERN Example:**

React Profile Component.

```jsx
function StudentProfile({ student }) {
  return (
    <div>
      <h2>{student.name}</h2>
      <p>{student.email}</p>
      <p>{student.semester}</p>
    </div>
  );
}
```

## 9.4 Controller

The Controller receives requests and coordinates the interaction between the Model and the View or response mechanism.

Responsibilities:
- Handle incoming requests.
- Coordinate operations.
- Call appropriate data operations.
- Return responses.

**MERN Example:**

```javascript
const Student = require("../models/Student");

const getStudent = async (req, res) => {
  try {
    const student = await Student.findById(req.params.id);

    if (!student) {
      return res.status(404).json({
        message: "Student not found"
      });
    }

    res.json(student);
  } catch (error) {
    res.status(500).json({
      message: "Server Error"
    });
  }
};

module.exports = { getStudent };
```

## 9.5 MVC Project Structure

```text
server/
│
├── models/
│   └── Student.js
│
├── controllers/
│   └── studentController.js
│
├── routes/
│   └── studentRoutes.js
│
└── server.js

client/
│
└── src/
    └── components/
        └── StudentProfile.jsx
```

## 9.6 How MVC Works in MERN

Suppose a student opens their profile.

1. React View requests student information.
2. Express Route receives the request.
3. Controller processes the request.
4. Controller interacts with the Model.
5. Model retrieves the data from MongoDB.
6. Controller returns the response.
7. React View displays the student information.

```text
React View
    |
    v
Express Route
    |
    v
Controller
    |
    v
Model
    |
    v
MongoDB
    |
    v
Controller Response
    |
    v
React View
```

**Important:** Traditional MVC applications may use server-side Views. In MERN, React commonly performs the View role while the Express backend uses an MVC-inspired organization.

## 9.7 Advantages

- Separation of Concerns.
- Better code organization.
- Easier maintenance.
- Improved testability.
- Components can be developed more independently.

## 9.8 Disadvantages

- Can add unnecessary structure to very small applications.
- Large Controllers can become difficult to maintain.
- Poor separation can reduce the benefits of MVC.
- Developers need to maintain clear component responsibilities.

---

# 10. Repository Pattern

## 10.1 What is Repository Pattern?

Repository Pattern is a design pattern that separates data access logic from the business logic of an application.

It provides an abstraction between the application and the underlying data access implementation.

In simple terms, instead of writing database queries directly inside Controllers, we place those operations inside a separate Repository.

## 10.2 Why Do We Need It?

Suppose a University Management System needs the following student operations:

- Create a student.
- Find a student.
- Update a student.
- Delete a student.
- Retrieve all students.

If all database queries are written inside Controllers, the Controllers can become difficult to maintain.

Repository Pattern separates these operations into dedicated files.

## 10.3 Without Repository Pattern

```javascript
// studentController.js

const Student = require("../models/Student");

const getStudent = async (req, res) => {
  try {
    const student = await Student.findById(req.params.id);

    res.json(student);
  } catch (error) {
    res.status(500).json({
      message: "Server Error"
    });
  }
};
```

Here, the Controller directly performs the database query.

## 10.4 With Repository Pattern

### Project Structure

```text
server/
│
├── models/
│   └── Student.js
│
├── repositories/
│   └── studentRepository.js
│
├── controllers/
│   └── studentController.js
│
├── routes/
│   └── studentRoutes.js
│
└── server.js
```

### Step 1: Create Repository

```javascript
// repositories/studentRepository.js

const Student = require("../models/Student");

const getStudentById = async (id) => {
  return await Student.findById(id);
};

module.exports = {
  getStudentById
};
```

### Step 2: Use Repository in Controller

```javascript
// controllers/studentController.js

const studentRepository =
  require("../repositories/studentRepository");

const getStudent = async (req, res) => {
  try {
    const student =
      await studentRepository.getStudentById(req.params.id);

    if (!student) {
      return res.status(404).json({
        message: "Student not found"
      });
    }

    res.json(student);
  } catch (error) {
    res.status(500).json({
      message: "Server Error"
    });
  }
};

module.exports = {
  getStudent
};
```

Now, the Controller calls the Repository instead of directly writing the database query.

## 10.5 Request Flow

```text
React Frontend
      |
      v
Express Route
      |
      v
Controller
      |
      v
Repository
      |
      v
Mongoose Model
      |
      v
MongoDB
```

## 10.6 Repository vs Model vs Controller

| Component | Responsibility |
|---|---|
| Model | Represents data structure and provides database model operations. |
| Repository | Organizes data access operations. |
| Controller | Handles HTTP requests and responses. |

## 10.7 Advantages

### 1. Separation of Concerns

Database access logic is separated from Controllers and business logic.

### 2. Maintainability

Database operations are easier to manage.

### 3. Testability

Repositories can be mocked during Controller testing.

### 4. Reusability

Multiple Controllers can use the same Repository functions.

### 5. Flexibility

The application can work with different data access implementations through a stable Repository interface.

For example, changing from MongoDB to PostgreSQL may require changes to the Repository implementation, data models, and queries. If the Repository interface remains compatible, Controllers may need fewer changes.

## 10.8 Important Note

Repository Pattern is not mandatory in every MERN application.

For small applications, direct Mongoose queries inside Controllers may be sufficient.

Repository Pattern becomes useful when the application needs clearer data access boundaries, reusability, or more flexible testing.

---

# 11. Dependency Injection (DI)

## 11.1 What is Dependency Injection?

Dependency Injection is a design technique in which a component receives its required dependencies from an external source instead of creating them itself.

A dependency is something that a component needs to perform its work.

For example:

A Student Controller needs a Student Repository to retrieve student information.

The Repository is a dependency of the Controller.

## 11.2 Daily-Life Example

Suppose a university student needs a computer to complete an assignment.

- Student = Consumer.
- Computer = Dependency.
- University IT Department = Dependency Provider.

The student does not need to manufacture a computer.

The university provides the required computer.

Dependency Injection follows a similar idea in software development.

## 11.3 Without Dependency Injection

```javascript
const studentRepository =
  require("../repositories/studentRepository");

const getStudent = async (id) => {
  return await studentRepository.getStudentById(id);
};
```

Here, the Controller directly imports and depends on a specific Repository implementation.

## 11.4 With Dependency Injection

```javascript
const createStudentController = (studentRepository) => {

  const getStudent = async (id) => {
    return await studentRepository.getStudentById(id);
  };

  return {
    getStudent
  };
};
```

Here, the Repository is received as an argument.

The Controller does not create its own Repository.

## 11.5 Providing the Dependency

```javascript
const studentController =
  createStudentController(studentRepository);
```

The application provides the Repository when creating the Controller.

## 11.6 Dependency Injection Diagram

```text
       Application Setup
              |
              |
       Provides Dependency
              |
              v
       Student Repository
              |
              v
       Student Controller
              |
              v
        Application Logic
```

## 11.7 Advantages

### 1. Loose Coupling

Components do not need to create or manage specific dependency implementations themselves.

### 2. Testability

Mock dependencies can be provided during testing.

### 3. Flexibility

Different implementations can be provided when they follow the same expected interface.

### 4. Maintainability

Components can be developed and tested more independently.

## 11.8 Mock Repository Example

```javascript
const mockRepository = {
  getStudentById: async (id) => ({
    id,
    name: "Ali"
  })
};

const controller =
  createStudentController(mockRepository);
```

This allows us to test the Controller without connecting to a real MongoDB database.

## 11.9 Repository Pattern vs Dependency Injection

These concepts are related but solve different problems.

| Repository Pattern | Dependency Injection |
|---|---|
| Separates data access logic. | Provides dependencies from outside. |
| Organizes database operations. | Reduces direct dependency creation. |
| Focuses on data access abstraction. | Focuses on dependency management. |
| Example: Student Repository. | Example: Providing Student Repository to Controller. |

**Important:** Dependency Injection and Repository Pattern can be used together, but neither requires the other.

---

# 12. Comparison of Architecture Styles and Patterns

## 12.1 Architecture Styles Comparison

| Architecture Style | Main Idea | Example |
|---|---|---|
| Layered | Organizes application into logical layers. | Presentation, Business Logic, Data Access, Database. |
| Client-Server | Clients request services from servers. | React application communicating with Express API. |
| Monolithic | Multiple modules inside one application. | University Management System backend. |
| Microservices | Application divided into independent services. | Separate Fee, Student, and Teacher services. |
| Event-Driven | Components communicate through events. | FeePaid event triggers notifications. |
| SOA | Provides reusable services for multiple applications. | Shared Student Information Service. |

## 12.2 Design Patterns Comparison

| Design Pattern | Main Idea | Example |
|---|---|---|
| MVC | Separates Model, View, and Controller. | Student Profile application. |
| Repository | Separates data access logic. | Student Repository. |
| Dependency Injection | Provides dependencies externally. | Injecting Repository into Controller. |

## 12.3 Real-World Architecture Selection Scenarios

### Scenario 1: Small University Application

Requirements:
- Small development team.
- Approximately 500 initial users.
- Simple requirements.
- Easy deployment and maintenance.

**Reasonable choice:** Monolithic Architecture.

### Scenario 2: Large E-commerce Platform

Requirements:
- Independent Payment Service.
- Independent Order Service.
- Independent Product Service.
- Independent scaling and deployment.

**Possible choice:** Microservices Architecture.

### Scenario 3: University Fee Notifications

Requirements:
- Fee Service publishes an event after successful payment.
- Notification Service sends confirmation.
- Examination Service updates eligibility.

**Possible choice:** Event-Driven Architecture.

### Scenario 4: Maintainable MERN Backend

Requirements:
- Separate Model, View, and Controller responsibilities.
- Better organization of backend code.

**Possible choice:** MVC Pattern.

### Scenario 5: Separate Database Operations

Requirements:
- Keep database queries outside Controllers.
- Reuse database operations.
- Improve testability.

**Possible choice:** Repository Pattern.

### Scenario 6: Flexible Dependencies

Requirements:
- Controller should not create its own Repository.
- Different Repository implementations should be replaceable.
- Mock Repository should be used during testing.

**Possible choice:** Dependency Injection.

---

# 13. Important Concepts to Remember

1. Architecture Style defines the overall structural organization of a system.
2. Architecture Pattern provides a reusable solution to recurring design problems.
3. Layered Architecture separates an application into logical layers.
4. Client-Server Architecture separates requesters from service providers.
5. Monolithic Architecture organizes multiple modules inside one application.
6. Microservices Architecture divides an application into independently deployable services.
7. Event-Driven Architecture enables communication through events.
8. SOA focuses on reusable services and system integration.
9. MVC separates Model, View, and Controller responsibilities.
10. Repository Pattern separates data access logic from application logic.
11. Dependency Injection provides dependencies from outside a component.
12. Architecture decisions should be based on actual project requirements.

---

# 14. Day 03 Practical Learning Checklist

- [x] Understand Architecture Style and Architecture Pattern.
- [x] Understand Layered Architecture.
- [x] Understand Client-Server Architecture.
- [x] Understand Monolithic Architecture.
- [x] Understand Microservices Architecture.
- [x] Compare Monolithic and Microservices.
- [x] Understand Event-Driven Architecture.
- [x] Understand Service-Oriented Architecture.
- [x] Understand MVC Pattern.
- [x] Understand Repository Pattern.
- [x] Understand Dependency Injection.
- [x] Compare architecture styles and design patterns.
- [x] Solve practical architecture scenarios.

---

# Conclusion

Software Architecture Styles and Patterns help developers organize software systems, manage complexity, and build maintainable applications.

As a software engineer, it is important to understand that there is no single architecture that is best for every project.

The right architectural choice depends on the application's requirements, complexity, development team, scalability needs, and available infrastructure.

**The goal is not to use the most complicated architecture. The goal is to choose an architecture that solves the actual problem effectively.**

**Day 03 Completed!**
