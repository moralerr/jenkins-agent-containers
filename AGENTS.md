# Jenkins Agent Containers — agent instructions

Docker images for Jenkins agents (admin, Maven, Node.js), based on the Jenkins inbound-agent image and built/pushed by GitHub Actions for `linux/arm64`. A `build-tools/jenkins-agent` helper script lives alongside the per-agent Dockerfiles.

## Core rules

- Work on a branch off `main`; never commit directly to `main`.
- Prefer the smallest correct Dockerfile change; keep the `jenkins/inbound-agent` base and per-agent tool installs explicit.
- Do not pin mutable registry tags as facts without checking them, and never bake credentials into image layers. The publish workflow uses `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` secrets — never check in their values.
- For Dockerfile/BuildKit details, follow modern BuildKit practices (syntax directive, apt cache hygiene, no secrets in layers).
- Keep durable project guidance in this `AGENTS.md`; do not add project-level custom agent definitions (for example `.github/agents/`).

## Layout

- `agents/admin/Dockerfile`, `agents/maven/Dockerfile`, `agents/nodejs/Dockerfile`: one image per agent type. All currently base on `jenkins/inbound-agent:3283.v92c105e0f819-8-jdk21`.
- `build-tools/jenkins-agent`: helper script for agent builds.
- `.github/workflows/build-and-push-docker-images.yml`: builds and pushes every directory under `agents/` containing a Dockerfile as `moralerr/examples:jenkins-<agent>-agent-latest` for `linux/arm64`. Triggers: push to `main`, PRs against `main`/`feature/*`, daily cron (08:00 UTC), and manual `workflow_dispatch`.
- `README.md`: high-level usage; this file is the source of truth for layout and workflow triggers.

## Commands

| Purpose | Command |
|---|---|
| Build one image locally | `docker build -t jenkins-agent:latest agents/<admin\|maven\|nodejs>/` |
| Run one image locally | `docker run -d jenkins-agent:latest` |
| Publish | Push/merge to `main` or run the workflow manually; the workflow builds and pushes all agents at once |

No test or lint command exists in this repo. Validate Dockerfile changes with `docker build` for the touched agent; validate workflow changes by reading the triggers and job steps (the workflow pushes to Docker Hub on `main` and on PR branches, so treat workflow edits as publishing changes).

## Gotchas

- The workflow publishes on PRs too, using mutable `latest` tags — verify the deployed agent image independently; do not assume a PR build is the production agent.
- The catalog reference for this repo notes publishing uses mutable tags; keep that caveat in mind when tracing a running Jenkins agent.
- `agents/admin/Dockerfile` currently lacks the `# syntax=` directive that the other two Dockerfiles have; preserve surrounding style unless the task is to modernize it.

## Pull requests

- Branch from `main`, push the branch, then open a PR against `main`.
- Title the PR as the eventual squash commit: Conventional Commits, imperative, ≤72 chars, for example `docs: add AGENTS.md for jenkins-agent-containers`.
- Body: `## Summary` (1–2 sentences) + `## Changes` (concrete bullets).
- Never merge without an explicit merge instruction naming the PR. Opening the PR is the end state.
