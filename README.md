# Insurance Claims Management System
### Legacy ColdFusion MVC Architecture | Model-Glue | ColdSpring | SQL Server

## Project Overview

This project demonstrates enterprise application development
using traditional Adobe ColdFusion frameworks and insurance
business processes.

The project is inspired by my professional experience working
with insurance applications at Markel Insurance, where I
worked with Model-Glue and ColdSpring frameworks.

The objective is to demonstrate how insurance claims
functionality can be implemented using Model-Glue MVC
architecture, ColdSpring dependency injection, ColdFusion
Components (CFCs), and Microsoft SQL Server.

The application will model a simplified insurance claims
management workflow using fictional policies, claims,
adjusters, and claim activity records.

**Project Status:** In Development

**Target Environment:** Adobe ColdFusion 2018
(Historical development demonstration)

**Frameworks:** Model-Glue and ColdSpring

> The exact framework versions and their compatibility with
> ColdFusion 2018 will be verified before implementation.

---

## Professional Background

I am an Adobe Certified ColdFusion Developer with over
14 years of professional IT experience, including
approximately Five years working with insurance
business applications.

My experience includes:

- Enterprise ColdFusion application development
- Insurance business process understanding
- Claims-related application functionality
- Application maintenance and enhancement
- Database-driven application development
- Model-Glue MVC framework
- ColdSpring dependency injection
- Production troubleshooting
- Collaboration with developers, testers, and business teams

This project provides an independently developed
demonstration of the architectural patterns and technical
concepts encountered in enterprise insurance applications.

---

## Business Problem

Insurance companies need applications to manage claims
throughout their lifecycle, from initial registration
through investigation, review, and resolution.

Claims management applications support activities such as:

- Registering insurance claims
- Associating claims with policies
- Assigning claims to adjusters
- Tracking claim statuses
- Maintaining claim notes
- Recording claim activity history
- Searching and retrieving claim information

This project models these processes using simplified,
fictional business rules.

It does not reproduce Markel's internal business logic
or proprietary claims management systems.

---

## Project Objectives

### Business Objectives

- Demonstrate insurance claims registration.
- Maintain fictional policy and claim records.
- Support claim searches and filtering.
- Track claim status changes.
- Demonstrate claim assignment.
- Maintain claim notes and activity history.
- Illustrate insurance business-rule validation.

### Technical Objectives

- Demonstrate traditional ColdFusion MVC architecture.
- Implement Model-Glue event handling and controllers.
- Use ColdSpring for dependency injection.
- Develop reusable ColdFusion Components.
- Separate presentation, business logic, and data access.
- Integrate the application with Microsoft SQL Server.
- Implement parameterized database queries.
- Demonstrate application validation and error handling.
- Document testing and troubleshooting practices.

---

# Technology Stack

| Category | Technology |
|----------|------------|
| Application Server | Adobe ColdFusion 2018 (Target) |
| Programming Language | CFML |
| MVC Framework | Model-Glue |
| Dependency Injection | ColdSpring |
| Business Components | ColdFusion Components (CFCs) |
| Database | Microsoft SQL Server |
| Frontend | HTML5, CSS3, JavaScript |
| Development Tools | Visual Studio Code |
| Version Control | Git / GitHub |
| Testing | Manual Functional Testing |

### Why Use Legacy Frameworks?

This project intentionally focuses on traditional
enterprise ColdFusion application architecture.

The purpose is to demonstrate experience with
framework-based legacy applications rather than
recommend these frameworks for new production systems.

Model-Glue will be used to illustrate MVC design,
event-driven request handling, and controllers.

ColdSpring will be used to demonstrate dependency
injection and component management.

The project will also document any compatibility
issues encountered when running the selected
framework versions in ColdFusion 2018.

---

# Application Architecture

The proposed application will follow a layered
MVC architecture.

## 1. Presentation Layer

**Technologies:** ColdFusion views, HTML, CSS, JavaScript

Responsibilities:

- Present claims information.
- Display claim registration forms.
- Render claim details.
- Provide search and filtering.
- Display validation messages.

## 2. Controller Layer

**Technology:** Model-Glue

Responsibilities:

- Handle application events.
- Coordinate user requests.
- Invoke business services.
- Prepare data for presentation.
- Control application navigation.

## 3. Business Logic Layer

**Technology:** ColdFusion Components (CFCs)

Examples:

- ClaimService.cfc
- PolicyService.cfc
- ValidationService.cfc

Responsibilities:

- Validate claims information.
- Apply simplified business rules.
- Process claim registration.
- Manage claim status changes.
- Coordinate claim-related operations.

## 4. Dependency Injection Layer

**Technology:** ColdSpring

Responsibilities:

- Configure application services.
- Manage CFC dependencies.
- Inject required components.
- Reduce tight coupling between application layers.

For example:

ClaimController uses ClaimService.

ClaimService uses ClaimDAO.

ColdSpring will manage the required dependencies
based on the framework configuration.

## 5. Data Access Layer

**Technology:** ColdFusion Components and SQL Server

Examples:

- ClaimDAO.cfc
- PolicyDAO.cfc
- AdjusterDAO.cfc

Responsibilities:

- Retrieve claim information.
- Insert new claims.
- Update claim records.
- Execute parameterized queries.
- Manage database transactions.

---

# Planned Application Modules

## Module 1: Claims Dashboard

Displays fictional insurance claims in a
centralized dashboard.

### Features

- View registered claims.
- Search by claim number.
- Filter claims by status.
- View associated policy information.
- Navigate to claim details.

### Technical Demonstrations

- Model-Glue controller events
- ColdSpring service injection
- ColdFusion queries
- SQL Server data retrieval
- Dynamic ColdFusion views

---

## Module 2: Claim Registration

Allows users to register new fictional claims.

### Features

- Enter claim information.
- Select an existing policy.
- Record date of loss.
- Enter claim description.
- Validate required fields.
- Save claim information.

### Technical Demonstrations

- ColdFusion form processing
- Server-side validation
- ClaimService business logic
- ClaimDAO database operations
- SQL transactions
- Error handling

---

## Module 3: Claim Details

Displays information associated with
an existing claim.

### Features

- Claim number
- Policy information
- Date of loss
- Claim status
- Assigned adjuster
- Claim description
- Claim activity

### Technical Demonstrations

- Controller-to-service communication
- Database joins
- CFC methods
- Dynamic view rendering

---

## Module 4: Claim Assignment

Demonstrates assigning claims to fictional adjusters.

### Features

- Assign an adjuster to a claim.
- Update an existing assignment.
- View assigned claims.
- Track assignment changes.

### Technical Demonstrations

- Model-Glue events
- Service-layer business logic
- ColdSpring dependency management
- Database updates
- Data validation

---

## Module 5: Claim Status Management

Demonstrates claim status updates.

### Sample Statuses

- Open
- Under Review
- Pending Information
- Approved
- Closed

These statuses are fictional demonstration values
and are not intended to represent insurer-specific rules.

### Technical Demonstrations

- Form processing
- Business-rule validation
- SQL updates
- Database transactions
- Error handling

---

## Module 6: Claim Notes and Activity History

Maintains fictional claim notes and activity records.

### Features

- Add claim notes.
- View claim notes.
- Record status changes.
- Track selected claim updates.
- Display activity history.

### Technical Demonstrations

- Relational database design
- CFC-based business logic
- Database transactions
- Data integrity
- Audit-history concepts

---

# Database Design

The application will use Microsoft SQL Server.

## Planned Tables

### Policy

Stores fictional insurance policy information.

### Claim

Stores claim information and its relationship
to an insurance policy.

### Adjuster

Stores fictional adjuster information.

### ClaimNote

Stores notes associated with individual claims.

### ClaimHistory

Stores selected claim activity and status changes.

## Database Development Concepts

- Primary keys
- Foreign keys
- Referential integrity
- SQL joins
- Parameterized queries using cfqueryparam
- Stored procedures where appropriate
- Transactions
- Exception handling

---

# Proposed Repository Structure

```text
coldfusion-insurance-claims-management/
│
├── README.md
│
├── Application.cfc
├── index.cfm
│
├── config/
│   ├── ModelGlue.xml
│   └── ColdSpring.xml
│
├── controllers/
│   └── ClaimController.cfc
│
├── model/
│   ├── ClaimService.cfc
│   ├── PolicyService.cfc
│   ├── ValidationService.cfc
│   ├── ClaimDAO.cfc
│   └── PolicyDAO.cfc
│
├── views/
│   └── claims/
│       ├── dashboard.cfm
│       ├── create.cfm
│       ├── details.cfm
│       └── update.cfm
│
├── database/
│   ├── schema.sql
│   └── sample-data.sql
│
├── docs/
│   ├── architecture.md
│   ├── business-rules.md
│   └── framework-compatibility.md
│
├── tests/
│   ├── test-scenarios.md
│   └── test-results.md
│
└── framework/
    └── README.md
```

The folder structure is provisional and will be
adjusted after verifying the Model-Glue and ColdSpring
versions selected for the demonstration.

Framework dependencies will be documented separately,
including their versions and licensing requirements.

---

# Framework Compatibility Assessment

Before implementing the complete claims application,
the selected framework versions will be evaluated
in the target ColdFusion environment.

## Compatibility Verification

1. Identify the Model-Glue version.
2. Identify the ColdSpring version.
3. Review available framework documentation.
4. Configure a local development environment.
5. Test Model-Glue application initialization.
6. Test ColdSpring dependency injection.
7. Verify controller and service interactions.
8. Document compatibility issues and resolutions.

### Verification Status

**Status: Not Yet Tested**

Compatibility and successful execution will be
reported only after local verification.

If compatibility issues prevent execution,
the findings will be documented as part of
the legacy framework assessment.

---

# Development Roadmap

## Phase 1: Framework Proof of Concept

- Set up the selected ColdFusion environment.
- Configure Model-Glue.
- Configure ColdSpring.
- Create a basic controller.
- Create a sample service CFC.
- Create a basic view.
- Verify dependency injection and event handling.

**Status:** Planned

## Phase 2: Claims Dashboard

- Create database tables.
- Add fictional sample records.
- Configure SQL Server connectivity.
- Build ClaimService and ClaimDAO.
- Implement claims listing.
- Add search and filtering.

**Status:** Planned

## Phase 3: Claim Registration

- Build the registration form.
- Implement form validation.
- Create service-layer processing.
- Insert claim records.
- Handle database errors.

**Status:** Planned

## Phase 4: Claims Maintenance

- Add claim details.
- Implement claim status updates.
- Support claim assignments.
- Track selected claim activities.

**Status:** Planned

## Phase 5: Testing and Documentation

- Prepare functional test scenarios.
- Test application modules.
- Document framework compatibility.
- Record actual test results.
- Update the project README.

**Status:** Planned

---

# Testing Strategy

Testing will be performed in an isolated
local development environment.

### Planned Test Scenarios

- Application initialization
- Model-Glue event handling
- ColdSpring dependency injection
- SQL Server connectivity
- Claims Dashboard functionality
- Claim Registration
- Required-field validation
- Claim details retrieval
- Claim status updates
- Claim assignment
- Error handling
- Claim activity tracking

Test outcomes will be documented only after
the scenarios have been executed.

---

# Security and Development Considerations

The project will demonstrate:

- Server-side input validation
- SQL injection prevention using cfqueryparam
- Context-appropriate output encoding
- Exception handling
- Database transaction management
- Separation of application responsibilities
- Secure handling of database configuration
- Avoiding sensitive information disclosure

This is an educational implementation
and is not intended for production deployment.

---

# Known Limitations

- ColdFusion 2018 is a legacy application platform.
- Framework compatibility has not yet been verified.
- The application is intended for local demonstration.
- The sample workflow does not implement every
  insurance claims processing requirement.
- Authentication and authorization are not yet implemented.
- No real insurance customer data will be used.
- No production readiness or regulatory compliance
  claims are made.

---

# About the Developer

**Sravanthi Aitha**

Adobe Certified ColdFusion Developer

Professional Scrum Master (PSM I)

14+ Years of IT Experience

Approximately 7 Years of Insurance-Domain Experience

### Technical Expertise

- Adobe ColdFusion / CFML
- ColdFusion Components
- Model-Glue MVC
- ColdSpring Dependency Injection
- Microsoft SQL Server
- Oracle
- JavaScript, HTML, CSS
- REST API Integration
- Enterprise Application Maintenance
- Application Modernization
- Production Troubleshooting

---

# Related Portfolio Projects

My other GitHub portfolio projects demonstrate:

- ColdFusion Application Migration to 2023
- Legacy Flash Navigation Modernization
- ColdFusion REST API Integration

These projects complement this historical
enterprise application architecture demonstration.

---

# References

- Model-Glue Framework:
  https://github.com/modelglue

- ColdSpring Framework:
  https://github.com/coldspringframework

- Adobe ColdFusion Documentation:
  https://helpx.adobe.com/coldfusion/

---

# Disclaimer

This repository contains independently developed
educational and technical portfolio examples
inspired by professional experience.

It does not reproduce Markel Insurance's
proprietary application code, internal architecture,
business rules, confidential documentation,
or production data.

All policy information, claim records, adjusters,
and business scenarios are fictional.

The application is not intended for processing
actual insurance claims.
