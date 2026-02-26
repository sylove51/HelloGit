# CLAUDE.md

## Repository Overview

**HelloGit** is a minimal Git practice repository owned by `sylove51`. It was created as a learning exercise to explore basic Git workflows (creating files, committing, editing, and pushing to a remote).

## Repository Structure

```
HelloGit/
└── abc.txt        # Single text file; currently contains "1234"
```

There are no build systems, package managers, test suites, or application frameworks in this repository.

## Commit History

| Hash      | Date        | Message     | Change                              |
|-----------|-------------|-------------|-------------------------------------|
| `ef5b122` | 2020-03-03  | summary     | Initial commit — created `abc.txt` with content `1` |
| `984d191` | 2020-03-04  | edit test   | Edited `abc.txt` to contain `1234`  |

## Branches

| Branch                                      | Notes                        |
|---------------------------------------------|------------------------------|
| `master`                                    | Main branch; two commits     |
| `claude/claude-md-mm2z7aw9sl1r5102-rhJlA`  | Active Claude development branch |

## Development Workflow

Because this is a plain text/learning repository there are no build, lint, or test commands. Typical workflow:

1. Edit `abc.txt` (or add new files) as required.
2. Stage changes: `git add <file>`
3. Commit with a descriptive message: `git commit -m "<message>"`
4. Push to the appropriate branch: `git push -u origin <branch-name>`

## Key Conventions

- **Branch naming**: Claude development branches follow the pattern `claude/<task-slug>-<session-id>`.
- **Commit messages**: Short, imperative-style messages (e.g., `add feature`, `fix typo`).
- **No force-push**: Do not force-push to `master`.
- **One file rule**: The repo intentionally contains only `abc.txt`; do not add unrelated files unless explicitly requested.

## AI Assistant Notes

- This repository has no dependencies, frameworks, or tooling — there is nothing to install or build.
- When asked to make changes, edit `abc.txt` (or add files as instructed), commit, and push to the designated Claude branch.
- Always develop on the designated `claude/` branch; never push directly to `master` without explicit permission.
- Keep changes minimal and scoped to what is explicitly requested.
