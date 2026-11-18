# How SagarGit Works

SagarGit reimplements Git's internal object model from scratch.

## The 3 Object Types

| Type | Header | Body |
|---|---|---|
| **blob** | `blob <size>\x00` | Raw file bytes |
| **tree** | `tree <size>\x00` | `<mode> <name>\x00<20-byte hash>` per entry |
| **commit** | `commit <size>\x00` | `tree`, `parent`, `author`, `committer`, blank line, message |

Every object is:

1. Prefixed with `<type> <size>\x00`
2. Hashed with **SHA-1** → this becomes the object's address
3. Compressed with **Zlib**
4. Written to `.sagargit/objects/<first-2-chars>/<remaining-38-chars>`

This is the exact same scheme Git uses.

## Storage Layout

```
.sagargit/
├── HEAD
├── config.json
├── index
├── objects/
│   └── <xx>/
│       └── <38-char hash>
└── refs/
    └── heads/
        └── main
```

## The Commit Chain

Each commit stores the hash of its parent. `sagargit log` walks this chain from `main` backwards until it hits a commit with no parent.

## The Staging Area

`.sagargit/index` is a simple JSON file:

```json
{
  "entries": {
    "main.go": "a1b2c3d4...",
    "README.md": "0f9e8d7c..."
  }
}
```

`add` writes into it. `commit` reads it to verify something is staged.

## The `.ignore` Engine

One pattern per line. Lines starting with `#` are comments. Matching is by exact name or relative path.

Default contents:

```
.sagargit
.git
sagargit
.ignore
```

## Push

`push` uses the `go-git` library to open `.sagargit` as if it were a real Git repo, then uploads standard packfiles to GitHub.