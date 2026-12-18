---
name: devops-workflow
description: Use when writing Dockerfiles, docker-compose configs, GitHub Actions CI/CD pipelines, Git workflows, or deployment scripts for backend/frontend apps.
---

# Devops Workflow

## Rules
1. Use multi-stage Dockerfiles with pinned base image tags (e.g., `python:3.12-slim`, `node:22-alpine`) rather than `:latest`.
2. Copy dependency manifests (`requirements.txt`, `pyproject.toml`, `package.json`, lockfiles) before application source to maximize Docker layer caching.
3. Run containers as a non-root user (`USER appuser`) and exclude secrets, `.git`, and build caches via `.dockerignore`.
4. Never bake secrets or `.env` files into images; inject configuration at runtime via environment variables or secret stores.
5. Define explicit `HEALTHCHECK` instructions, graceful shutdown handling (`SIGTERM`), and restart/resource policies in compose or orchestrator configs.
6. Pin GitHub Actions versions to major tags or commit SHAs, cache package-manager dependencies, and run lint, typecheck, and tests before build/deploy steps.
7. Separate build, test, and deploy stages with environment approvals/protections for production deployments.
8. Keep CI workflows fail-fast with clear logs, minimal permissions (`permissions: contents: read`), and no unquoted shell variable expansions.
9. Document required environment variables, exposed ports, and rollback steps alongside deployment changes.

## Done when
The rules above are followed, the Dockerfile/CI/deploy config is linted or validated where possible, and any unverified part is stated.
