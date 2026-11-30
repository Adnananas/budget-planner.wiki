# Repository Rules

Configured on GitHub under **Settings → Rules → Rulesets**.

| Ruleset | Target | Rules |
|---|---|---|
| `protect-main` | default branch (`main`) | Pull request required, 1 approval, no deletion, no force push |
| `protect-release` | `release/*` | Pull request required, 1 approval, status checks (backend and frontend build) must pass, no deletion, no force push |
| `protect-release-tags` | tags `v*` | No deletion, no force push (optional) |

## What this means in practice

- You cannot push directly to `main` or `release/*`. Use a pull request.
- Released versions (tags) cannot be moved or deleted.
- Rule changes should be agreed in the team first, because they affect everyone.

## Wiki

The wiki is a separate Git repository (`budget-planner.wiki.git`). The rulesets above do not apply to it. Please keep changes small and descriptive.
