# Getting Started

Goal: run the app on your machine and open your first pull request within one hour.

## 1. Install the tools

| Tool | Version | Check |
|---|---|---|
| Git | any recent | `git --version` |
| Java (JDK) | 25 (must match `java.version` in `backend/pom.xml`) | `java -version` |
| Node.js | 20 LTS or newer | `node -v` |
| IDE | IntelliJ IDEA | |

## 2. Get access

Ask a maintainer to add you as a collaborator on the GitHub repository and accept the invitation.

## 3. Clone the repository

```
git clone git@github.com:Adnananas/budget-planner.git
cd budget-planner
```

## 4. Run the backend

```
cd backend
mvnw spring-boot:run
```

(On Mac and Linux: `./mvnw spring-boot:run`.) The backend runs on http://localhost:8080. Stop it with `Ctrl+C`.

## 5. Run the frontend

In a second terminal:

```
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The first visit creates an anonymous user automatically.

## 6. Run the tests

- In IntelliJ: right click the folder `backend/src/test` and choose **Run 'All Tests'**.
- On the command line: `cd backend` and `mvnw test`.

## 7. Your first contribution

1. Pick a story from the sprint board or ask a maintainer.
2. Create a branch: `git checkout -b feature/short-description`
3. Make the change, add or update unit tests.
4. Follow the [Pull Request Workflow](Pull-Request-Workflow).

## Notes

- Data is stored in memory. It is lost when the backend restarts.
- The frontend stores the anonymous user ID in the browser (`localStorage`, key `userId`).
- Problems? See [FAQ and Troubleshooting](FAQ-and-Troubleshooting).
