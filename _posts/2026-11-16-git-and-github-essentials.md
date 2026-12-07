---
title: "Git and GitHub essentials for DevSecOps"
excerpt: "Version control is the foundation everything else in DevSecOps is built on."
categories:
  - tools
tags:
  - git
  - github
---

Every DevSecOps practice I've read about so far assumes one thing: **everything lives in version control**. Code, configuration, infrastructure definitions, pipeline definitions, even this website. Here are the Git concepts I use most.

## The everyday loop

```bash
git status                 # what changed?
git add <files>            # stage the changes I want
git commit -m "Message"    # record them
git pull                   # get other people's changes
git push                   # share mine
```

## Branches and pull requests

Instead of committing straight to `main`, I create a branch for each change:

```bash
git switch -c fix-login-timeout
# ...edit, commit...
git push -u origin fix-login-timeout
```

Then I open a **pull request** on GitHub. The pull request is where the DevSecOps magic happens: automated checks run, reviewers comment, and nothing reaches `main` until both are happy.

## Why version control is a security tool

- **Audit trail.** Every change has an author, a time and a reason.
- **Review.** Pull requests make a second pair of eyes the default.
- **Rollback.** A bad change can be reverted in seconds.
- **Branch protection.** `main` can require passing checks and approvals before merging.

## Things to never commit

<div class="callout">
Passwords, API keys, tokens, private certificates and <code>.env</code> files do not belong in Git, even in a private repository. Once pushed, assume they've leaked: rotate them.
</div>

A `.gitignore` file and a secret-scanning tool (GitHub has one built in) catch most of these mistakes before they become incidents.
