# Welcome to SagarGit Wiki

**SagarGit** is a lightweight custom Version Control System built from scratch in Go. It stores blobs, trees, and commits using the same SHA-1 + Zlib object model as Git — but inside its own `.sagargit` directory.

## 📚 Documentation

| Page | What's inside |
|---|---|
| [Installation](Installation) | How to install SagarGit on your machine |
| [Quick Start](Quick-Start) | Get up and running in 5 minutes |
| [Commands](Commands) | Full command reference |
| [How It Works](How-It-Works) | Architecture and object model |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [FAQ](FAQ) | Frequently asked questions |

## What is SagarGit?

SagarGit is a **learning project** — not a replacement for Git. It exists to show how Git actually works under the hood:

- Every object is `header + body`, SHA-1 hashed, then Zlib-compressed
- Objects are stored in `.sagargit/objects/<xx>/<hash>`
- Staging area lives in a JSON file
- Commits form a linked list via `parent` pointers

## Quick Example

```bash
sagargit config "Your Name" "you@example.com"
sagargit init
sagargit add .
sagargit commit -m "First commit"
sagargit log --oneline
```

## Links

- [Source code](https://github.com/mdshafiulalamsagar/custom-VCS)
- [Report an issue](https://github.com/mdshafiulalamsagar/custom-VCS/issues)

---

**Author:** [MD Shafiul Alam Sagar](https://github.com/mdshafiulalamsagar)