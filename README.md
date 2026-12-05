# 📧 Mirats Insights Email System: Transactional Email API

> **A Spring Boot REST API that sends branded HTML emails for Mirats Insights' main business flows: supplier bid requests (RFQs) for survey projects, monthly salary slips, and new-employee onboarding. Internal apps send one JSON request, and the service fills a responsive HTML template and delivers it over Gmail SMTP (SSL).**

![Java](https://img.shields.io/badge/Java-18-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.2-6DB33F?logo=springboot&logoColor=white)
![JavaMail](https://img.shields.io/badge/JavaMail-SMTP%20SSL%20465-EA4335?logo=gmail&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?logo=apachemaven&logoColor=white)
![GCP](https://img.shields.io/badge/Google%20App%20Engine-flex-4285F4?logo=googlecloud&logoColor=white)

| | |
|---|---|
| **Owner** | Vaibhav Masaye |
| **Organisation** | Mirats Insights (market research) |
| **Base path** | `/api/v1` · default port `9090` |
| **Deploy target** | Google App Engine flexible (`app.yaml`) |

---

## 📑 Contents

1. [Problem](#1-problem-statement) · 2. [Goals](#2-goals-and-non-goals) · 3. [Users](#3-users-and-email-types) · 4. [Features](#4-features) · 5. [Architecture](#5-system-architecture) · 6. [Working logic](#6-working-logic) · 7. [Templates](#7-email-templates) · 8. [API](#8-api-reference) · 9. [Data contracts](#9-request-data-contracts) · 10. [Requirements](#10-requirements) · 11. [Security](#11-security-notes) · 12. [Tech stack](#12-tech-stack) · 13. [Structure](#13-project-structure) · 14. [Setup](#14-getting-started) · 15. [Deployment](#15-deployment) · 16. [Roadmap](#16-known-issues-and-roadmap)

---

## 1. Problem statement

Mirats Insights runs survey projects with many panel **suppliers** and a growing internal team. Three kinds of email were being written by hand:

1. **Bid requests to suppliers**: order ID, sales manager, study type, devices, target audience and a quote table to fill in.
2. **Monthly salary slips** for each employee.
3. **Welcome / onboarding emails** with joining details and first login credentials.

Hand-written emails were slow, inconsistent in branding, and error-prone (wrong figures, missing fields).

**Outcome:** one email microservice. Internal tools (the supplier portal, the HR suite) call it with structured data and get a consistent, mobile-friendly HTML email delivered within seconds.

## 2. Goals and non-goals

| ✅ Goals | 🚫 Non-goals |
|---|---|
| One endpoint per business email type | Marketing campaigns / newsletters |
| Responsive, branded HTML templates | Open and click tracking |
| Multiple recipients per request | Email queue with retries (planned) |
| Simple JSON contract for internal apps | Inbound email parsing |
| Easy cloud deploy (App Engine) | Template editor UI |

## 3. Users and email types

| Caller | Email | Recipient | Endpoint |
|---|---|---|---|
| Sales team / supplier portal | **Bid request (RFQ)** for a survey project | Panel supplier contacts | `POST /api/v1/sendemail` |
| HR / payroll | **Salary slip** for a month | Employee | `POST /api/v1/salaryslip` |
| HR onboarding | **Welcome / onboarding** with joining details and credentials | New employee | `POST /api/v1/emplyeeOnbording` |

```mermaid
journey
    title Supplier bid request
    section Sales manager
      Create project in portal: 4: Sales
      Pick suppliers + fill audience and quotas: 4: Sales
      Click "Send bid": 5: Sales
    section Email API
      Render RFQ template: 5: API
      Send through SMTP: 5: API
    section Supplier
      Receive email with order details + table: 5: Supplier
      Reply with price, feasibility, field time: 4: Supplier
```

## 4. Features

| Area | Feature |
|---|---|
| 📨 Bid request (RFQ) | Order ID, sales manager, study type, survey type, allowed devices, target-audience box with screening criteria, dynamic HTML quote table (`tabledata`), free-text description, quote instructions, supplier-portal link |
| 💰 Salary slip | Subject "Employee Pay slip for the month of …", employee name, **"View Salary Slip" button linking to the payslip file** (`salarySlip` URL), HR/admin signature block |
| 👋 Onboarding | Subject "Welcome To Mirats Insights", personal details, date of joining, team, department, position, employee type, shift, work location, login credentials, HR contact (email, Skype, profile) |
| 🎨 Templates | Inline CSS, Roboto/Poppins fonts, zebra-striped tables, mobile breakpoint at 600px |
| 👥 Recipients | Comma-separated `toEmails` parsed with `InternetAddress.parse` |
| 🔐 SMTP | Gmail SMTP, port 465, SSL, authenticated session |
| 🌍 Unicode | UTF-8 content (works with Hindi text) |
| 🔓 CORS | Open to internal frontends (`@CrossOrigin("*")`) |

## 5. System architecture

```mermaid
flowchart LR
    subgraph Callers["Internal apps"]
        SP["Supplier / bid portal"]
        HR["HR suite"]
        PY["Payroll tool"]
    end

    subgraph API["Spring Boot email API · :9090 · /api/v1"]
        C["EmailController<br/>/sendemail · /salaryslip · /emplyeeOnbording · /welcome"]
        S["EmailService<br/>template builder + JavaMail"]
        M["Models<br/>EmailRequest · SalarySlip · EmplyeeOnbording"]
    end

    SP -->|JSON| C
    HR -->|JSON| C
    PY -->|JSON| C
    C --> M
    C --> S
    S -->|SMTP SSL :465| G["Gmail / Google Workspace SMTP"]
    G --> R1["📬 Suppliers"]
    G --> R2["📬 Employees"]
```

## 6. Working logic

### 6.1 Request to delivered email

```mermaid
sequenceDiagram
    autonumber
    participant App as Internal app
    participant C as EmailController
    participant S as EmailService
    participant J as JavaMail Session
    participant SMTP as smtp.gmail.com:465

    App->>C: POST /api/v1/sendemail (JSON EmailRequest)
    C->>S: sendEmail(fields…)
    S->>S: SMTP properties (host, port 465, SSL, auth)
    S->>J: Session.getInstance(props, Authenticator(from, password))
    S->>S: MimeMessage: from, to (parsed list), subject
    S->>S: build HTML: header → order details → audience → table → description → quote note → footer
    S->>SMTP: Transport.send(message)
    SMTP-->>S: accepted
    S-->>C: true / false
    C-->>App: 200 "mail is sent successfully"
```

### 6.2 Which template is used

```mermaid
flowchart TD
    R["Incoming POST"] --> P{"Path"}
    P -- /sendemail --> T1["RFQ template<br/>order + audience + quote table"]
    P -- /salaryslip --> T2["Salary slip template<br/>month + employee + payslip link + HR signature"]
    P -- /emplyeeOnbording --> T3["Welcome template<br/>joining details + credentials + HR contact"]
    T1 & T2 & T3 --> SEND["JavaMail → SMTP"]
```

### 6.3 Anatomy of the RFQ email

```mermaid
flowchart TB
    A["Hi {bid_contact_name}, new project — please quote"] --> B["Order details row<br/>Order ID · Sales Manager · Study Type · Survey Type · Devices"]
    B --> C["Target audience box<br/>{target_audience} + screening rules"]
    C --> D["Project table<br/>{tabledata} (HTML table from caller)"]
    D --> E["{description}"]
    E --> F["Quote instructions<br/>reply-to + cc vendors@ · sales manager email · supplier portal link"]
    F --> G["Footer: Best Regards + signature"]
```

## 7. Email templates

| Template | Subject | Key sections |
|---|---|---|
| RFQ / bid request | Caller-supplied `subject` | Greeting, order details grid, target audience, quote table, description, quote instructions, footer |
| Salary slip | `Employee Pay slip for the month of {payslipMonth}` | Greeting, "View Salary Slip" button (link), admin signature (name, position, department, phone, team, email) |
| Onboarding | `Welcome To Mirats Insights` | Welcome message, employee details, login credentials, HR contact card |

All templates use inline CSS so they render consistently in Gmail, Outlook and mobile clients. Tables have a dark header (`#333333`), zebra rows and hover highlighting.

## 8. API reference

Base: `http://localhost:9090/api/v1`

| Method | Path | Body | Response |
|---|---|---|---|
| GET | `/welcome` | — | `"hello this is my email api"` |
| POST | `/sendemail` | `EmailRequest` | `200 "mail is sent successfully"` |
| POST | `/salaryslip` | `SalarySlip` | `200 "mail is sent successfully"` |
| POST | `/emplyeeOnbording` | `EmplyeeOnbording` | `200 "mail is sent successfully"` |

```bash
curl -X POST http://localhost:9090/api/v1/salaryslip \
  -H 'Content-Type: application/json' \
  -d '{
    "fromEmail": "hr@company.com",
    "toEmails": "employee@company.com",
    "password": "<app-password>",
    "payslipMonth": "November 2025",
    "empName": "Asha", "empLastname": "Patil",
    "adminName": "HR Team", "adminPosition": "HR Manager",
    "adminDept": "Human Resources", "adminPhoneno": "+91-…",
    "adminTeamname": "People Ops", "adminEmail": "hr@company.com",
    "salarySlip": "https://static.miratsapiservices.com/api/v1/documents/file/payslips/2025-11/asha.pdf"
  }'
```

## 9. Request data contracts

```mermaid
classDiagram
    class EmailRequest {
        fromEmail, toEmails, password
        subject, bid_contact_name
        order_id, type, survey_type, device_compatibility
        target_audience, tabledata, description
        sales_basicinfo_firstname, sales_basicinfo_lastname, sales_basicinfo_email
        toEmailName, toSupplierName, toSupplierID, emailSentBy
        basicinfo_*, work_details_*
    }
    class SalarySlip {
        fromEmail, toEmails, password
        payslipMonth, empName, empLastname
        adminName, adminPosition, adminDept
        adminPhoneno, adminTeamname, adminEmail
        salarySlip
    }
    class EmplyeeOnbording {
        fromEmail, toEmails, password
        firstName, lastName, dob, gender, phoneNo
        doj, teamName, department, position
        employeeType, shift, workLocation
        empPassword
        hrName, hrEmail, hrSkype, hrProfile
    }
```

## 10. Requirements

| ID | Requirement | Status |
|---|---|:---:|
| R1 | Send RFQ emails with order details and a quote table | ✅ |
| R2 | Send monthly salary slips | ✅ |
| R3 | Send onboarding emails | ✅ |
| R4 | Multiple recipients per email | ✅ |
| R5 | Responsive, branded HTML | ✅ |
| R6 | Store SMTP credentials on the server, not in requests | ⏳ |
| R7 | Return the real send result (success / failure) | ⏳ |
| R8 | Queue + retries for failed sends | ⏳ |
| R9 | Attach the payslip PDF instead of linking to it | ⏳ |

**Non-functional:** stateless and horizontally scalable; send time depends on SMTP (usually 1–3 s); UTF-8 throughout.

## 11. Security notes

| Current behaviour | Risk | Recommended fix |
|---|---|---|
| SMTP `password` is sent in each request body | Credentials move across the network and may be logged | Keep SMTP credentials in server config / Secret Manager; callers send only content |
| Controller prints whole requests (`System.out.println`) | Passwords and salary data end up in logs | Log only IDs; mask sensitive fields |
| `session.setDebug(true)` | SMTP conversation in logs | Turn off in production |
| `@CrossOrigin("*")` and no auth | Anyone who finds the URL can send email | API-key / JWT auth; restrict origins |
| Onboarding email contains a plain-text password | Credential exposure | Send a one-time set-password link instead |
| Caller HTML (`tabledata`, `description`) inserted directly | HTML injection | Sanitise, or render from structured data |

## 12. Tech stack

| Concern | Technology |
|---|---|
| Language / framework | Java 18, Spring Boot 2.7.2 (Web) |
| Mail | `javax.mail` + `spring-boot-starter-mail` |
| HTTP client | Apache HttpClient |
| Build | Maven (`mvnw`) |
| Hosting | Google App Engine flexible (`runtime: java`, `env: flex`) |

## 13. Project structure

```text
src/main/java/com/email/emailapi/
├── EmailapiApplication.java      Spring Boot entry point
├── Controller/EmailController.java
│                                 /welcome, /sendemail, /salaryslip, /emplyeeOnbording
├── Service/EmailService.java     SMTP session + 3 HTML templates
└── model/                        EmailRequest, SalarySlip, EmplyeeOnbording
src/main/resources/application.properties   server.port=9090
app.yaml                          App Engine flex config
pom.xml · mvnw
```

## 14. Getting started

**Prerequisites:** JDK 18, Maven (or `./mvnw`), and an SMTP account. For Gmail, use an **app password** with 2-step verification turned on.

```bash
git clone https://github.com/vaibhavmasaye/MiratsInsights_Email.git
cd MiratsInsights_Email
./mvnw spring-boot:run            # http://localhost:9090/api/v1/welcome
./mvnw clean package              # target/emailapi-*.jar
java -jar target/emailapi-*.jar
```

## 15. Deployment

```mermaid
flowchart LR
    Dev["./mvnw package"] --> GAE["gcloud app deploy<br/>(app.yaml · Java flex)"]
    GAE --> URL["https://<project>.appspot.com/api/v1"]
    URL --> Apps["Supplier portal · HR suite"]
```

```bash
gcloud app deploy app.yaml
```

## 16. Known issues and roadmap

| Item | Plan |
|---|---|
| Controller always returns success | Return 500 when `Transport.send` fails |
| HTML templates are Java string concatenation | Move to Thymeleaf templates in `resources/templates` |
| Endpoint spelling `/emplyeeOnbording` | Add `/employee-onboarding` alias; deprecate the old path |
| Long parameter lists in service methods | Pass the request DTO directly |
| Synchronous sending | Async queue (Spring `@Async` / Pub/Sub) with retries |
| No tests | Unit tests with GreenMail SMTP mock |

```mermaid
timeline
    title Roadmap
    Now : RFQ, salary slip and onboarding emails over SMTP
    Next : Server-side credentials, auth, real send status, Thymeleaf templates
    Later : Queue + retries, payslip PDF attachments, delivery tracking
```
