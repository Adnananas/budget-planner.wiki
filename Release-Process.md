# Release Process

Version numbers follow `MAJOR.MINOR.PATCH` (for example `1.0.1`). A new feature release raises MINOR, a hotfix raises PATCH.

## Normal release

1. **Plan:** the release contains user stories from the sprint. List them in `docs/release-notes.md`.
2. **Check `main`:** all planned pull requests are merged, the pipeline on `main` is green.
3. **Create the release branch** (for example `release/1.1`):
   ```
   git checkout main
   git pull
   git checkout -b release/1.1
   git push -u origin release/1.1
   ```
4. **Update documentation** (see below).
5. **Publish the release on GitHub**
   - **Releases → Draft a new release**
   - Tag: `v1.1.0`, create new tag on publish
   - Target: `release/1.1`
   - Description: the story table from `docs/release-notes.md`
   - **Publish release**
6. **Wait for the release pipeline.** The backend JAR and `frontend-dist.zip` are attached to the release.
7. **Smoke test** with the downloaded files. Record the result in `docs/smoke-test.md`.
8. **Announce** the release to the end user (link to the release page).

## Update documentation

For every release, update:
- `docs/release-notes.md`: version, date, included user stories, known limitations
- `docs/smoke-test.md`: new section for the version
- `README.md`: if the way to run the app changed
- This wiki: if a process, tool or rule changed

This makes sure a new developer or tester can onboard with correct information.

## Release files

| File | Content |
|---|---|
| `backend-*.jar` | Spring Boot backend, start with `java -jar` |
| `frontend-dist.zip` | built frontend, serve with `npx serve -l 5173 .` |

## Rollback

If a released version is broken and no quick fix is possible:
1. Tell users to use the previous stable release (for example `v1.0.0`).
2. Mark the previous release as **Set as the latest release** on its GitHub release page.
3. Revert the faulty change with a pull request (`git revert`), or use the [Hotfix Process](Hotfix-Process) for a fix.
4. Document the rollback in `docs/release-notes.md`.

## Release history

See `docs/release-notes.md` and the GitHub Releases page.
