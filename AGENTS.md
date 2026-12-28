# Agent instructions

copilotline is a statusline companion for GitHub Copilot CLI. Setup, build and
the pull request checklist are in [CONTRIBUTING.md](CONTRIBUTING.md); follow it.

## Rules the checks enforce

- Pull request titles are Conventional Commits: `<type>: <subject>`, with an
  optional `(<scope>)` after the type.
- A change under `src/` comes with a `CHANGELOG.md` entry.
- No suppression markers in `src/` or `tests/`, such as `@ts-ignore` or
  `eslint-disable`: refactor instead.
- GitHub Actions are pinned to a full commit SHA, and every workflow declares
  top-level `permissions`.

## Records

Earlier specs and plans are in `.ai-engineering/specs/`.
