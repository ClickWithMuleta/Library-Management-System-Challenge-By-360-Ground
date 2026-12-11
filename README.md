
# 📚 Library Management System

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Frappe](https://img.shields.io/badge/Frappe-0089FF?style=flat-square&logo=frappe&logoColor=white)](https://frappeframework.com/)
[![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)](https://mariadb.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/)
[![REST API](https://img.shields.io/badge/REST%20API-02569B?style=flat-square&logo=fastapi&logoColor=white)](https://restfulapi.net/)

A web-based **Library Management System** built with the [Frappe Framework](https://frappeframework.com/), designed to simplify library operations through efficient book management, membership management, loan tracking, and custom REST API integration.

The application provides an intuitive user interface that enables administrators to manage library resources and monitor book availability efficiently.

## 🚀 Key Features

### 📖 Book Management
- Create, view, update, and delete (CRUD) book records.
- Manage book information and availability.
- View detailed information about individual books.

### 👥 Membership Management
- Register and manage library members.
- Perform CRUD operations on member records.
- Maintain organized member information.

### 🔄 Loan Management
- Track books borrowed by library members.
- Verify book availability before processing loans.
- Monitor currently loaned books.

### 📊 Reporting
- Generate reports of currently loaned books.
- Monitor borrowing activities and book availability.

### 🔌 Custom REST API
- Custom REST API endpoints for external integrations.
- Support for creating, retrieving, updating, and deleting books and members.
- Authentication-enabled API access for secure communication.

### 🖥️ User Interface
- Secure login interface with username/email and password authentication.
- Dashboard displaying available books.
- Dedicated book details page.
- User-friendly interface for managing library operations.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Frappe Framework | Application framework |
| MariaDB | Database management |
| Redis | Caching and background job management |
| Node.js & npm | Frontend dependencies |
| REST API | External system integration |

## ⚙️ Installation & Setup

Follow these steps to set up the project in a local development environment.

### Prerequisites

Ensure the following tools are installed:

- Python 3.10+
- Node.js and npm
- Redis
- MariaDB
- wkhtmltopdf
- Frappe Bench

### 1. Install Frappe Bench

```bash
pip install frappe-bench
```

### 2. Initialize a New Bench

```bash
bench init lms-bench
cd lms-bench
```

### 3. Create a New Site

```bash
bench new-site lms.localhost
```

### 4. Clone the Library Management System Repository

Navigate to the apps directory:

```bash
cd apps
```

Clone the repository:

```bash
git clone https://github.com/ClickWithMuleta/Library-Management-System-Challenge-By-360-Ground.git
```

Return to the bench directory:

```bash
cd ..
```

### 5. Install the Application

```bash
bench get-app library_management_system
```

Install the application on your site:

```bash
bench --site lms.localhost install-app library_management_system
```

### 6. Start the Development Server

```bash
bench start
```

### 7. Access the Application

Open your browser and navigate to:

```text
http://lms.localhost:8000
```

**Note:** Depending on your local configuration, the application may run on a different port (for example, `8001`).

## 📸 Application Screenshots

### 1. Login Page

The login interface provides authenticated access to the Library Management System.

![Login Page](https://github.com/user-attachments/assets/51320a8c-126e-4f79-b191-81f6583b5509)

### 2. Library Books Management

View and manage library books through the book management interface, including CRUD operations.

![Library Books Management](https://github.com/user-attachments/assets/01047376-e424-44ca-a2ad-adc1c46ffced)

### 3. Update Book Information

Modify existing book records and keep library information up to date.

![Update Book](https://github.com/user-attachments/assets/6af2b2d1-9d50-4aa7-84c7-4344c6d776b3)

## 🔐 Demo Login Credentials

Use the following credentials to access the application:

| Field | Credentials |
|---|---|
| Username | `Administrator` |
| Password | `mswh` |

⭐ If you find this project useful, consider giving the repository a star!
