# Testing

## Unit tests (backend)

- **Framework:** JUnit 5 (included in Spring Boot)
- **Location:** `backend/src/test/java/...`
- **Run in IntelliJ:** right click the test class or folder, then **Run**
- **Run on the command line:** `cd backend` then `mvnw test`
- **In the pipeline:** `mvn package` runs all tests on every push

Rules:
- New logic needs unit tests.
- Test the business logic (for example `TransactionService`), not the framework.
- One behavior per test, clear test names (`balanceIsIncomeMinusExpenses`).
- A bug fix starts with a test that reproduces the bug.

## Frontend checks

- `npm run build` in `frontend` checks the TypeScript types and builds the app. The pipeline runs it on every push.

## Smoke test (before and after a release)

A short test of the main functions. It checks that the app starts and the basics work.

Always test with the **downloaded release files**, not with the IDE.

Steps are in `docs/smoke-test.md`. Short version:
1. Start the backend with `java -jar`.
2. Start the frontend from `frontend-dist.zip`.
3. Open the app, check the balance (0.00 € at the start).
4. Add an income and an expense, check the balance and the list.
5. Try an invalid amount, check the error message.
6. Reload the page, check that the data is still there.

Write the result (date, tester, passed or failed) into `docs/smoke-test.md`.

## Manual API test (PowerShell)

```
$u = Invoke-RestMethod -Method Post http://localhost:8080/api/users
$h = @{ "X-User-Id" = $u.id }
Invoke-RestMethod -Method Post http://localhost:8080/api/transactions -Headers $h -ContentType "application/json" -Body '{"type":"INCOME","amount":100,"description":"Salary"}'
Invoke-RestMethod http://localhost:8080/api/balance -Headers $h
```

## Planned

- Acceptance test with the end user
- Linter and static code analysis in the pipeline
