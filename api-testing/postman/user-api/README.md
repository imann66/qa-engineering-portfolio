# User API Testing

## Overview

This project contains API testing exercises using the JSONPlaceholder practice API and Postman.

The objective was to practice REST API testing, validate response data, and explore positive and negative request scenarios using GET and POST methods.

This project was developed as part of an independent QA Engineering portfolio.

## Test Scope

### Positive Testing

- Retrieve an existing user.
- Submit a POST request with valid user data.

### Negative Testing

- Retrieve a nonexistent user.
- Submit a POST request with incomplete user data.

## Tools and Technologies

- Postman
- REST API
- HTTP
- JSON
- JSONPlaceholder

## Historical Execution Results

The original exercise recorded the following results:

| Result       | Scenarios |
| ------------ | --------: |
| Passed       |         3 |
| Failed       |         0 |
| Inconclusive |         1 |
| **Total**    |     **4** |

### Execution Notes

- The exercise covered four GET and POST testing scenarios.
- Three scenarios were recorded as passed in the original execution summary.
- The incomplete-data POST scenario was classified as inconclusive because the expected validation behavior was not sufficiently defined by an API specification.
- Individual results and detailed execution evidence are no longer available.
- JSONPlaceholder is a simulated practice API. Successful POST responses do not demonstrate permanent database persistence.

## Project Documentation

- [Test Cases](test-cases.md) – Test objectives, steps, expected results, and limitations.
- [Execution Report](execution-report.md) – Historical execution summary, observations, and limitations.

## Limitations

The original Postman collection and detailed execution evidence are unavailable. Exact request configurations, response codes, and individual assertion results could not be independently verified.

This project is retained as an earlier API testing learning exercise. The historical results should not be interpreted as a freshly executed test run.
