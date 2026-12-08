# QA Engineering Portfolio

A practical portfolio documenting my hands-on learning and project work in Software Quality Assurance, including manual testing, API and database testing, test automation, and security testing.

## Testing Disciplines

### 1. Manual Testing

- Test planning and test case design
- Functional testing
- Positive and negative testing
- Exploratory testing
- Defect identification and reporting

**[Explore Manual Testing Portfolio](manual-testing/README.md)**

### 2. API and Database Testing

- REST API testing with Postman
- HTTP methods and status code validation
- CRUD testing
- SQL and PostgreSQL validation
- API and database integration testing

**[Explore API Testing Portfolio](api-testing/README.md)**

### 3. Test Automation

- Python and Pytest
- Playwright browser automation
- Pytest fixtures and parameterization
- Browser context isolation
- UI login testing
- API authorization testing
- Allure test reporting

**[Explore Playwright Automation](automation/playwright/)**

### 4. Security Testing

- Authentication and authorization testing
- Access control validation
- Insecure Direct Object Reference (IDOR) testing
- Input validation testing
- Positive and negative security test scenarios
- Regression testing after security remediation

**Explore Security Testing:**

- [Authorization Testing](security-testing/authorization/README.md)
- [IDOR Testing](security-testing/idor/README.md)
- [Input Validation Testing](security-testing/input-validation/README.md)

## Technology Stack

- Python
- Pytest
- Playwright
- Allure
- Postman
- PostgreSQL
- SQL
- Git and GitHub
- Markdown

## Selected Automation Coverage

The Playwright automation project includes test coverage for:

- UI login scenarios, including valid, invalid, and locked-out users
- Browser context isolation
- API authorization, including access control between users and unauthenticated access

Allure is used to generate test execution reports.

Test results are documented separately within the relevant project materials. Counts are not combined here to avoid presenting results from different suites as a single execution.

## Security Testing Coverage

The security testing section documents practical testing activities across three areas:

- **Authorization:** Verifying that authenticated users can access their own resources while unauthorized access is rejected.
- **IDOR:** Demonstrating an insecure direct object reference scenario and validating the effectiveness of the ownership-check remediation.
- **Input Validation:** Testing nonexistent resources and invalid account ID formats to verify expected API responses.

Each area includes its own README, test cases, and execution report. Historical vulnerability demonstrations are distinguished from current regression test results.

## Repository Structure

```text
qa-engineering-portfolio/
├── manual-testing/
│   ├── README.md
│   ├── reports/
│   └── sauce-demo/
│       ├── README.md
│       ├── test-plan.md
│       ├── exploratory-testing.md
│       ├── test-cases/
│       └── bug-reports/
├── api-testing/
│   ├── README.md
│   ├── database-validation/
│   │   ├── README.md
│   │   ├── integration-test-cases.md
│   │   └── execution-report.md
│   └── postman/
│       ├── task-management-api/
│       └── user-api/
├── automation/
│   └── playwright/
│       ├── requirements.txt
│       ├── app/
│       ├── scripts/
│       └── tests/
├── security-testing/
│   ├── authorization/
│   │   ├── README.md
│   │   ├── test-cases.md
│   │   └── execution-report.md
│   ├── idor/
│   │   ├── README.md
│   │   ├── test-cases.md
│   │   └── execution-report.md
│   └── input-validation/
│       ├── README.md
│       ├── test-cases.md
│       └── execution-report.md
└── README.md
```

## Project Purpose

This repository demonstrates practical QA skills through test planning, test execution, automation, defect documentation, security testing, and validation of application behavior.

All testing activities are performed on intentionally created projects or authorized testing environments.

## Status

This portfolio is actively maintained as new testing skills and practical projects are completed.
