# AI-Solutions

A Java-based full-stack web application built to present AI and technology services, showcase projects, publish company information, and manage customer enquiries through an administrative dashboard.

**Live application:** https://ai-solutions-kxak.onrender.com  
**Source code:** https://github.com/Sheriff12-creator/AI_SOLUTIONS

## Overview

AI-Solutions is a dynamic web application developed using Java Servlets and JavaServer Pages (JSP), with MySQL persistence. It combines a public-facing business website with server-side functionality and an authenticated administration area.

The project demonstrates practical work across server-side Java development, relational database integration, authentication workflows, web application structure, and deployment packaging.

## Key functionality

### Public-facing website
- Home page introducing the AI-Solutions service offering.
- About and company information pages.
- Services page populated from the database.
- Projects listing and individual project details.
- Articles and events pages.
- Customer reviews and project review submission.
- Contact form for prospective customer enquiries.

### Administrative functionality
- Administrator login with BCrypt password verification.
- Email-based, time-limited authentication token workflow.
- Token signature validation using HMAC-SHA256.
- Session-based access to the administration dashboard.
- Dashboard displaying the total number of enquiries.
- Enquiry listing with client-side search.
- Logout functionality and session timeout configuration.

### Data and persistence
- MySQL database connectivity through JDBC.
- DAO classes separate database operations from servlet controllers.
- Prepared statements are used for database queries and writes.
- Project listings include review-rating aggregation.

## Technology stack

| Area | Technologies |
|---|---|
| Backend | Java 17, Jakarta Servlets |
| Server-rendered UI | JSP, JSTL |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Data access | JDBC, DAO pattern, PreparedStatement |
| Authentication | BCrypt, email verification, HMAC-SHA256 |
| Email | Jakarta Mail, SMTP |
| Build | Apache Maven |
| Packaging | WAR |
| Deployment tooling | Docker, Apache Tomcat |
| Version control | Git, GitHub |

## Application architecture

The application follows a layered structure:

1. **Presentation layer** – JSP pages render the website and administrative views.
2. **Controller layer** – Java Servlets receive HTTP requests, coordinate application operations, and forward or redirect responses.
3. **Data access layer** – DAO classes encapsulate database queries and persistence operations.
4. **Model layer** – Java model classes represent application data such as administrators, projects, services, reviews, and enquiries.
5. **Utility layer** – Shared components provide database connectivity, email delivery, password verification, and token generation/validation.

### Request flow

```text
Browser
   |
   v
JSP / HTML / CSS / JavaScript
   |
   v
Java Servlet Controllers
   |
   +------> Model classes
   |
   v
DAO / JDBC
   |
   v
MySQL Database
```

## Repository structure

```text
AI_SOLUTIONS/
├── deployment/
│   └── Dockerfile
├── src/
│   └── main/
│       ├── java/
│       │   ├── controller/   # Servlet request handlers
│       │   ├── dao/          # Database access classes
│       │   ├── model/        # Application data models
│       │   └── util/         # Database, email and security utilities
│       └── webapp/
│           ├── admin/        # Login, token verification and dashboard
│           ├── css/          # Application styles
│           ├── WEB-INF/      # Web application configuration
│           └── *.jsp         # Public-facing pages
└── pom.xml                  # Maven project configuration
```

## Running the project locally

### Prerequisites

- JDK 17
- Apache Maven
- MySQL Server or a compatible MySQL database
- Apache Tomcat 10.1 or another Jakarta Servlet 6 compatible container
- SMTP account credentials if email-based administrator verification is to be used

### 1. Clone the repository

```bash
git clone https://github.com/Sheriff12-creator/AI_SOLUTIONS.git
cd AI_SOLUTIONS
```

### 2. Configure the database

Create a MySQL database and provide its connection details through environment-based configuration.

The current database connection utility uses a configured JDBC URL and username, with the database password read from the `DB_PASSWORD` environment variable.

The database schema is not currently included in this repository. The required tables must be created before running the application. The source code references tables including `admins`, `inquiries`, `projects`, `project_reviews`, `services`, and `reviews`.

### 3. Configure application secrets

Configure the database password, SMTP account credentials, and token-signing secret using environment variables or a secure secrets manager. Do not commit credentials, API keys, tokens, or production secrets to source control.

The current source contains credential values that must be rotated and externalised before the application is used in a new environment. Review the security notes below before deployment.

### 4. Build the WAR package

```bash
mvn clean package
```

The Maven build produces a WAR file under:

```text
target/ai-solutions.war
```

### 5. Deploy to Tomcat

Deploy the generated WAR file to a Jakarta Servlet 6 compatible Tomcat installation. Start the server and open the application using the configured local host and deployment context.

> **Deployment compatibility note:** The Dockerfile currently references Tomcat 9, whereas the Maven project uses Jakarta Servlet 6. These versions are not compatible. Update the Docker base image to a compatible Tomcat 10.1 / JDK 17 image before using that Dockerfile for deployment.

## Security considerations

Security-related functionality implemented in the project includes:

- BCrypt password hashing and verification.
- Email-delivered administrator authentication tokens.
- HMAC-SHA256 token signatures.
- Token expiry validation.
- Prepared statements for database operations.
- Session-based administrator access and session timeout configuration.

This is a learning and portfolio project, not a security-audited production financial platform. Before production use, further work is required, including:

- Rotate all credentials that have previously been committed and remove exposed secrets from repository history.
- Load SMTP credentials and the token-signing key from environment variables or a secrets manager.
- Use a strong, independently generated signing key and constant-time signature comparison.
- Add CSRF protection, input validation, output encoding, secure cookie settings, and appropriate security headers.
- Review database connection lifecycle management, error handling, logging, and access controls.
- Add automated unit and integration tests.
- Align the Docker/Tomcat runtime with the Jakarta Servlet version used by the application.

## Testing

The repository currently demonstrates the application implementation. Automated test coverage and a repeatable test suite should be added to validate servlet behaviour, database operations, authentication flows, and form handling.

## Future improvements

- Introduce automated unit and integration testing.
- Add database migration scripts and sample configuration.
- Improve validation and error handling across request handlers.
- Strengthen web security controls and secrets management.
- Refine deployment configuration and continuous integration.
- Expand API integration and service-layer separation.

## Author

**Ofentse Lebani**  
BSc (Hons) Computer Systems Engineering – First Class Honours  
Botswana Accountancy College

GitHub: https://github.com/Sheriff12-creator

---

This project was developed as part of practical software engineering work, applying Java web technologies, database management, authentication concepts, and application deployment.
