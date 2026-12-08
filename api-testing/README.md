# API Testing

## Overview

This section contains API testing activities performed as part of my independent QA Engineering portfolio development.

The objective is to evaluate API functionality, request and response behavior, input validation, error handling, and API integration with a PostgreSQL database.

## Testing Areas

### 1. Postman API Testing

API testing using Postman to evaluate:

- HTTP methods and status codes
- Request payloads
- Response structure and data
- CRUD operations
- Negative and boundary scenarios
- Automated assertions using Postman test scripts

Projects:

- **Task Management API:** Postman testing of a Flask-based Task Management API, covering CRUD operations, negative and boundary scenarios, and database-related API behavior.
- **User API:** JSONPlaceholder practice API testing covering GET and POST operations, including positive and negative scenarios.

### 2. Database Validation and Integration Testing

Integration testing exercises previously performed between the Task Management API and its PostgreSQL database.

The testing covered:

- API and database data consistency
- Update persistence
- Delete persistence
- Invalid API update handling
- Database constraints
- Transaction rollback
- Data integrity after failed operations

The previous exercise recorded nine passed test cases with no failures.

Seven test scenarios are currently documented in the portfolio. The original SQL queries and individual execution evidence are not included in the repository.

Refer to `database-validation/integration-test-cases.md` and `database-validation/execution-report.md` for the documented scenarios and historical execution results.

## Project Structure

```text
api-testing/
├── README.md
├── postman/
│   ├── task-management-api/
│   └── user-api/
└── database-validation/
    ├── README.md
    ├── integration-test-cases.md
    └── execution-report.md
```

## Tools and Technologies

- Postman
- REST API
- HTTP
- JSON
- Python
- PostgreSQL
- SQL

## Documentation and Evidence

Each testing project maintains its own documentation, including test cases, execution reports, and supporting collections or evidence where available.

Historical execution results are distinguished from currently available test evidence to maintain transparency and reproducibility.
