# Quick Start (5 minutes)

Get a working SagarGit repository in 5 minutes.

## Step 1 — Set your identity (once per machine)

```bash
sagargit config "Your Name" "you@example.com"
```

This saves to `~/.sagargitconfig`.

## Step 2 — Create a project

```bash
mkdir my-project
cd my-project
echo "# My Project" > README.md
```

## Step 3 — Initialize

```bash
sagargit init
```

This creates `.sagargit/` and a default `.ignore` file.

## Step 4 — Stage changes

```bash
sagargit add .
```

## Step 5 — Commit

```bash
sagargit commit -m "Initial commit"
```

## Step 6 — See history

```bash
sagargit log --oneline
```

Example output:

```
a1b2c3d Initial commit
```

## Step 7 (optional) — Push to GitHub

First time:

```bash
sagargit push https://github.com/you/repo.git your-username ghp_xxxxx
```

Next time:

```bash
sagargit push
```

Done!