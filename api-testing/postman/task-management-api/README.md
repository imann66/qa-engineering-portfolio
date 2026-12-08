# Task Management API Testing

## Overview

This project contains API tests for a Flask-based Task Management API.

The objective is to validate the task lifecycle, input validation, error handling, and API behavior when interacting with task resources.

This project was developed as part of an independent QA Engineering portfolio.

## Test Scope

### End-to-End CRUD Workflow

Validate the complete task lifecycle:

1. Create a task.
2. Retrieve the created task.
3. Update the task.
4. Verify the updated data.
5. Delete the task.
6. Verify that the deleted task can no longer be retrieved.

### Negative and Boundary Testing

Validate how the API handles:

- Empty task titles
- Incorrect title data types
- Titles exceeding the maximum length
- Invalid task statuses
- Updates to nonexistent tasks
- Deletion of nonexistent tasks
- Malformed JSON request bodies

### Database Testing

Validate API behavior related to database operations, including:

- API response consistency when retrieving records
- Successful record updates
- Task creation and deletion
- Rejection of invalid update requests

## Tools and Technologies

- Postman
- REST API
- HTTP
- JSON
- PostgreSQL
- Flask

## Postman Collection

The Postman collection is maintained in this directory:

`Task Management API - QA Testing.postman_collection.json`

### Collection Variables

| Variable   | Purpose                                                              |
| ---------- | -------------------------------------------------------------------- |
| `baseUrl`  | Base URL of the Task Management API                                  |
| `taskId`   | Dynamically stores the ID of a task created during the CRUD workflow |
| `dbTaskId` | Dynamically stores the ID of a task created during database testing  |

Set `baseUrl` in Postman before executing the requests.

## Execution Results

**Execution Status: PASSED**

The collection was executed using Postman Collection Runner across two runs.

| Test Area                                              | Requests | Assertions Passed |
| ------------------------------------------------------ | -------: | ----------------: |
| End-to-End CRUD Workflow and Negative & Boundary Tests |       13 |                30 |
| Database Testing                                       |        5 |                12 |
| **Total**                                              |   **18** |            **42** |

- Failed assertions: 0
- Runner errors: 0
- Iterations: 1 per run

### Execution Evidence

**Functional, CRUD, Negative and Boundary Tests**

[View Postman Functional Test Results](evidence/postman-functional-tests.png)

**Database Testing**

[View Postman Database Test Results](evidence/postman-database-tests.png)

## Project Documentation

- [Test Cases](test-cases.md) – Detailed test scenarios and expected results.
- [Execution Report](execution-report.md) – Execution environment, metrics, observations, and conclusion.
