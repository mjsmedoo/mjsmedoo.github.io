---
title: "Automating checks with GitHub Actions"
excerpt: "Continuous integration in a YAML file: workflows, jobs, steps, and keeping them secure."
categories:
  - devsecops
tags:
  - github-actions
  - ci
  - automation
---

**GitHub Actions** runs automated workflows when something happens in a repository: a push, a pull request, a schedule, or a button click. It's GitHub's built-in way to do continuous integration (CI).

## The building blocks

- **Workflow**: a YAML file in `.github/workflows/`.
- **Event**: what triggers it (`push`, `pull_request`, `schedule`...).
- **Job**: a set of steps that run on one machine (a *runner*).
- **Step**: a shell command or a reusable *action*.

## A simple CI workflow

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - name: Build and run unit tests
        run: ./gradlew test
```

Every pull request now gets a green tick or a red cross before anyone even looks at it.

## Making workflows secure

Pipelines have access to source code and often to secrets, so they're an attractive target. Things I've learned to do:

1. **Least privilege**: set `permissions:` explicitly; `contents: read` is often enough.
2. **Pin actions** to a version tag or, better, a full commit SHA.
3. **Store secrets in GitHub Secrets**, never in the YAML file.
4. **Be careful with `pull_request_target`**: it runs with secrets on code from forks.
5. **Turn on Dependabot** so outdated actions and libraries get update pull requests automatically.

## Automating routine tasks

CI isn't the only use. Scheduled workflows can label stale issues, check links on a website, or run a nightly dependency scan. If a task is boring and repeatable, it's a candidate for automation.
