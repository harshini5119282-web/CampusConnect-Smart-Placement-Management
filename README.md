# CampusConnect — Smart Campus Placement Management System

CampusConnect is a full-stack, role-secured university placement management platform built with **Java 17, Spring Boot 3.3, Spring Security (JWT), Spring Data JPA, MySQL 8.0, React, Vite, Tailwind CSS, and Recharts**.

---

## Problem Statement

Colleges often coordinate campus placements through scattered spreadsheets, email threads, and manual eligibility checks—leading to missed deadlines, ineligible applications, duplicate tracking, and limited visibility into placement metrics.

## Project Objectives

- Centralize students, placement officers, and recruiting companies in one platform.
- Automate server-side eligibility verification (CGPA, 10th/12th %, branch, graduation year, active backlogs).
- Enforce secure role-based access control using BCrypt and stateless JWT authentication.
- Provide live, database-backed analytics dashboards and exportable CSV reports.

---

## Main Features

- **Role-Based Portals (Distinct Visual Layouts):**
  - **Student Portal:** Academic profile management, resume upload/download, profile completion meter, searchable opportunities, automatic eligibility checks, application tracking, withdrawal, drives, interviews, and alerts.
  - **Recruiter Hub:** Company profile management, job creation with custom eligibility criteria, applicant review, resume download, shortlisting/selection pipeline, and interview scheduling.
  - **Placement Office (Admin):** Real-time campus KPIs, student account management, company/job approval queues, placement drive scheduling, announcements, Recharts analytics dashboard, and CSV placement report export.
- **Automated Eligibility Checker:** Validates requirements on both display and application submission—returning human-readable failure reasons whenever a student does not qualify.
- **In-App Notification System:** Read/unread alerts for eligible jobs, application status changes, interviews, drives, and announcements.
- **Responsive UI with Light & Dark Mode:** Clean white and navy-blue university SaaS aesthetic across desktop and mobile viewports.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite, JavaScript, Tailwind CSS, React Router DOM, Axios, Recharts, Lucide React |
| **Backend** | Java 17, Spring Boot 3.3.5, Spring Web, Spring Data JPA, Spring Security, JJWT 0.12.6, Bean Validation, Maven |
| **Database** | MySQL 8.0 (Hibernate / JPA, InnoDB normalized schema) |
| **Testing** | JUnit 5, Mockito, Spring Boot Test + MockMvc (H2 in MySQL mode), Vitest + React Testing Library |

---

## Architecture & Database

- Detailed architecture: [`docs/architecture.md`](docs/architecture.md)
- Database schema & ER diagram: [`docs/database-design.md`](docs/database-design.md)
- REST API reference: [`docs/api-documentation.md`](docs/api-documentation.md)

```mermaid
erDiagram
    roles ||--o{ users : assigns
    users ||--o| student_profiles : owns
    users ||--o| recruiter_profiles : owns
    companies ||--o{ recruiter_profiles : employs
    companies ||--o{ job_postings : posts
    job_postings ||--|| job_eligibility : requires
    job_postings ||--o{ applications : receives
    student_profiles ||--o{ applications : submits
    companies ||--o{ recruitment_drives : hosts
    applications ||--o{ interviews : schedules
    users ||--o{ notifications : receives
    users ||--o{ announcements : publishes
```

---

## Project Structure

```text
CampusConnect/
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/java/com/campusconnect/
│       │   ├── config/         # Demo DataInitializer
│       │   ├── controller/     # 12 REST controllers
│       │   ├── dto/            # Request/response Java records
│       │   ├── entity/         # 12 JPA entities + enums
│       │   ├── exception/      # GlobalExceptionHandler & ApiError
│       │   ├── repository/     # 12 Spring Data JPA repositories
│       │   ├── security/       # JWT filter, service, SecurityConfig
│       │   └── service/        # Business logic & eligibility engine
│       ├── main/resources/application.properties
│       └── test/               # JUnit 5, Mockito, MockMvc tests
├── frontend/
│   ├── src/
│   │   ├── components/         # StatCard, StatusBadge, Modal, EmptyState
│   │   ├── context/            # AuthContext, ThemeContext
│   │   ├── layouts/            # Role-styled DashboardLayout
│   │   ├── pages/              # Landing, Auth, Student, Recruiter, Admin
│   │   ├── services/           # Axios API client & interceptors
│   │   ├── test/               # Vitest / RTL tests
│   │   └── utils/              # Formatters & download helpers
│   └── package.json
├── database/
│   ├── schema.sql              # Normalized MySQL 8.0 DDL (12 tables)
│   └── seed.sql                # Optional SQL seed script
├── docs/
│   ├── architecture.md
│   ├── database-design.md
│   └── api-documentation.md
├── .env.example
└── .gitignore
```

---

## Getting Started

### Prerequisites

- Java 17+
- Apache Maven 3.9+ (or open `backend/` in IntelliJ / VS Code with Java Extension Pack)
- Node.js 18+ and npm
- MySQL Server 8.0+

### 1. Database Setup

Create the database and schema using MySQL:

```bash
mysql -u root -p < database/schema.sql
```

*(Optionally, Hibernate also creates/updates tables automatically with `createDatabaseIfNotExist=true` and `spring.jpa.hibernate.ddl-auto=update`.)*

### 2. Environment Configuration

Copy `.env.example` and set your environment variables (never commit real secrets):

```bash
DB_URL=jdbc:mysql://localhost:3306/campusconnect?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
JWT_SECRET=<base64-encoded-256-bit-random-secret>
CORS_ALLOWED_ORIGINS=http://localhost:5173
SEED_DEMO_DATA=true
```

### 3. Run the Backend

```bash
cd backend
mvn spring-boot:run
```

The API runs on `http://localhost:8080`. Health check: `GET http://localhost:8080/api/health`.

### 4. Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. Vite automatically proxies `/api` requests to `http://localhost:8080`.

### Seeded Demo Accounts (Local Dev Only)

When `SEED_DEMO_DATA=true` on an empty database, `DataInitializer` creates sample accounts with BCrypt-hashed passwords:

| Role | Email | Password |
|---|---|---|
| Placement Officer (Admin) | `admin@campusconnect.edu` | `Admin@123` |
| Student | `aarav.sharma@student.edu` | `Student@123` |
| Recruiter | `recruiter@apexcloud.example.com` | `Recruiter@123` |

Set `SEED_DEMO_DATA=false` and rotate `JWT_SECRET` in any deployed environment.

---

## Testing Instructions

### Backend Tests (JUnit 5 + Mockito + Spring Boot MockMvc)

Runs against an isolated H2 in-memory database configured in MySQL compatibility mode:

```bash
cd backend
mvn test
```

Test coverage includes:
- `EligibilityServiceTest` — CGPA, branch, backlog, graduation year, and multi-reason checks.
- `AuthServiceTest` — Student registration, duplicate email rejection, admin self-registration blocking.
- `CampusConnectIntegrationTest` — End-to-end flow: registration → RBAC checks → profile update → job creation → admin approval → eligibility check → application → duplicate rejection → selection & auto-placed flag → analytics & CSV export.

### Frontend Build & Tests

```bash
cd frontend
npm test
npm run build
```

---

## Future Enhancements

- Email/SMTP notifications alongside in-app alerts.
- Multi-campus / multi-tenant college support.
- Bulk CSV student import for placement officers.
- Offer letter PDF generation and digital acceptance tracking.
- Containerized `docker-compose.yml` for one-command local deployment.
#   C a m p u s C o n n e c t - S m a r t - P l a c e m e n t - M a n a g e m e n t  
 