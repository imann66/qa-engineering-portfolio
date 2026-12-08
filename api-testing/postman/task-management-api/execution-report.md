# Task Management API – Execution Report

## 1. Project Overview

**Project:** Task Management API Testing
**API:** DevOps Python Flask API
**Base URL:** `http://localhost:5000`
**Testing Tool:** Postman
**Execution Date:** December 8, 2026
**Testing Type:** API Functional Testing, Negative Testing, Boundary Testing, and Database-Related API Validation

## 2. Test Scope

The Postman collection contains 18 requests across three test areas:

| Test Area                 | Requests | Description                                                                                   |
| ------------------------- | -------: | --------------------------------------------------------------------------------------------- |
| End-to-End CRUD Workflow  |        6 | Create, retrieve, update, verify, delete, and verify deletion                                 |
| Negative & Boundary Tests |        7 | Invalid inputs, boundary validation, nonexistent resources, and malformed JSON                |
| Database Testing          |        5 | API data consistency, update validation, task creation, deletion, and invalid update handling |
| **Total**                 |   **18** |                                                                                               |

## 3. Test Environment

- Operating System: Windows
- API Framework: Flask
- Database: PostgreSQL
- API Server: Local development environment
- API Base URL: `http://localhost:5000`
- Testing Tool: Postman Collection Runner
- Environment: None (collection variables used)
- Iterations: 1 per execution

## 4. Execution Results

### 4.1 End-to-End CRUD and Negative & Boundary Tests

| Metric                |   Result |
| --------------------- | -------: |
| Requests executed     |       13 |
| Assertions passed     |       30 |
| Errors                |        0 |
| Duration              | 1,535 ms |
| Average response time |     6 ms |
| Status                |   PASSED |

All 13 requests completed successfully. The tests verified the task lifecycle, input validation, boundary conditions, and expected error responses.

### 4.2 Database Testing

| Metric                | Result |
| --------------------- | -----: |
| Requests executed     |      5 |
| Assertions passed     |     12 |
| Errors                |      0 |
| Duration              | 989 ms |
| Average response time |   6 ms |
| Status                | PASSED |

The tests covered API response consistency during task retrieval and updates, task creation and deletion, and rejection of invalid update requests.

### 4.3 Overall Execution Summary

| Metric                  | Result |
| ----------------------- | -----: |
| Total requests executed |     18 |
| Total assertions passed |     42 |
| Total errors            |      0 |
| Execution runs          |      2 |
| Overall status          | PASSED |

All requests and assertions passed across both Postman Runner executions.

## 5. Key Test Observations

- Successful task creation, retrieval, update, and deletion were verified.
- Deleted and nonexistent tasks returned the expected not-found responses.
- Invalid task inputs were rejected with appropriate HTTP error responses.
- Boundary validation correctly rejected a title exceeding the 150-character limit.
- Invalid task status values were rejected.
- Invalid update requests were rejected with the expected validation error.
- Dynamic collection variables were used to handle generated task IDs during execution.

## 6. Conclusion

The Task Management API successfully passed all 18 Postman requests, with 42 assertions passed and zero errors across two execution runs.

The test execution demonstrated the API's expected behavior for CRUD operations, input validation, negative scenarios, boundary conditions, and database-related API validation.

This project was completed as an independent QA Engineering portfolio project.

## 7. Evidence

Postman Collection Runner screenshots should be added to document:

1. End-to-End CRUD Workflow and Negative & Boundary Tests execution results.
2. Database Testing execution results.
