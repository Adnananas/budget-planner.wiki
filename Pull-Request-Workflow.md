# Pull Request Workflow

Every change to `main` or `release/*` goes through a pull request (PR). Direct pushes are blocked by repository rules.

## Steps

1. **Update main**
   ```
   git checkout main
   git pull
   ```
2. **Create a branch**
   ```
   git checkout -b feature/short-description
   ```
3. **Work in small steps.** Commit often, with clear messages. Add or update unit tests.
4. **Run the tests locally** (IntelliJ or `mvnw test`, and `npm run build` for the frontend).
5. **Push**
   ```
   git push -u origin feature/short-description
   ```
6. **Open the pull request** on GitHub (button "Compare & pull request").
   - Check the **base branch**. For normal features it is `main`. For hotfixes it is `release/x.y`.
   - Write a title and a short description. Name the user story (for example "US-06").
7. **Wait for the pipeline.** All checks must be green.
8. **Review.** A teammate (not the author) reads the changes, comments, and approves.
9. **Merge.** After the approval, merge the PR and delete the branch.

## PR description template

```
## What
Short description of the change.

## Why
User story: US-xx

## How to test
Steps to check the change.
```

## Review checklist

- Does the code do what the user story says?
- Are there unit tests, and do they pass?
- Is the pipeline green?
- Is the code readable? Are names clear?
- Is the documentation updated if needed?

## Good to know

- You cannot approve your own PR. This is intended.
- If the pipeline is red, open the failed job in the **Actions** tab and read the last lines of the log.
