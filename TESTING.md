# Verification

The original smoke tests were kept unchanged. The application was seeded and started against a disposable local MongoDB 7.0.24 database.

| Check | Result |
|---|---|
| npm run lint | Passed, 0 ESLint errors or warnings |
| npm test (with TEST_MONGODB_URI) | 3 tests passed, 0 failed |
| npm run seed | Passed, 3 accounts and 6 requests |
| npm start | Passed; /health returned HTTP 200 |
| Postman collection (Newman runner) | 75 requests, 222 assertions, 0 failures |

The seeded database had two Submitted requests and one each in Assigned, In Progress, Resolved and Closed. The statistics endpoint correctly counted only the four open requests, with one each in IT Support, Library, Lost & Found and Transport.

## Repeat the endpoint checks

After following the README setup (including seeding), import `tests/smart-campus.postman_collection.json` into Postman, or run it with the Newman CLI:

```bash
npx newman run tests/smart-campus.postman_collection.json
```

The collection uses the seeded administrator and two students and exercises all API endpoints, unauthorized requests, invalid and missing IDs, invalid input, request ownership, status transitions and category counts. Use a disposable demo database: the collection creates and deletes records. Reseed before every run.

In the development sandbox, the default embedded MongoDB process could not start because of an operating-system restriction. The README-supported setting `TEST_MONGODB_URI=mongodb://127.0.0.1:27017` was used with an actual local MongoDB server; no test or test configuration was disabled.
