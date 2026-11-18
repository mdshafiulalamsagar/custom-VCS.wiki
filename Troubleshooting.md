# Troubleshooting

## `sagargit: command not found`

**Cause:** Go bin folder isn't in your `PATH`.

**Fix (Linux/macOS):**

```bash
export PATH=$PATH:$(go env GOPATH)/bin
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> ~/.bashrc
source ~/.bashrc
```

**Quick workaround:** run `./sagargit` from the folder where you built it.

## `Nothing to commit! Staging area is empty.`

**Cause:** You ran `commit` without `add`.

**Fix:**

```bash
sagargit add .
sagargit commit -m "message"
```

## `Error: Identity not configured.`

**Cause:** No `~/.sagargitconfig` found.

**Fix:**

```bash
sagargit config "Your Name" "you@example.com"
```

## `No saved credentials found.`

**Cause:** `.sagargit/config.json` missing.

**Fix:** push with credentials once:

```bash
sagargit push https://github.com/you/repo.git your-username ghp_xxxxx
```

## `Failed to push: authentication required`

**Cause:** Personal Access Token expired or revoked.

**Fix:** create a new PAT at https://github.com/settings/tokens (scope: `repo`), then push with it once.

## `Failed to push: non-fast-forward`

**Cause:** Remote has commits your local doesn't have.

**Fix (overwrites remote):**

```bash
sagargit push -f
```

## `Not a sagargit repository`

**Cause:** No `.sagargit/` folder in current directory.

**Fix:** `cd` into the right folder, or run `sagargit init`.