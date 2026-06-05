# homebrew-tap Wiki

Welcome to the [1shooperman/homebrew-tap](https://github.com/1shooperman/homebrew-tap) wiki.

## What is Homebrew?

[Homebrew](https://brew.sh) is a free, open-source package manager for macOS and Linux. It lets you install and manage software from the command line.

## What is a Tap?

A [tap](https://docs.brew.sh/Taps) is a third-party Homebrew repository. Tapping it makes all its formulae available to install.

```sh
brew tap 1shooperman/tap
```

## Trusting this tap

Homebrew may warn that this tap is untrusted. To silence it:

```sh
brew trust --tap 1shooperman/tap
```

## Available Formulae

### cli-tools

Shell utilities for git hygiene, GPG cache warming, and Claude plugin security analysis.

**Install:**
```sh
brew install 1shooperman/tap/cli-tools
```

**Tools:**

| Tool | Description |
|---|---|
| `gitprune` | Remove local branches whose remotes are gone. `--force` also deletes unmerged branches and runs GC. |
| `gitrefresh` | Checkout a branch (default `main`), pull latest, run `gitprune` twice. |
| `cache-gpg` | Warm the GPG agent cache via a test clearsign. |
| `sast` | Scan Claude plugin YAML frontmatter for risky tool/fetch permissions. |

Source: [1shooperman/cli-tools](https://github.com/1shooperman/cli-tools)
