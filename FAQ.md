# FAQ

## Is SagarGit a replacement for Git?

**No.** It is a learning project that reimplements Git's internals. It's not production-ready.

## Does it work with real Git?

Partially. Object format is identical (SHA-1 + Zlib), and `push` uses `go-git` under the hood. But `clone`, `fetch`, `pull`, and branching are not implemented.

## Can I have branches?

No. Only `main` exists in this version.

## Can I merge?

No. Merging isn't implemented.

## Can I diff two commits?

Not yet. Use `cat-file` to inspect each object manually.

## What does `.ignore` support?

- One pattern per line
- Exact filenames
- Relative paths
- No globs (`*.log` doesn't work yet)

## Where are my credentials stored?

| File | Contains | Permission |
|---|---|---|
| `~/.sagargitconfig` | Name + email | 0644 |
| `.sagargit/config.json` | URL, username, PAT | 0600 |

Never commit `.sagargit/config.json` to a public repo.

## Does push use SSH?

No — HTTPS with Personal Access Token only.

## Can I use it on Windows?

Yes. There's an OS-specific PATH snippet in [Installation](Installation).

## What Go version do I need?

Go 1.21 or newer.

## How do I uninstall?

Delete the binary (wherever `go install` put it). Optionally delete `~/.sagargitconfig`.

## Something's broken. Where do I ask?

Open an issue: https://github.com/mdshafiulalamsagar/custom-VCS/issues