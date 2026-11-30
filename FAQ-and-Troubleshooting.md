# FAQ and Troubleshooting

## Setup

**`mvnw` is not recognized (Windows).** Run it from the `backend` folder and use `mvnw` (not `./mvnw`) in PowerShell, or `.\mvnw`.

**Wrong Java version.** Check `java -version` and `java.version` in `backend/pom.xml`. They must be compatible.

**Port 8080 or 5173 is in use.** Close the other program, or stop the old backend or frontend process.

## Running the app

**The frontend shows "Backend not reachable".** Check that the backend runs on port 8080. The backend only allows requests from `http://localhost:5173`.

**My data is gone.** Data is stored in memory. A backend restart clears it. This is a known limitation.

**A new user ID is created every time.** The ID is saved in the browser's `localStorage`. Private windows or cleared browser data create a new anonymous user.

## Git and GitHub

**My push to `main` is rejected.** This is intended. Create a branch and open a pull request. See [Pull Request Workflow](Pull-Request-Workflow).

**I cannot approve my own pull request.** This is intended. Ask a teammate.

**The pull request targets the wrong branch.** On the PR page, click **Edit** next to the title and change the base branch.

**`git cherry-pick` says the commit is empty.** The change is already in the target branch. Run `git cherry-pick --skip`.

**The pipeline is red.** Open **Actions**, open the failed job, read the last lines. See [CI/CD Pipeline](CI-CD-Pipeline).

## Process

**Where do I find what to work on?** In `docs/sprint-plan.md` and on the sprint board.

**Who decides what goes into a release?** The team, at sprint planning, based on the user stories.

**Something is missing here?** Add it to the wiki.
