# CI/CD Pipeline

We use **GitHub Actions**. It is built into GitHub, needs no extra server, and supports both Maven (backend) and npm (frontend).

## Workflow: Build (`.github/workflows/build.yml`)

**Trigger:** every push and every pull request.

| Job | Steps |
|---|---|
| Build backend (Java, Maven) | checkout, set up Java 21, `mvn -B package` (compiles and runs unit tests) |
| Build frontend (Svelte, TypeScript) | checkout, set up Node 20, `npm ci`, `npm run build` |

If a job fails, the pull request cannot be merged into a protected branch.

## Workflow: Release (`.github/workflows/release.yml`)

**Trigger:** a GitHub release is published.

Steps: build backend, build frontend, zip the frontend, and upload the backend JAR and `frontend-dist.zip` to the release.

## Reading a pipeline run

1. Open the **Actions** tab in the repository.
2. Click the run you are interested in.
3. Click the failed job and open the red step.
4. The last lines of the log usually show the reason (failed test, compile error, missing file).

## Common problems

| Problem | Cause | Fix |
|---|---|---|
| Backend job fails at setup | Java version in the workflow does not match `pom.xml` | Align `java-version` in the workflow |
| `npm ci` fails | `package-lock.json` is not committed | Commit the file |
| Tests fail only in the pipeline | Tests depend on local state or time zone | Make the tests independent |

## Changing the pipeline

Change workflow files like any other code: branch, pull request, review. Test the change on the branch before merging.
