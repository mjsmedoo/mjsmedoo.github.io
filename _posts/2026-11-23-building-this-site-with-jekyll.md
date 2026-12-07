---
title: "How I built this site with Jekyll and GitHub Pages"
excerpt: "From an empty repository to a published site: the steps, the theme, and what I learned."
categories:
  - jekyll
tags:
  - jekyll
  - github-pages
---

This site is the "Building a Website" assignment from my DevSecOps course. Here's how it came together.

## 1. Create the repository

GitHub Pages serves a personal site from a repository named **`username.github.io`**. Everything pushed to its `main` branch becomes the website.

## 2. Scaffold the site

Jekyll turns Markdown files into a static HTML website. A new site starts with:

```bash
gem install bundler jekyll
jekyll new my-site
```

## 3. Use the GitHub Pages gem

GitHub Pages runs a specific version of Jekyll with a fixed set of plugins. To build locally with exactly the same versions, the `Gemfile` uses the GitHub Pages gem instead of plain Jekyll:

```ruby
gem "github-pages", group: :jekyll_plugins
```

## 4. Preview locally

```bash
bundle install
bundle exec jekyll serve
```

The site appears at `http://localhost:4000` and rebuilds every time I save a file. Checking changes here before pushing is the website version of "shift left".

## 5. Pick a theme

GitHub Pages supports a list of built-in themes, plus any public theme through the **Jekyll Remote Theme** plugin. I chose [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes), loaded in `_config.yml`:

```yaml
remote_theme: "mmistakes/minimal-mistakes@4.26.2"
minimal_mistakes_skin: "air"
```

Then I customised it with my own colours, a coloured navigation bar, card-style post previews and project cards in `assets/css/main.scss`.

## 6. Add content

Pages live in `_pages/` and posts live in `_posts/` with names like `2026-11-23-building-this-site-with-jekyll.md`. The date in the filename becomes the post date.

## 7. Push and publish

```bash
git add .
git commit -m "Build personal site"
git push
```

Then in **Settings → Pages** I set the source to *Deploy from a branch*, `main`, `/ (root)`. A minute later the site was live.

## What I learned

- Front matter (the YAML block at the top of each file) controls almost everything.
- Pinning the theme version (`@4.26.2`) means an upstream change can't break my site without warning. That's the same idea as pinning dependencies in any project.
