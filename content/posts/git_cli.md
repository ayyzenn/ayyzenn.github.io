---
title: "GitHub from the Command Line: How I Push My Code"
description: "How I install Git, set it up, and clone, commit, and push to GitHub from the terminal on Arch and Ubuntu."
author: "Saad"
date: 2021-09-03
tags: ["git", "github", "arch-linux", "ubuntu"]
categories: ["DevOps"]
---

## Why I Use GitHub

I use **Git** to track changes in my code and **GitHub** to host it online. Git runs on my machine. GitHub is the website that stores my repos and lets me share them.

If you're new: Git is the tool, GitHub is where the repos live.

## Install Git

**Ubuntu:**

```bash
sudo apt update
sudo apt install git
```

**Arch Linux:**

```bash
sudo pacman -S git
```

Check it worked:

```bash
git --version
```

## Set Your Name and Email

Git attaches this info to every commit, so set it before your first commit:

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"
```

Make `main` the default branch name for new repos (GitHub uses `main` too):

```bash
git config --global init.defaultBranch main
```

Verify:

```bash
git config --list
```

## Clone a Repo

Before adding files, clone the repo you want to work on. If it's a new project, create the repo on GitHub first.

```bash
git clone https://github.com/githubusername/repository
cd repository
```

Copy the URL from your repo page on GitHub (the green **Code** button).

## Add, Commit, Push

After you add or edit files, check what changed:

```bash
git status
```

Then:

```bash
git add .
git commit -m "Describe what you changed"
git push origin main
```

If your default branch is `master`, use that instead of `main`.

## Logging In When You Push

GitHub will ask for your username and a password. The password has to be a [Personal Access Token (PAT)](/posts/git_tools/) — your account password does not work for Git over HTTPS.

> [!TIP]
> To skip pasting a token every time, run `gh auth login` from [GitHub CLI](/posts/git_tools/) and say yes when it asks to authenticate Git. Or use SSH: add your public key (`~/.ssh/id_ed25519.pub`) under GitHub **Settings → SSH and GPG keys**, test with `ssh -T git@github.com`, and clone with the `git@github.com:githubusername/repository.git` URL instead.

## That's It

That's the workflow I use every time: clone, edit, add, commit, push. Nothing fancy, but it gets the job done.
