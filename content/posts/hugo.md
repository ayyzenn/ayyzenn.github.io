---
title: "Hugo: The Static Site Generator I Use for This Blog"
description: "Why I use Hugo for this blog, and how I set it up with PaperMod and deploy it to GitHub Pages with GitHub Actions."
author: "Saad"
date: 2020-12-03
tags: ["hugo", "github", "github-actions", "linux"]
categories: ["Others"]
---

## Why I Picked Hugo

I wanted a blog that loads fast, doesn't need a database, and lets me write posts in Markdown. **Hugo** does exactly that — it builds plain HTML files from my content, and I host them on GitHub Pages.

No WordPress, no PHP, no MySQL. Just markdown files and a `hugo` command.

## What I Like About It

- **Fast builds** — my whole site compiles in under a second
- **Markdown posts** — write in any editor, commit to Git
- **Themes** — I'm using PaperMod
- **GitHub Pages** — free hosting, deploys on push

## How I Set Up Hugo

### 1. Install Hugo

#### On Arch Linux

```bash
sudo pacman -S hugo
```

This is usually up to date and works fine with PaperMod. If your theme uses Sass/SCSS, you need the **extended** edition instead: get it from the GitHub releases page (see the Ubuntu `.deb` steps below, or the `hugo_extended_..._linux-amd64.tar.gz` file).

#### On Ubuntu

The `hugo` package from `apt` is often quite old, and some themes (PaperMod included) need a newer Hugo. Use one of these instead.

Snap (installs the extended edition and keeps it updated):

```bash
sudo snap install hugo
```

Or install the extended `.deb` from the [GitHub releases page](https://github.com/gohugoio/hugo/releases). Replace `0.171.0` with the latest version listed there:

```bash
wget https://github.com/gohugoio/hugo/releases/download/v0.171.0/hugo_extended_0.171.0_linux-amd64.deb
sudo dpkg -i hugo_extended_0.171.0_linux-amd64.deb
```

You also need Git (for the theme and for GitHub):

```bash
sudo apt install git      # Ubuntu
sudo pacman -S git        # Arch
```

#### On macOS (Using Homebrew)
```bash
brew install hugo
```

Alternatively, you can download the latest binary from [Hugo's official GitHub releases](https://github.com/gohugoio/hugo/releases).

Check that it works:

```bash
hugo version
```

### 2. Create a New Hugo Site

```bash
hugo new site my-blog
cd my-blog
```

This will generate a new Hugo project with the default folder structure. The main config file is `hugo.toml` (older guides call it `config.toml`).

### 3. Add a Theme

Hugo supports themes, which you can find at [Hugo Themes](https://themes.gohugo.io/). I add the theme as a **git submodule** in the `themes` directory, so it's easy to update later:

```bash
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/hugo-PaperMod
```

Then, edit `hugo.toml` and set the theme and your site URL:

```toml
baseURL = "https://yourusername.github.io/"
title = "My Blog"
theme = "hugo-PaperMod"
```

To update the theme later:

```bash
git submodule update --remote --merge
```

### 4. Create Content

Generate a new post using:

```bash
hugo new content posts/my-first-post.md
```

Edit the Markdown file in `content/posts/` and add your content. New posts start with `draft: true` in the front matter. Change it to `draft: false` when you want the post to be published.

### 5. Start the Local Server

Run the Hugo development server:

```bash
hugo server --noHTTPCache
```

Visit `http://localhost:1313` to see your site in action. To also see draft posts, run `hugo server -D`.

### 6. Build and Deploy

To generate static files for deployment, run:

```bash
hugo
```

This will create a `public/` folder containing your site's HTML files. You don't need to commit it, because GitHub Actions builds the site for you (see below). Add it to `.gitignore`:

```bash
echo "public/" >> .gitignore
echo ".hugo_build.lock" >> .gitignore
```

## Hosting on GitHub Pages

To host your Hugo site on GitHub Pages, follow these steps:

### 1. Create a GitHub Repository

1. Go to [GitHub](https://github.com) and log in.
2. Click the **+** icon in the top-right corner and select **New repository**.
3. Enter a repository name: **yourusername.github.io** (replace `yourusername` with your actual GitHub username).
4. Click **Create repository**.

### 2. Create a GitHub Actions Workflow for Deployment

Create a workflow directory and a YAML configuration file in your main Hugo site directory (the folder with `hugo.toml`):

```bash
mkdir -p .github/workflows
touch .github/workflows/hugo.yaml
```

### 3. Add the GitHub Actions Workflow Configuration

Edit `.github/workflows/hugo.yaml` and add the following content. Set `HUGO_VERSION` to the same version you use locally (`hugo version`), and change `master` to `main` if that's your branch name:

```yaml
name: Deploy Hugo site to Pages

on:
  push:
    branches:
      - master
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      HUGO_VERSION: 0.171.0
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v5
        with:
          submodules: recursive
          fetch-depth: 0
      - name: Install Hugo CLI
        run: |
          wget -O ${{ runner.temp }}/hugo.deb https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb \
          && sudo dpkg -i ${{ runner.temp }}/hugo.deb
      - name: Install Dart Sass
        run: sudo snap install dart-sass
      - name: Setup GitHub Pages
        id: pages
        uses: actions/configure-pages@v6
      - name: Install Node.js Dependencies
        run: "[[ -f package-lock.json || -f npm-shrinkwrap.json ]] && npm ci || true"
      - name: Build Hugo Site
        env:
          HUGO_CACHEDIR: ${{ runner.temp }}/hugo_cache
          HUGO_ENVIRONMENT: production
        run: |
          hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
      - name: Upload Site Artifacts
        uses: actions/upload-pages-artifact@v5
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

### 4. Configure the Repository for GitHub Pages

Do this before your first push, otherwise the first deploy fails.

1. Go to the **Settings** tab of your repository.
2. Open the **Pages** section (**Settings > Pages**).
3. Under **Build and deployment**, change the **Source** to **GitHub Actions**.

### 5. Push Your Site

Then add your Hugo site files (not `public/`) to the repository, commit, and push:

```bash
git branch -M master
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.github.io.git
git push -u origin master
```

### 6. Check Deployment Status

1. In your GitHub repository, navigate to **Actions** from the main menu.
2. Look for the workflow named **Deploy Hugo site to Pages**.
3. Once the deployment is complete, the status indicator should turn **green**.

### 7. Verify Your GitHub Pages Site

Your site will be available at:

```text
https://yourusername.github.io/
```

(replace `yourusername` with your GitHub username).

## Conclusion

That's how this site runs — Hugo locally, GitHub Pages in production. If you want a simple personal blog without managing a CMS, Hugo is worth trying.
