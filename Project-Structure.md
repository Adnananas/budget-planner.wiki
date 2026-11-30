# Project Structure

```
budget-planner/
├── .github/workflows/
│   ├── build.yml            build and test on every push and pull request
│   └── release.yml          builds release files when a release is published
├── backend/                 Java, Spring Boot, Maven
│   └── src/
│       ├── main/java/com/budgetplanner/backend/
│       │   ├── user/            anonymous users (UserController)
│       │   └── transaction/     income, expenses, balance
│       └── test/java/...        JUnit unit tests
├── frontend/                Svelte with TypeScript (Vite)
│   └── src/
│       ├── App.svelte           main page
│       └── lib/api.ts           calls to the backend
├── docs/                    user stories, sprint plan, release notes, smoke tests
└── README.md
```

## Backend

- **Language and framework:** Java, Spring Boot, built with Maven (`mvnw`)
- **Storage:** in memory (`TransactionService`), no database yet
- **Users:** anonymous. The backend creates a random UUID. No personal data is stored.
- **Tests:** JUnit 5, for example `TransactionServiceTest`

## Frontend

- **Framework:** Svelte 5 with TypeScript, built with Vite
- **Backend address:** `http://localhost:8080/api` (see `frontend/src/lib/api.ts`)
- **CORS:** the backend allows requests from `http://localhost:5173`

## Conventions

- Java packages are organized by feature (`user`, `transaction`), not by layer.
- Commit messages are short, in English, in imperative form: "Add balance endpoint".
- Documentation is written in English.
