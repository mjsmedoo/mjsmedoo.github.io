# Personal website (Jekyll + GitHub Pages)

The "Building a Website" assignment from Coursera's *Introduction to DevSecOps* (Johns Hopkins University).

- **Generator:** Jekyll, through the `github-pages` gem (see `Gemfile`)
- **Theme:** [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes), loaded as a Jekyll Remote Theme, with the "air" skin and custom styles in `assets/css/main.scss`
- **Content:** 6 pages in `_pages/` (About, Projects, DevSecOps Notes, Toolbox, Resources, Contact), plus Posts, Tags and Categories archives, and 6 blog posts in `_posts/`

## Publish it

1. (Done: `_config.yml` already uses the username `mjsmedoo`.)
2. On GitHub, create a **public** repository named exactly `mjsmedoo.github.io`. Leave it empty: no README, license or .gitignore.
3. From this folder, run:

   ```powershell
   git init -b main
   git add .
   git commit -m "Build personal site with Jekyll"
   git remote add origin https://github.com/mjsmedoo/mjsmedoo.github.io.git
   git push -u origin main
   ```

4. In the repository, open **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/ (root)`**, then click **Save**.
5. Wait a few minutes. The **Actions** tab shows the "pages build and deployment" run. When it's green, open `https://mjsmedoo.github.io/`.

## Preview locally (optional)

Install Ruby+Devkit from <https://rubyinstaller.org/> and run `ridk install` once. Then, in this folder:

```powershell
gem install bundler
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>.
