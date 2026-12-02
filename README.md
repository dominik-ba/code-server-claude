# code-server-claude

[![CI](https://github.com/dominik-ba/code-server-claude/actions/workflows/ci.yml/badge.svg)](https://github.com/dominik-ba/code-server-claude/actions/workflows/ci.yml)
[![Build and Push Image](https://github.com/dominik-ba/code-server-claude/actions/workflows/build-image.yml/badge.svg)](https://github.com/dominik-ba/code-server-claude/actions/workflows/build-image.yml)

A [code-server](https://github.com/coder/code-server) image with the
[Claude Code CLI](https://github.com/anthropics/claude-code) preinstalled, for running
Claude Code as a browser-based coding agent.

## Overview

This repository builds a container image that combines the official `codercom/code-server`
image with Node.js 22, the `@anthropic-ai/claude-code` npm package and `kubectl`, so Claude
Code can be used directly from a code-server terminal.

## Image Contents

- Base image: `codercom/code-server` (Debian variant; configurable base image/tag via build
  arguments). The base already includes git, curl and openssh-client.
- Node.js 22.x (via NodeSource)
- `@anthropic-ai/claude-code` (pinned via `ARG CLAUDE_CODE_VERSION`)
- `kubectl` (pinned via `ARG KUBECTL_VERSION`, checksum-verified, kept on one
  Kubernetes minor version, currently 1.33)
- `gh`, `yq` and `helm` (pinned via `ARG GH_VERSION`, `YQ_VERSION`, `HELM_VERSION`,
  checksum-verified static binaries for amd64 and arm64)
- `jq`, `unzip`, `zip`, `dig`/`nslookup` (dnsutils), `nc` (netcat-openbsd) and `python3-yaml` (PyYAML for the system python3) from Debian
- `~/.local/bin` is on `PATH` (first), so tools installed per user, e.g. into a persistent
  home volume, work in every shell and in non-interactive processes without extra setup.

All versions are pinned in `image/Dockerfile` and updated by Renovate.

## Build

To build the container image locally:

```bash
docker build -t code-server-claude ./image
```

To build with a custom base image or tag:

```bash
docker build \
  --build-arg CODE_SERVER_IMAGE=codercom/code-server \
  --build-arg CODE_SERVER_TAG=4.141.1 \
  -t code-server-claude ./image
```

Use the Debian-based tags (`4.141.1`, `4.141.1-debian`, ...). The `-39`/`-fedora` variants
have no `apt-get` and the build fails on them.

## Image registry

Images are published to `ghcr.io/dominik-ba/code-server-claude` (amd64 and arm64) on every
change to `image/` on `main`, with two tags:

| Tag | Example | Purpose |
|---|---|---|
| `<year>.<month><day>.<run>` | `2026.1026.12` | Sortable version; pin this in deployments, Renovate tracks it |
| `cs<code-server>-claude<claude-code>` | `cs4.141.1-claude2.1.266` | Shows what the image contains |

There is no `latest` tag. The image labels `io.github.dominik-ba.code-server.version`,
`io.github.dominik-ba.claude-code.version` and `io.github.dominik-ba.kubectl.version`
record the exact contents.

```bash
docker pull ghcr.io/dominik-ba/code-server-claude:<tag>
```

Every published image also gets a [GitHub release](https://github.com/dominik-ba/code-server-claude/releases)
with the same tag. Its notes list the component versions, which ones changed since the
previous release (with links to their release notes) and the commits in between. The image's
`org.opencontainers.image.source` label points to this repository, so Renovate shows these
notes in the update PRs of repositories that deploy the image.

The notes are generated from commit subjects, so a commit subject (or, for squash-merged
PRs, the PR title) is the changelog entry. Write it as what changes for someone running the
image, e.g. `Add opt-in Claude Remote Control server at container start`, not `fix stuff`.
Details belong in the commit body or PR description. See "Commit messages and PR titles" in
[`AGENTS.md`](AGENTS.md).

## Run

The image inherits code-server's default entrypoint and listens on port `8080`. Set a
`PASSWORD` for code-server itself. For Claude Code, either set `ANTHROPIC_API_KEY` or run
`claude` in the terminal and log in with your Claude subscription (the login is stored in
`~/.claude`, or in `CLAUDE_CONFIG_DIR` if set, so keep that directory on a volume):

```bash
docker run --rm -p 8080:8080 \
  -e PASSWORD=change-me \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -v "$PWD":/home/coder/project \
  ghcr.io/dominik-ba/code-server-claude:<tag>
```

Then open <http://localhost:8080>, open a terminal, and run `claude` to start Claude Code.

The image is multi-arch; Raspberry Pi / ARM64 hosts pull the arm64 variant automatically.

### Remote Control (connect from your phone)

With `CLAUDE_REMOTE_CONTROL=1` the container starts
[`claude remote-control`](https://code.claude.com/docs/en/remote-control) at startup, so you
can drive Claude Code in this workspace from [claude.ai/code](https://claude.ai/code) or the
Claude mobile app. It is off by default.

```bash
docker run -d -p 8080:8080 \
  -e PASSWORD=change-me \
  -e CLAUDE_REMOTE_CONTROL=1 \
  -e CLAUDE_CONFIG_DIR=/home/coder/.claude \
  -v claude-config:/home/coder/.claude \
  -v "$PWD":/home/coder/project \
  ghcr.io/dominik-ba/code-server-claude:<tag>
```

Remote Control needs a full claude.ai subscription login: `ANTHROPIC_API_KEY` and long-lived
tokens from `claude setup-token` / `CLAUDE_CODE_OAUTH_TOKEN` are not accepted. One-time
setup, from a terminal in code-server:

1. `claude auth login` and sign in with your claude.ai account. With `CLAUDE_CONFIG_DIR`
   on a volume, as above, the login and settings survive restarts.
2. `tmux attach -t claude-rc` to see the Remote Control server. Answer the folder trust and
   the one-time Remote Control confirmation there if asked. Detach with `Ctrl-b d`.

While the server runs, every new interactive shell (code-server terminal, `docker exec -it …
bash`) prints a short note with the `tmux attach` command and, until you are signed in, a
reminder to run `claude auth login`. Set `CLAUDE_REMOTE_CONTROL_HINT=0` to turn it off.

Until you are logged in, the server prints a hint and retries every 30 seconds, so no
container restart is needed after logging in. The session then shows up in the Claude app
under the container's hostname. The server runs as `coder` with its working directory set
to the project, and inherits the container's network and credentials (for example
`kubectl` access), so treat access to your claude.ai account accordingly.

| Variable | Default | Purpose |
|---|---|---|
| `CLAUDE_REMOTE_CONTROL` | unset | `1`/`true`/`yes` starts Remote Control at container start |
| `CLAUDE_REMOTE_CONTROL_DIR` | `/home/coder/project` | Directory the sessions work in |
| `CLAUDE_REMOTE_CONTROL_ARGS` | empty | Extra flags, e.g. `--spawn worktree --permission-mode acceptEdits` |
| `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` | hostname | Prefix for session names in the app (read by Claude Code) |
| `CLAUDE_REMOTE_CONTROL_RETRY_SECONDS` | `30` | Delay before restarting after the server exits |
| `CLAUDE_REMOTE_CONTROL_HINT` | `1` | `0` stops new shells from printing how to reach the session |

The startup hook lives in `/entrypoint.d`, which code-server's entrypoint runs before
code-server starts. Mounting your own `/entrypoint.d` replaces it.

## CI and pull requests

| Workflow | Trigger | Purpose |
|---|---|---|
| [CI](.github/workflows/ci.yml) | PRs and pushes to `main`; lint and build are skipped when nothing under `image/`, `.hadolint.yaml` or the workflow changed | hadolint, build for amd64 + arm64, smoke test (tool versions, code-server `/healthz`, login required) |
| [Build and Push Image](.github/workflows/build-image.yml) | Changes to `image/` on `main`, manual | Build and push the multi-arch image to GHCR |

PRs from forks run CI with a read-only token and without secrets; nothing is published from
a PR. Workflows from first-time and outside contributors need approval before they run.

## License

This project is licensed under the terms of the `LICENSE` file.
