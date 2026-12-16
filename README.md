# SecureGRC
### Cybersecurity Governance, Risk & Compliance Management Platform

**Govern. Assess. Protect. Comply.**

## Project Overview

SecureGRC is an integrated Cybersecurity Governance, Risk and Compliance (GRC) management platform developed using Java and Spring Boot.

The project aims to centralise organisational cybersecurity governance, risk management, compliance monitoring, audit management and privacy management within a single application.

The platform is designed around three major cybersecurity and regulatory frameworks:

- **ISO/IEC 27001:2022** – Information Security Management Systems.
- **NIST Cybersecurity Framework 2.0** – Cybersecurity risk management.
- **POPIA** – Protection of Personal Information Act (South Africa).

SecureGRC is being developed as a portfolio project to demonstrate practical software development, cybersecurity governance, risk assessment and compliance management skills.

## Project Objectives

The main objectives are to:

- Centralise organisational cybersecurity risk management.
- Identify, assess and monitor information security risks.
- Track compliance with recognised cybersecurity frameworks.
- Manage information security policies and procedures.
- Maintain an audit trail of important system activities.
- Manage audit findings and corrective actions.
- Monitor privacy-related risks and POPIA requirements.
- Generate management dashboards and compliance reports.

## Core Modules

The planned application consists of the following modules:

| Module | Description |
|---|---|
| Authentication & User Management | Secure authentication and role-based access control. |
| Governance Management | Information security policies, approvals and reviews. |
| Risk Management | Risk registers, risk scoring and treatment plans. |
| Compliance Management | Framework requirements, security controls and assessments. |
| Audit Management | Audit planning, findings and corrective actions. |
| Incident Management | Security incident registration and tracking. |
| Privacy Management | POPIA-related processing activities and privacy assessments. |
| Evidence Management | Supporting documents and compliance evidence. |
| Dashboard & Reporting | Risk analytics, compliance summaries and reports. |

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot | Backend application framework |
| Spring Security | Authentication and authorisation |
| Spring Data JPA | Database interaction |
| PostgreSQL | Relational database |
| Maven | Dependency and build management |
| Thymeleaf | Server-side frontend rendering |
| HTML5 & CSS3 | Frontend structure and styling |
| Bootstrap | Responsive user interface |
| JavaScript | Frontend functionality |
| JUnit 5 & Mockito | Application testing |
| Git & GitHub | Version control |

## Cybersecurity Frameworks

### 1. ISO/IEC 27001:2022

Used as a reference for information security governance, risk management, security controls and Information Security Management System (ISMS) practices.

### 2. NIST Cybersecurity Framework 2.0

The application will incorporate the six NIST CSF functions:

- Govern
- Identify
- Protect
- Detect
- Respond
- Recover

### 3. Protection of Personal Information Act (POPIA)

The platform will support privacy compliance management through personal information processing records, security safeguards, privacy risk assessments and security compromise tracking.

## Risk Management Methodology

SecureGRC will use a 5 × 5 risk assessment matrix.

**Risk Score = Likelihood × Impact**

| Score | Risk Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

The system will support inherent risk assessments, control effectiveness evaluations, residual risk assessments and risk treatment plans.

## Security Features

Security is a core consideration throughout the development lifecycle.

Planned security measures include:

- Secure password hashing.
- Role-Based Access Control (RBAC).
- Input validation and sanitisation.
- CSRF protection.
- Protection against SQL injection.
- XSS prevention.
- Secure session management.
- Evidence upload validation.
- Application activity logging.
- Secure configuration and secrets management.

## Project Architecture

SecureGRC follows a modular monolithic architecture using Spring Boot.

The application separates responsibilities into controllers, services, repositories, entities and data transfer objects (DTOs).

This approach promotes maintainability, scalability and separation of concerns.

## Development Roadmap

The project will be developed incrementally:

- [ ] Phase 1: Development environment and project setup.
- [ ] Phase 2: Authentication and user management.
- [ ] Phase 3: Cybersecurity risk management.
- [ ] Phase 4: Compliance management.
- [ ] Phase 5: Governance and evidence management.
- [ ] Phase 6: Audit, incident and privacy management.
- [ ] Phase 7: Dashboard and reporting.
- [ ] Phase 8: Security testing, documentation and deployment.

## Project Status

**Status:** In Development

SecureGRC is currently in its initial development and architecture phase. Features listed in this README represent the planned scope and will be updated as implementation progresses.

## Learning Outcomes

This project aims to demonstrate practical experience in:

- Java object-oriented programming.
- Spring Boot application development.
- Relational database design and SQL.
- Secure application development.
- Cybersecurity governance and risk management.
- Compliance framework mapping.
- Security control assessments.
- Software testing and vulnerability management.
- Version control and technical documentation.

## Disclaimer

SecureGRC is an educational and portfolio development project. It is not an officially certified compliance platform and does not independently guarantee compliance with ISO/IEC 27001, NIST CSF or POPIA.

Framework and regulatory references are used for learning and demonstration purposes.

## Author

Developed as a cybersecurity and software engineering portfolio project.

**Project:** SecureGRC  
**Primary Language:** Java  
**Backend Framework:** Spring Boot  
**Database:** PostgreSQL

---

**Govern. Assess. Protect. Comply.**
