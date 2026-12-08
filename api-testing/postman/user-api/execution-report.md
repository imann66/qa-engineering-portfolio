# User API - Execution Report

## Project Overview

This report documents the historical execution of API testing exercises against the JSONPlaceholder practice API using Postman.

The exercise covered four scenarios involving GET and POST operations, including positive and negative testing.

**Note:** The original Postman collection and detailed execution evidence are no longer available. The results below preserve the previously recorded execution summary.

## Execution Summary

| Metric               | Result |
| -------------------- | -----: |
| Total Test Scenarios |      4 |
| Passed               |      3 |
| Failed               |      0 |
| Inconclusive         |      1 |

## Test Coverage

| Test Case ID | Scenario                  | Result                              |
| ------------ | ------------------------- | ----------------------------------- |
| USER-API-001 | GET existing user         | Included in historical passed count |
| USER-API-002 | GET nonexistent user      | Included in historical passed count |
| USER-API-003 | POST valid user data      | Included in historical passed count |
| USER-API-004 | POST incomplete user data | Inconclusive                        |

Individual results for the three passed scenarios were not retained. Their inclusion in the passed count reflects the original execution summary, not independently verified results.

## Observations

- The exercise covered GET and POST HTTP methods.
- Positive and negative API testing scenarios were explored.
- Three scenarios were recorded as passed in the original execution summary.
- The incomplete-data POST scenario was classified as inconclusive because the expected validation behavior was not sufficiently defined by an API specification.
- JSONPlaceholder is a simulated practice API. Successful POST responses do not demonstrate permanent database persistence.

## Limitations

- The original Postman collection is unavailable.
- Detailed request configurations, response codes, response bodies, and individual assertion results could not be recovered.
- The exercise did not include a complete formal API specification defining expected validation rules.
- The historical execution results cannot be independently reproduced from the available records.

## Conclusion

This exercise provided practical experience with REST API testing, HTTP methods, response validation, and negative testing using Postman.

The results demonstrate exposure to fundamental API testing scenarios. However, the missing original collection and detailed execution evidence limit the ability to independently verify the historical results.

Future API testing exercises should retain the Postman collection, execution evidence, and documented API contract to support reproducibility and more precise pass/fail decisions.
