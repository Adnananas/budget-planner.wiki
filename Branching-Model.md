# Branching Model

We use a lightweight model with three kinds of branches.

| Branch | Purpose | Created from | Merged into | Protection |
|---|---|---|---|---|
| `main` | Integration of new features. Always builds. | n/a | n/a | Pull request with 1 approval |
| `feature/<name>` | One feature, story or task | `main` | `main` via pull request | none |
| `release/<x.y>` | Frozen state of a released version. Only bug fixes. | tag or `main` | n/a | Pull request with 1 approval, status checks must pass |
| `hotfix/<name>` | Fix for a bug in a released version | `release/<x.y>` | `release/<x.y>`, then `main` | none |

Releases are marked with tags `vX.Y.Z` (for example `v1.0.0`).

## Picture

```
main            ──●──●──●──●──●──────►   new features (next sprint)
                     \                 \
release/1.0           ●────●───────────► only bug fixes
                     ▲     ▲
                  v1.0.0  v1.0.1 (hotfix)
```

## Why this model

- **Collaboration:** nobody pushes directly to `main`. Every change is reviewed by a teammate.
- **Multiple features at once:** each feature has its own branch.
- **Multiple releases:** each released version has its own `release/x.y` branch, so we can fix an old version while new features continue on `main`.
- **Hotfix:** a bug in a released version is fixed on `hotfix/*`, released as a patch version, and ported back to `main`. See [Hotfix Process](Hotfix-Process).

## Naming rules

- Lowercase, words separated by hyphens: `feature/add-category-budget`
- Short and descriptive
- Delete feature branches after the merge

## Alternatives we considered

- **Git Flow** (with a long-living `develop` branch): too heavy for a team of two. Our `main` plays the role of `develop`.
- **Trunk-based development** (only `main`, no release branches): simpler, but it cannot fix an old release while newer features are already on `main`.
