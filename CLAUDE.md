# CLAUDE.md

Read **`AGENTS.md`** in the repository root first. It holds the repository purpose,
layout, commands, tag scheme, conventions and security notes. This file only adds
Claude Code operating rules and does not repeat that content.

## Operating rules for this repository

- Git: start every new topic on a new branch from the current `origin/main` (for example
  `claude/<topic>`), one topic per branch and PR. A session's preassigned branch is for its
  first topic only. Never reuse a branch whose PR is merged, and never rebase or force-push a
  pushed branch; bring in `main` with a merge commit when needed.
- Before reporting a change as done, run the checks in "Validation expectations" in
  `AGENTS.md` and report the actual output. If Docker is not available, say so instead of
  claiming the image builds.
- Call out changes that affect deployments: the user (uid 1000), the entrypoint, port 8080,
  arm64 support or the bundled tools (`claude`, `kubectl`, `ssh`, `git`).
- Do not weaken workflow permissions or switch CI to `pull_request_target`; fork PRs
  must stay without secrets and write access.
- No secrets belong in this repository or the image.
- Read "Pitfalls" in `AGENTS.md` before release, registry or image-version work.
- Commit subjects and PR titles become the release notes; follow "Commit messages and PR
  titles" in `AGENTS.md`.
