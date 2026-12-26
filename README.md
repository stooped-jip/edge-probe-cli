# edge-probe-cli

Lightweight edge diagnostics and remote task runner.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`edge-probe`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/container-build.yml` (Container Build): Builds and publishes `ghcr.io/stooped-jip/edge-probe-cli:light` and `:browser`
- `.github/workflows/ci-exec.yml` (CI Exec): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
