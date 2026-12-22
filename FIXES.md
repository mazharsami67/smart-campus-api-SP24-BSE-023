# Fixes

## Bug 1: Request schema syntax error
- File: `src/models/ServiceRequest.js`
- Why it happened: The comma after the priority field was missing, so Node could not load the schema.
- Fix: Added the missing comma.

## Bug 2: Administrator authorization bypass
- File: `src/middleware/auth.js`
- Why it happened: The condition assigned the admin role instead of comparing it, allowing students through.
- Fix: Used strict equality (`===`) to check the user's existing role.

## Bug 3: Password hash exposed in responses
- File: `src/models/User.js`
- Why it happened: Serializing the user document returned its password hash during registration, login and profile lookup.
- Fix: Added a JSON transform to remove the password field from responses while preserving it for authentication.

## Bug 4: Other students' requests exposed
- File: `src/routes/requests.js`
- Why it happened: GET by ID fetched the record but never checked its owner.
- Fix: Reused the ownership/admin check and return 403 when the caller is not allowed.

## Bug 5: Request status could skip steps
- File: `src/utils/workflow.js`
- Why it happened: Any later status was accepted rather than only the next one.
- Fix: Require the next status index to equal the current index plus one.

## Bug 6: Incorrect unresolved request counts
- File: `src/routes/requests.js`
- Why it happened: The aggregation excluded Resolved but still counted Closed requests.
- Fix: Match only Submitted, Assigned and In Progress.

## Bug 7: Incorrect error responses and exposed stack traces
- File: `src/middleware/errorHandler.js`
- Why it happened: Database input errors fell through as HTTP 500 and the response exposed the internal stack.
- Fix: Map cast/validation errors to 400 and duplicate email errors to 409, return a safe message without a stack, and log unexpected errors server-side.

## Warning: Duplicate email index
- File: `src/models/User.js`
- Why it happened: The email field declared a unique index and the schema declared the same index again.
- Fix: Removed the redundant schema-level index while keeping the unique email field.
