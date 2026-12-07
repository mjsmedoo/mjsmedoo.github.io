---
title: "Keeping secrets out of code"
excerpt: "API keys and passwords in source code are one of the easiest mistakes to make, and to prevent."
categories:
  - security
tags:
  - secrets
  - security
  - git
---

One of the most common security incidents isn't a clever exploit. It's a password or API key accidentally committed to a repository. Here's how I'm making sure it doesn't happen in my projects.

## Why it's so dangerous

- Git remembers everything. Deleting the file in a later commit doesn't remove it from history.
- Public repositories are scanned by bots within minutes of a push.
- Private repositories get cloned, forked and shared more widely than you expect.

## Where secrets should live instead

| Context | Where to keep secrets |
|---------|-----------------------|
| Local development | Environment variables or an ignored local config file |
| CI pipelines | GitHub Actions secrets (encrypted, masked in logs) |
| Production | A secret manager or the platform's secure configuration |

## Layers of protection

1. **`.gitignore`** the files that typically hold secrets (`.env`, `local.properties`, `*.pfx`, `appsettings.Development.json`).
2. **Pre-commit scanning** with a tool like `gitleaks` to block a commit that contains a secret.
3. **GitHub secret scanning and push protection** as a server-side safety net.
4. **Short-lived, least-privilege credentials** so a leaked secret does less damage.

## If a secret does leak

<div class="callout">
<strong>Rotate first, clean up second.</strong> Revoke the leaked key and issue a new one immediately. Rewriting Git history is optional tidying. The old key must be treated as compromised regardless.
</div>

This is DevSecOps in miniature: automate the check, make the safe path the easy path, and have a plan for when something slips through anyway.
