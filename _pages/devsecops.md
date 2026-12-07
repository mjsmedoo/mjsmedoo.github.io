---
title: "DevSecOps Notes"
permalink: /devsecops/
toc: true
toc_label: "On this page"
toc_sticky: true
---

My running summary of the key ideas from the **Introduction to DevSecOps** course. The [blog posts]({{ "/posts/" | relative_url }}) go deeper on individual topics.

## What DevSecOps means

**DevOps** brings development and operations together so software can be delivered quickly and reliably. **DevSecOps** adds security to that loop, so that security is a shared responsibility built into every stage instead of a final gate before release.

<div class="callout">
Security is not a phase. It is a property of the whole pipeline.
</div>

## The lifecycle

| Stage | What happens | Security activity |
|-------|--------------|-------------------|
| Plan | Decide what to build | Threat modelling, security requirements |
| Code | Write the software | Secure coding standards, peer review, IDE linters |
| Build | Compile and package | Dependency scanning, static analysis (SAST) |
| Test | Verify behaviour | Dynamic analysis (DAST), security unit tests |
| Release | Approve a version | Signed artifacts, change records |
| Deploy | Ship to production | Infrastructure as code, configuration scanning |
| Operate | Run the service | Patching, access control, hardening |
| Monitor | Watch for problems | Logging, alerting, incident response |

## Core principles

1. **Shift left.** Find problems as early as possible, when they are cheapest to fix.
2. **Automate everything you can.** Humans forget; pipelines don't.
3. **Version control is the source of truth.** Code, configuration and infrastructure all live in Git.
4. **Small, frequent changes.** Small changes are easier to review and easier to roll back.
5. **Least privilege.** People, services and tokens get only the access they need.
6. **Fast feedback.** A developer should learn about a problem within minutes, not weeks.

## Tools covered so far

- **Git and GitHub** for version control and collaboration
- **GitHub Pages and Jekyll** for publishing static sites (this one!)
- **GitHub Actions** for continuous integration and automating routine tasks

## Questions I'm still exploring

- How do you keep security scans fast enough that developers don't skip them?
- What is the right balance between blocking a build and just warning?
- How do small teams adopt DevSecOps without a dedicated security engineer?
