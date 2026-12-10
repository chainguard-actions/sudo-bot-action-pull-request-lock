<!-- markdownlint-disable -->

# Hardening Report: sudo-bot--action-pull-request-lock/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sudo-bot--action-pull-request-lock/v2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image points to a mutable Docker image tag instead of a SHA digest: `image: "docker://ghcr.io/sudo-bot/action-pull-request-lock:latest"`. Pin it to an image digest (ghcr.io/sudo-bot/action-pull-request-lock@sha256:<digest> # latest).

Locations:

- `action.yml:20`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/sudo-bot/action-pull-request-lock:latest@sha256:e7a47451a107592064f7ac9f95037db83cd3286ddc230f8e4307b3c75c058bdc, keeping the docker:// scheme and the tag.

