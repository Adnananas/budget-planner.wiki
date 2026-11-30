# Agile Process

We work in sprints with a product backlog of user stories.

## User stories

Format:

> **US-xx:** As a *role*, I want *feature*, so that *benefit*.
> *Acceptance:* one or two sentences that tell when the story is done.

Each story has a priority (High, Medium, Low) and story points (1, 2, 3, 5). All stories are in `docs/user-stories.md`, grouped in epics.

Rules for good stories:
- Small enough for one person in a few days
- Has a clear benefit
- Has acceptance criteria that can be tested

## Sprint planning

At the start of every sprint, the team:
1. Chooses stories from the backlog that fit the available capacity (development days per sprint × number of sprints × number of developers).
2. Assigns an owner to each story.
3. Writes the result in `docs/sprint-plan.md` (sprint goal, stories, owners, period).

## Definition of Done

A story is done when:
- The code is merged via pull request with one approval.
- Unit tests exist and pass locally and in the pipeline.
- The pipeline build is green.
- The feature works in a smoke test.
- The documentation is updated, if affected.

## Release

Every release is based on user stories. The list of included stories is written in `docs/release-notes.md`. See [Release Process](Release-Process).

## Epics

Anonymous usage, income and expenses, categories and budgets, savings goals, reports and charts, login and account, friends and sharing, quests and to-dos, settings, privacy and export.
