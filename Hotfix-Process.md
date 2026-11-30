# Hotfix Process

A hotfix repairs a bug in an **already released** version, without shipping unfinished features from `main`.

## Steps

1. **Reproduce the bug** on the release branch. Keep a screenshot or log as evidence.
   ```
   git fetch --all --tags
   git checkout release/1.0
   git pull
   ```
2. **Create the hotfix branch from the release branch** (not from `main`):
   ```
   git checkout -b hotfix/short-description release/1.0
   ```
3. **Fix the bug and add a unit test** that fails without the fix.
4. **Push and open a pull request with base `release/1.0`.** Check the base branch carefully: GitHub proposes `main` by default.
5. **Wait for green checks, get one approval, merge.**
6. **Publish a patch release** from `release/1.0`: tag `v1.0.1`, target `release/1.0`.
7. **Port the fix to `main`** so the bug does not return in the next release. Use `git cherry-pick <commit>` on a new branch and open a pull request to `main`.
8. **Update documentation:** `docs/release-notes.md` and `docs/smoke-test.md`.
9. **Smoke test** the new release with the downloaded files.

## Checklist

- [ ] Bug reproduced and documented
- [ ] Branch created from `release/x.y`
- [ ] Test added, all tests green
- [ ] PR targets `release/x.y`
- [ ] Release `vX.Y.Z+1` published with files
- [ ] Fix ported to `main`
- [ ] Release notes and smoke test updated

## Tip

If `git cherry-pick` reports an empty commit, the change is already on `main`. Skip it with `git cherry-pick --skip`.
