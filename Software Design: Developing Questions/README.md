# Software Design — Assignment Answers

<p align="center">
  <strong>Mawlana Bhashani Science and Technology University</strong><br>
  Department of Information and Communication Technology (ICT)
</p>

<p align="center">
  <strong>3rd Year 1st Semester B.Sc. (Engg.) Assessment — 2026</strong><br>
  <strong>Course:</strong> Software Engineering and Project Management<br>
  <strong>Course Code:</strong> ICT-3107
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Software%20Design-2563eb?style=for-the-badge" alt="Topic: Software Design">
  <img src="https://img.shields.io/badge/Full%20Marks-40-16a34a?style=for-the-badge" alt="Full Marks: 40">
</p>

---

## Assignment Information

| Field | Details |
|---|---|
| **Student Name** | Imran Hossen |
| **Student ID** | IT-24063 |
| **Department** | Information and Communication Technology (ICT) |
| **University** | Mawlana Bhashani Science and Technology University |
| **Academic Level** | 3rd Year, 1st Semester |
| **Course Title** | Software Engineering and Project Management |
| **Course Code** | ICT-3107 |
| **Topic** | Software Design |
| **Assessment Year** | 2026 |
| **Full Marks** | 40 |

## Table of Contents

- [Question 1 — Short Definitions](#question-1--short-definitions)
  - [1(a) Software Design](#1a-define-software-design)
  - [1(b) Modularity](#1b-what-is-modularity-in-software-design)
  - [1(c) Coupling](#1c-define-coupling)
  - [1(d) Cohesion](#1d-define-cohesion)
  - [1(e) Software Design Pattern](#1e-what-is-a-software-design-pattern)
- [Question 2 — Core Design Principles](#question-2--core-design-principles)
  - [2(a) Coupling vs. Cohesion](#2a-differentiate-between-coupling-and-cohesion-in-software-design)
  - [2(b) Abstraction and Encapsulation](#2b-explain-abstraction-and-encapsulation-with-suitable-examples)
- [Question 3 — MVC Architectural Pattern](#question-3--mvc-architectural-pattern)
- [Question 4 — Applying Modularity and Cohesion](#question-4--applying-modularity-and-cohesion)
  - [4(a) Student Management System](#4a-how-modularity-improves-maintainability-in-a-student-management-system)
  - [4(b) Redesigning a Low-Cohesion Class](#4b-redesign-a-class-to-improve-its-cohesion)
- [Question 5 — Online Shopping System Modules](#question-5--online-shopping-system-modules)

---

# Question 1 — Short Definitions

## 1(a) Define software design.

**Answer:**

Software design is an iterative, problem-solving process in the Software Development Life Cycle (SDLC) in which the software requirements (SRS) are transformed into a detailed blueprint or architecture for constructing the software.

It defines the system's architecture, components, modules, interfaces, and data structures to satisfy the specified functional and non-functional requirements.

## 1(b) What is modularity in software design?

**Answer:**

Modularity is a software design principle that divides a complex software system into smaller, independent, and manageable components called **modules**.

Each module encapsulates a specific functionality and interacts with other modules through well-defined interfaces. This makes the system easier to develop, test, understand, and maintain.

## 1(c) Define coupling.

**Answer:**

Coupling is the degree of interdependence or interconnectedness between different software modules. It measures how closely two modules are connected and how much one module relies on the internal details of another.

A good software design aims for **low (loose) coupling**, so that a change in one module minimally affects the others.

## 1(d) Define cohesion.

**Answer:**

Cohesion is the degree to which the elements (methods, data, and responsibilities) inside a single module belong together and work toward one well-defined purpose.

A good software design aims for **high cohesion**, which makes a module focused, reliable, reusable, and easy to understand.

## 1(e) What is a software design pattern?

**Answer:**

A software design pattern is a general, reusable, and proven solution to a commonly occurring problem within a given context in software design.

It is not finished code, but a template or description of how to solve a design problem. It can be adapted to various situations.

**Examples:** Singleton, Factory, Observer, and MVC.

---

# Question 2 — Core Design Principles

## 2(a) Differentiate between coupling and cohesion in software design.

**Answer:**

Coupling and cohesion are two fundamental measures of the quality of a modular design. The differences are given below:

| Basis of Comparison | Coupling | Cohesion |
|---|---|---|
| **1. Definition** | Measures the degree of interdependence between different modules. | Measures the degree to which elements within a single module belong together. |
| **2. Scope** | Inter-module relationship (between modules). | Intra-module relationship (within a module). |
| **3. Desirable level** | Low (loose) coupling is desirable. | High cohesion is desirable. |
| **4. Impact on maintenance** | High coupling makes maintenance difficult because a change in one module may affect others. | High cohesion makes maintenance easier because related logic is localized in one place. |
| **5. Reusability** | Low coupling increases the reusability of individual modules. | High cohesion directly improves the reusability of a module. |
| **6. Types (best to worst)** | Data, Stamp, Control, External, Common, Content coupling. | Functional, Sequential, Communicational, Procedural, Temporal, Logical, Coincidental cohesion. |

**Key idea:** A well-designed modular system generally aims for **low coupling and high cohesion**.

## 2(b) Explain abstraction and encapsulation with suitable examples.

### 1. Abstraction

**Definition:**  
Abstraction is the process of hiding complex implementation details and exposing only the essential features of an object or system to the user.

It focuses on **what an object does rather than how it does it**, thereby reducing complexity.

**Real-life example — Car braking system:**

When driving a car, the driver only needs to know that pressing the brake pedal slows down or stops the car. The driver does not need to understand the internal mechanisms, such as hydraulic pressure, brake pads, or friction.

- **What is exposed:** The brake pedal and its function.
- **What is hidden:** The internal braking mechanism.

**Programming example:**

An abstract class or interface such as `PaymentProcessor` with a `processPayment()` method provides abstraction. The user of the interface can call the method without needing to know the internal payment-processing implementation.

### 2. Encapsulation

**Definition:**  
Encapsulation is the mechanism of bundling data (attributes) and the methods that operate on that data into a single unit (a class), while restricting direct unauthorized access to the internal data from outside.

It focuses on **data hiding and protection**.

**Programming example — BankAccount class:**

In a `BankAccount` class, the `balance` variable is declared `private`. Therefore, external code cannot modify it directly.

For example, a direct operation such as `account.balance = -500` is prevented. Access is controlled through public methods such as `deposit(amount)` and `withdraw(amount)`, which can validate a transaction before updating the balance.

**Main distinction:**

| Abstraction | Encapsulation |
|---|---|
| Hides implementation complexity and exposes essential features. | Bundles data and methods while restricting direct access to internal data. |
| Focuses on **what an object does**. | Focuses on **protecting how data is accessed and modified**. |

---

# Question 3 — MVC Architectural Pattern

**Question:** What is the Model-View-Controller (MVC) architectural pattern? Explain the responsibilities of the Model, View, and Controller.

**Answer:**

Model-View-Controller (MVC) is a widely used architectural pattern that separates an application into three interconnected logical components: **Model, View, and Controller**.

Its main goal is **Separation of Concerns**, i.e., isolating business logic and data from the user interface. This allows independent development, testing, and maintenance.

## MVC Architecture Diagram

```mermaid
flowchart TD
    U[User]
    C[Controller]
    V[View]
    M[Model]

    U -->|User input| C
    C -->|Selects view| V
    C -->|Updates| M
    M -->|Reads data / notifies| V
    V -->|Output / UI| U
```

## Responsibilities of Each Component

### 1. Model

- Represents the core data, state, and business logic of the application.
- Manages data storage, retrieval, validation, and database interaction.
- Works independently of the user interface and notifies the View (or Controller) when the data changes.

### 2. View

- Represents the presentation layer or user interface.
- Displays the data supplied by the Model in a readable form, such as HTML pages, GUI screens, or JSON responses.
- Contains minimal logic and does not modify the database; it only renders what it receives.

### 3. Controller

- Acts as an intermediary between the Model and the View.
- Receives and processes user input, such as button clicks or HTTP requests.
- Translates user actions into operations on the Model and then selects the appropriate View to render the response.

---

# Question 4 — Applying Modularity and Cohesion

## 4(a) How modularity improves maintainability in a Student Management System.

**Question context:** A Student Management System has separate modules for student registration, attendance management, and result processing. Explain how modularity improves the maintainability of this system.

**Answer:**

Dividing the system into three modules — **Student Registration, Attendance Management, and Result Processing** — improves maintainability in the following ways:

### 1. Fault isolation and easier debugging

If a bug occurs in GPA calculation, developers can inspect only the Result Processing module instead of the whole codebase. Errors remain isolated in their own module.

### 2. Localized updates

If the university changes its grading policy, only the Result Processing module needs to be modified. Similarly, adding biometric integration affects only Attendance Management, leaving Registration untouched.

### 3. Reduced ripple effect (low coupling)

Modules communicate through well-defined interfaces, such as passing `student_id`. Therefore, internal changes in one module do not break the other two modules.

### 4. Parallel maintenance

Different engineers can update or optimize the three modules simultaneously without creating unnecessary code conflicts.

### 5. Better readability

Small, domain-specific modules are easier for new developers to understand than a single monolithic program.

## 4(b) Redesign a class to improve its cohesion.

**Question:** A software class performs several unrelated tasks. Explain how you would redesign it to improve its cohesion.

**Answer:**

A class that performs several unrelated tasks has **low cohesion** (coincidental or logical cohesion) and violates the **Single Responsibility Principle (SRP)**.

Such a class is often called a **God Class**; it is fragile, hard to test, and difficult to maintain.

### Steps to redesign for high cohesion

1. **Identify distinct responsibilities:** Analyze all attributes and methods and group them by functional purpose or domain.
2. **Decompose into focused classes:** Split the large class into smaller specialized classes, each having one well-defined responsibility (functional cohesion).
3. **Establish clean interfaces (low coupling):** Define clear method signatures or interfaces so the new classes collaborate without depending on each other's internal details.
4. **Apply delegation/composition if needed:** If a workflow must coordinate these tasks, create a lightweight coordinator or service class that delegates work to the specialized classes.

### Example: Before and After

| Before — Low Cohesion | After — High Cohesion |
|---|---|
| A single `EmployeeManager` class handles `calculateSalary()`, `saveToDatabase()`, and `sendEmailPayslip()`. | **1. `PayrollCalculator`** — only calculates salary using `calculateSalary()`.<br><br>**2. `EmployeeRepository`** — only saves employee data using `saveToDatabase()`.<br><br>**3. `NotificationService`** — only sends payslips using `sendEmailPayslip()`. |

**Result:** Each class now has a single reason to change, giving high functional cohesion and better reusability.

---

# Question 5 — Online Shopping System Modules

**Question:** You are designing a simple Online Shopping System. Identify three essential software modules and briefly describe the responsibility of each module.

**Answer:**

The following three essential modules make the Online Shopping System modular, scalable, and maintainable.

## 1. Product Catalog Management Module

**Responsibility:**  
Manages all product information and inventory of the store.

**Key functions:**

- Allows administrators to add, update, or remove products.
- Organizes products into categories.
- Manages product prices and stock.
- Allows customers to search, filter, and browse products.

## 2. Shopping Cart and Order Management Module

**Responsibility:**  
Handles the customer's purchasing workflow from item selection to order placement.

**Key functions:**

- Adds or removes items from the shopping cart.
- Updates product quantities.
- Calculates subtotal, tax, and discount.
- Generates a unique order ID at checkout.
- Tracks delivery status.

## 3. Payment Processing Module

**Responsibility:**  
Manages secure financial transactions between the customer and the system.

**Key functions:**

- Integrates with payment gateways, such as credit/debit cards and mobile banking.
- Validates payment credentials.
- Authorizes and processes transactions securely.
- Issues receipts or refunds.

**Note:** These modules interact through clean interfaces, for example, by passing `product_id` and `order_total`. This helps maintain high cohesion and loose coupling across the system.

---

## Quick Revision — Important Concepts

| Concept | Remember |
|---|---|
| Software Design | Converts SRS requirements into a software blueprint. |
| Modularity | Divides a complex system into manageable modules. |
| Coupling | Interdependence **between** modules; low is desirable. |
| Cohesion | Relatedness **within** a module; high is desirable. |
| Design Pattern | Reusable solution template for a recurring design problem. |
| Abstraction | Shows essential features and hides implementation details. |
| Encapsulation | Bundles data and methods and controls access to internal data. |
| MVC | Separates an application into Model, View, and Controller. |
| SRP | A class should have one well-defined responsibility. |

## Recommended Design Principles

- Keep coupling low.
- Keep cohesion high.
- Separate presentation, business logic, and data responsibilities.
- Prefer small, focused modules over one large class with unrelated tasks.
- Use clear interfaces for communication between modules.

---

<p align="center">
  <strong>Course:</strong> ICT-3107 — Software Engineering and Project Management<br>
  <strong>Topic:</strong> Software Design<br>
  <strong>Prepared by:</strong> Imran Hossen (IT-24063)
</p>
