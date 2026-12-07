---
title: "Starting my DevSecOps journey"
excerpt: "Why I signed up for a DevSecOps course, and what I hope to get out of it."
categories:
  - devsecops
tags:
  - learning
  - devsecops
---

I've been writing software for a while, but security has always been something I thought about *at the end*: after the feature works, after the tests pass, just before release. This month I started the **Introduction to DevSecOps** course from Johns Hopkins University to change that habit.

## The problem with "security at the end"

When security is the last step, every issue it finds is expensive:

- the code has already been written, reviewed and merged,
- other code now depends on it,
- and the release date is close, so there's pressure to ship anyway.

The result is that security turns into a gate people try to get around, instead of a quality everyone owns.

## What DevSecOps promises

DevSecOps takes the DevOps idea (small, frequent, automated changes) and weaves security into every step. Instead of one big audit, you get many small checks that run all the time:

1. A linter warns about a risky function while you type.
2. A dependency scanner flags a vulnerable library when you open a pull request.
3. A pipeline refuses to deploy a build that fails its security tests.

Each check is cheap, fast and automatic, so nobody has to remember to do it.

## My goals for the course

- Understand the DevSecOps lifecycle end to end.
- Get comfortable with **Git, GitHub, GitHub Pages and GitHub Actions**.
- Add at least one automated security check to one of my own projects.
- Keep this site going as a learning journal.

This post is the first entry. Next, I'll write about what "shift left" really means in practice.
