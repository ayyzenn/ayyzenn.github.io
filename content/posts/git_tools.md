---
title: "GitHub CLI and Personal Access Tokens: What I Use Daily"
description: "How I create a GitHub personal access token and use the gh CLI for repos, issues, PRs, and Actions from the terminal."
author: "Saad"
date: 2021-09-04
tags: ["github-cli", "github", "git", "arch-linux", "ubuntu"]
categories: ["DevOps"]
---

## Why I Bother With This

I got tired of opening the browser every time I wanted to create a repo, check a PR, or trigger a workflow. **GitHub CLI** (`gh`) lets me do most of that from the terminal. **Personal Access Tokens (PATs)** are how Git authenticates when you push over HTTPS.

This post covers both — how I generate a PAT and how I use `gh` day to day.

---

## Creating a Personal Access Token (PAT)

A PAT is basically a password for the command line.

1. GitHub → profile photo → **Settings**
2. **Developer settings** → **Personal access tokens** → **Fine-grained tokens**
3. **Generate new token**
4. Give it a name you'll recognize later
5. Set an expiration date
6. Under **Repository access**, pick the repos it should work on
7. Under **Permissions**, set **Contents** to **Read and write** (that's what pushing needs), plus anything else you need
8. **Generate token** — copy it now, you won't see it again

When `git push` asks for a password, paste the token.

> [!NOTE]
> GitHub still has the older **Tokens (classic)** too. For those, check the **repo** scope. Fine-grained tokens are better because you can limit them to specific repos.

> [!CAUTION]
> Treat it like a password. Don't commit it to a repo or paste it in chat.

---

## Install GitHub CLI

**Arch Linux:**

```bash
sudo pacman -S github-cli
```

It's in the official repos, so no AUR helper needed.

**Ubuntu:**

```bash
sudo apt update
sudo apt install gh
```

Ubuntu's package can be a few versions behind. For the newest one, use GitHub's own apt repo from the [official install guide](https://github.com/cli/cli/blob/trunk/docs/install_linux.md).

Check:

```bash
gh --version
```

## Log In

```bash
gh auth login
```

Follow the prompts — I usually pick GitHub.com, HTTPS, and browser login. When it asks whether to authenticate Git with your GitHub credentials, say yes. Then `git push` over HTTPS works without pasting a PAT.

Confirm:

```bash
gh auth status
```

---

## Commands I Actually Use

### Repos

```bash
gh repo create my-repo --public
gh repo clone username/repository
gh repo fork username/repository
```

### Issues and PRs

```bash
gh issue list
gh issue create --title "Bug Report" --body "What went wrong"
gh pr list
gh pr merge 123 --squash --delete-branch
```

### GitHub Actions

```bash
gh run list
gh workflow run workflow-name.yml
gh run view --log
```

---

## Git + gh Together

I still use plain Git for commits and pushes. `gh` handles the GitHub-specific stuff.

A PR needs its own branch, so I make one before committing:

```bash
git clone https://github.com/username/repository.git
cd repository
git switch -c new-feature
git add .
git commit -m "Add new feature"
git push -u origin new-feature
```

Then open a PR without leaving the terminal:

```bash
gh pr create --title "New feature" --body "What this changes"
```

---

## Bottom Line

PAT for auth, `gh` for GitHub tasks, Git for everything else. That's my setup and it saves me a lot of clicking.
