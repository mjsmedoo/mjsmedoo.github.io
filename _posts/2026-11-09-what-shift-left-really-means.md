---
title: "What \"shift left\" really means"
excerpt: "Moving security earlier in the timeline, and why it's about cost and feedback, not just tools."
categories:
  - devsecops
tags:
  - shift-left
  - security
---

Picture the software lifecycle drawn as a line from left to right: **plan → code → build → test → release → deploy → operate**. "Shifting left" means moving work, especially testing and security work, toward the start of that line.

## Why earlier is cheaper

A bug found while you're typing costs seconds to fix. The same bug found in production might cost a hotfix, an incident review, unhappy users and, for a security bug, a data breach. The further right a problem travels, the more people and systems it touches.

<div class="callout">
The cheapest vulnerability to fix is the one that never gets merged.
</div>

## What it looks like in practice

| Where | Shift-left practice |
|-------|---------------------|
| Planning | Write security requirements next to functional ones; do a quick threat model |
| Editor | Use linters and IDE plugins that flag unsafe code |
| Commit | Pre-commit hooks that block secrets and obvious mistakes |
| Pull request | Automated tests, static analysis and dependency scanning |
| Review | A reviewer checklist that includes security questions |

## What it does *not* mean

Shifting left doesn't mean dumping all security responsibility on developers, and it doesn't mean you stop testing on the right. Production monitoring, penetration tests and incident response still matter. The goal is to **catch most problems early** so the later stages find fewer surprises.

## One change I'm making

In my own Android projects I'm going to keep a short "security questions" list in each pull request template:

- Does this change add a permission? Why is it needed?
- Does it read or write user data? Where does that data go?
- Could it fail halfway and leave things in a bad state?

Small, but it moves the thinking to the left.
