# Network Deployment Builder standing instructions

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

Read first: this file, then [docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md) (the shared TechSavage1989 repository standard, identical in every app repo; change it everywhere or nowhere). Where they differ, this file wins.

## What this is
Nothing yet. As of Dec 6 2026 the repository holds no app code, build files or releases: only this file, `CLAUDE.md`, `README.md` and the shared standard.

## When work starts
- Put the code in the platform's natural structure (`src/`, `cmd/` + `internal/`, ...), as the standard describes.
- Fill in this file: what the app is, the layout, the build and test commands, and any project rules.
- Replace the README with the showcase layout from the standard (section 1) once there are real features, an icon and a release to describe. Don't describe features before they exist.
- Add a `DEVELOPMENT_HANDOFF.md` once there is something to hand over.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.
