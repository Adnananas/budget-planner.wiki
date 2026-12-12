# Coding Standards

| Rule | Reason | Enforced by |
|---|---|---|
| No tab characters | Same layout in every editor | Checkstyle FileTabCharacter |
| Maximum line length 120 | Readable in side-by-side review | Checkstyle LineLength |
| No unused imports | Keep files clean | Checkstyle UnusedImports |
| No wildcard imports (except Spring web annotations and static test assertions) | Clear dependencies | Checkstyle AvoidStarImport |
| Braces for every if, for, while | Avoid bugs when editing | Checkstyle NeedBraces |
| Java naming conventions | Consistency | Checkstyle naming checks |
| No empty blocks | Avoid forgotten code | Checkstyle EmptyBlock |
| TypeScript and Svelte must pass type checks | Catch errors before runtime | svelte-check (npm run check) |
