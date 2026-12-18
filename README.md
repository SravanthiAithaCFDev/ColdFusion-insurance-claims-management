# Insurance Claims Management System
### ColdFusion | Model-Glue | ColdSpring | SQL Server

## About This Project

I created this repository to demonstrate my experience
working with enterprise ColdFusion applications in the
insurance domain.

I spent approximately Five years working with insurance
applications, including my experience at Markel Insurance.

During that time, I worked with applications developed
using ColdFusion, Model-Glue, and ColdSpring.

I wanted to recreate a simplified insurance claims
management application using a similar architectural
approach to demonstrate the technologies and development
practices I worked with.

The project focuses on insurance business functionality,
MVC architecture, dependency injection, database
integration, and application maintenance.

All application code and insurance data will be
independently developed for this portfolio.

**Project Status: In Development**

---

## Why I Chose This Project

One of the areas I enjoyed working with in the
insurance domain was claims-related functionality.

Insurance applications involve business rules,
data validation, database interactions, and
different workflows depending on the application
and business requirements.

I wanted this project to demonstrate not only
my ColdFusion development skills but also my
understanding of insurance business processes.

Rather than developing a simple CRUD application,
my goal is to demonstrate how different application
components work together to support claims
management functionality.

---

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Adobe ColdFusion | Backend application development |
| CFML / CFCs | Business logic and application components |
| Model-Glue | MVC architecture and event handling |
| ColdSpring | Dependency injection and component management |
| SQL Server | Database operations |
| HTML / CSS | User interface |
| JavaScript | Client-side interactions |
| Visual Studio Code | Development and troubleshooting |
| Git / GitHub | Version control and documentation |

### ColdFusion Version

I am planning to use ColdFusion 2018 as the
historical target environment for this project.

This reflects the approximate technology period
of my previous insurance application experience.

The exact Model-Glue and ColdSpring framework
versions will be selected and tested before
implementing the application.

The project is intended as a legacy enterprise
architecture demonstration, not as a recommendation
to use these frameworks for new production systems.

---

## Application Architecture

I plan to follow the MVC architecture used
in traditional Model-Glue applications.

The goal is to keep application responsibilities
separated rather than placing business logic
directly inside ColdFusion pages.

### Model-Glue

Model-Glue will manage application events
and coordinate requests between controllers
and views.

For example, when a user requests the
Claims Dashboard, the framework will route
the request to the appropriate controller.

### ColdSpring

ColdSpring will manage dependencies between
ColdFusion Components.

Instead of creating service and data access
objects throughout the application, I plan
to configure these dependencies centrally.

### ColdFusion Components

The application will use CFCs for business
logic and database operations.

For example:

- ClaimController.cfc
- ClaimService.cfc
- ClaimDAO.cfc
- ValidationService.cfc

This approach will help demonstrate how
controllers, services, and data access
components work together.

---

## Planned Application Functionality

### 1. Claims Dashboard

The first module will display fictional
insurance claim records.

Planned functionality includes:

- View existing claims
- Search by claim number
- Filter claims by status
- Open claim details

This module will demonstrate Model-Glue
event handling, ColdSpring service
configuration, and SQL Server integration.

### 2. Claim Registration

This module will allow users to register
a fictional insurance claim.

Planned functionality includes:

- Select an insurance policy
- Enter claim information
- Record date of loss
- Enter claim description
- Validate required fields
- Save the claim record

I plan to handle the validation and
processing logic through CFCs.

### 3. Claim Details

This module will display information
associated with an existing claim.

Information will include:

- Claim number
- Related policy
- Claim status
- Assigned adjuster
- Claim description
- Claim activity

This will demonstrate SQL joins and
passing data between the controller,
service, and presentation layers.

### 4. Claim Status Updates

This module will allow users to update
claim status using simplified business rules.

Example statuses include:

- Open
- Under Review
- Pending Information
- Approved
- Closed

These are demonstration values and do not
represent Markel's actual business rules.

### 5. Claim Assignment

This module will demonstrate assigning
claims to fictional adjusters.

The application will maintain the
relationship between claims and adjusters
using SQL Server.

### 6. Claim Notes and History

This module will maintain selected
claim activities.

Planned functionality includes:

- Adding claim notes
- Viewing claim activity
- Recording status changes
- Tracking modification timestamps

---

## Database Design

I plan to use Microsoft SQL Server
for this application.

The initial database will include:

- Policy
- Claim
- Adjuster
- ClaimNote
- ClaimHistory

I will use this project to demonstrate:

- Database relationships
- Primary and foreign keys
- SQL joins
- Parameterized queries
- Database transactions
- Data validation
- Error handling

---

## Proposed Project Structure

```text
coldfusion-insurance-claims-management/
│
├── README.md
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
│   ├── ClaimDAO.cfc
│   └── ValidationService.cfc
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
│   └── framework-compatibility.md
│
└── tests/
    ├── test-scenarios.md
    └── test-results.md
```

This is the planned structure.

I will update it as the application develops
and the framework configuration is finalized.

---

## My Development Approach

I plan to build the application in smaller
stages rather than implementing all modules
at once.

### Phase 1: Framework Setup

I will start by configuring Model-Glue
and ColdSpring.

The first objective is to verify:

- Application initialization
- Model-Glue event handling
- Controller execution
- ColdSpring dependency injection
- Service component initialization
- View rendering

### Phase 2: Claims Dashboard

Once the framework integration is working,
I will create the database tables and
implement the Claims Dashboard.

### Phase 3: Claim Registration

Next, I will implement claim registration,
validation, and database insert operations.

### Phase 4: Claims Maintenance

I will expand the application with claim
details, status updates, assignment,
and activity tracking.

### Phase 5: Testing and Documentation

After implementing each module, I will
test its functionality and document:

- Problems encountered
- Code changes made
- Test scenarios
- Test results
- Technical lessons learned

---

## Technical Challenges I Want to Explore

One reason I chose this project is to revisit
the framework-based architecture I worked with
earlier in my career.

Some areas I want to explore include:

### Framework Compatibility

Model-Glue and ColdSpring are older frameworks.

I will verify their compatibility with my
selected ColdFusion environment before
building the complete application.

### Dependency Configuration

I want to demonstrate how ColdSpring manages
dependencies between controllers, services,
and data access components.

### Business Logic Separation

I plan to keep claims processing logic
inside service components rather than
placing it directly in presentation pages.

### Database Integration

I will implement database operations using
parameterized queries and appropriate
transaction handling.

### Application Troubleshooting

As development progresses, I will document
actual issues encountered during implementation
and explain how I investigated and resolved them.

---

## Testing

**Current Status: Not Yet Tested**

Testing will begin after the initial
framework setup is implemented.

I plan to test the application locally,
starting with framework initialization
and the Claims Dashboard.

Actual test results will be recorded
after execution.

I will not mark planned functionality
as completed until it has been implemented
and verified.

---

## What I Hope to Demonstrate

Through this project, I want to demonstrate
my experience with:

- Traditional ColdFusion MVC applications
- Model-Glue event-driven architecture
- ColdSpring dependency injection
- Reusable ColdFusion Components
- SQL Server integration
- Insurance business functionality
- Enterprise application maintenance
- Application troubleshooting

I also want to demonstrate how the
architectural patterns used in established
ColdFusion applications can be understood,
maintained, and improved.

---

## About Me

I'm Sravanthi Aitha, an Adobe Certified
ColdFusion Developer with over 14 years
of professional IT experience.

My experience includes enterprise application
development, database integration, application
modernization, and production troubleshooting.

I have approximately seven years of experience
working with insurance business applications.

I enjoy understanding business requirements,
working with established applications, and
finding practical solutions to technical problems.

---

## References

- Model-Glue Framework:
  https://github.com/modelglue/modelglue-framework

- ColdSpring Framework:
  https://github.com/coldspringframework/coldspring1

- Adobe ColdFusion Documentation:
  https://helpx.adobe.com/coldfusion/

---

## Disclaimer

This is an independently developed portfolio project
inspired by my professional experience.

It is not a reproduction of any application
developed for Markel Insurance.

The project will use fictional policies,
claim records, adjusters, and business rules.

No proprietary employer code, confidential
information, or production data is included.

The application is intended for educational
and portfolio demonstration purposes only.
