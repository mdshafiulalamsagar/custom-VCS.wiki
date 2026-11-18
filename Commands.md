# Command Reference

## Identity

### `sagargit config <name> <email>`

Saves your identity globally at `~/.sagargitconfig`. Required before first commit.

```bash
sagargit config "MD Shafiul Alam Sagar" "sagar@example.com"
```

## Repository

### `sagargit init`

Creates `.sagargit/` structure, writes `HEAD → refs/heads/main`, and generates a default `.ignore` file if one is missing.

```bash
sagargit init
```

## Staging & Committing

### `sagargit add <path>`

Hashes files into blobs and records them in the staging area. Respects `.ignore`.

```bash
sagargit add .
sagargit add src/main.go
```

### `sagargit commit -m "<message>"`

Creates a commit from the current tree. Staging area must not be empty.

```bash
sagargit commit -m "Add login page"
```

## History

### `sagargit log`

Full commit history.

```bash
sagargit log
```

### `sagargit log --oneline`

Compact one-line-per-commit view.

```bash
sagargit log --oneline
```

### `sagargit log -n <count>`

Limit output to last N commits. Combine with `--oneline`.

```bash
sagargit log -n 3
sagargit log --oneline -n 5
```

## Push

### `sagargit push <url> <username> <token>` (first time)

Caches credentials and pushes to GitHub.

```bash
sagargit push https://github.com/you/repo.git your-username ghp_xxxxx
```

### `sagargit push` (subsequent)

Uses cached credentials.

```bash
sagargit push
```

### `sagargit push -f` (force)

Overwrites remote history. Use carefully.

```bash
sagargit push -f
```

## Plumbing

| Command | Purpose |
|---|---|
| `sagargit hash-object <file>` | Hash a file as a blob and save it |
| `sagargit cat-file -p <hash>` | Print the content of an object |
| `sagargit write-tree` | Generate a tree object from working dir |