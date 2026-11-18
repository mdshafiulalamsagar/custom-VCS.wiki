# Installation

## Requirements

- **Go 1.21 or newer** installed
- Git (only if you plan to clone the repo)

Check Go version:

```bash
go version
```

## Option 1 — One-step install (recommended)

```bash
go install github.com/mdshafiulalamsagar/custom-VCS@latest
```

Make sure your Go bin folder is on `PATH`.

**Linux / macOS:**

```bash
export PATH=$PATH:$(go env GOPATH)/bin
echo 'export PATH=$PATH:$(go env GOPATH)/bin' >> ~/.bashrc
```

**Windows (PowerShell):**

```powershell
$env:Path += ";$(go env GOPATH)\bin"
```

## Option 2 — Build from source

```bash
git clone https://github.com/mdshafiulalamsagar/custom-VCS.git
cd custom-VCS
go build -o sagargit .
sudo mv sagargit /usr/local/bin/
```

## Verify the install

```bash
sagargit
```

You should see:

```
Usage: sagargit <command>
```

## Troubleshooting

**`sagargit: command not found`**

- Go bin folder is not in PATH → add the export line shown above
- Or run with `./sagargit` from the folder where you built it

**`go: command not found`**

- Install Go from https://go.dev/dl/