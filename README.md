# dwcleaner

Interactive disk space cleaner for macOS. Finds caches, stale AI tool data, duplicate VS Code extensions, and the silent `.git` trap — with a preview-before-delete workflow.

Built as the `clean` command of the **dw** CLI namespace.

## Quick Start

```bash
# Clone and install
git clone https://github.com/dwindiramadhana/dwcleaner.git
cd dwcleaner
sudo ln -s "$(pwd)/dw" /usr/local/bin/dw
```

That's it. Now run:

```bash
dw clean
```

## Commands

| Command | Description |
|---|---|
| `dw clean` | Interactive cleanup menu (preview, pick, confirm, delete) |
| `dw scan` | Preview only — shows everything reclaimable without deleting |
| `dw size` | Quick disk space check |
| `dw hogs` | Find top 20 largest folders in home directory |
| `dw git-trap` | Check for accidental `.git` in home directory |
| `dw install` | Symlink `dw` to `/usr/local/bin` |
| `dw uninstall` | Remove the symlink |
| `dw --version` | Show version |
| `dw --help` | Show all commands |

## How `dw clean` works

The scanner finds reclaimable items across four categories:

### 1. `.git` trap detection

If your home directory is accidentally a git repository (common misfire from running `git init` in `~`), it flags it immediately. This was the original reason this tool exists — a silent 52 GB `.git/objects` folder.

### 2. Tier 1 — Safe caches (auto-regenerate)

Pure caches that rebuild automatically on next use. Zero risk.

| Cache | Rebuilt by |
|---|---|
| `.cache` | System / SDK tools |
| `.npm` | `npm install` |
| `.bun` | `bun install` |
| `.gradle` | Next Gradle build |
| `.gemini` | Gemini CLI |
| `.codeium` | Codeium extension |
| `.codex` | Codex CLI |
| `.dartServer` | Dart/Flutter analysis |
| `.cargo/registry` | `cargo build` |
| `.claude/transcripts` | New conversations |
| `.claude/todos` | New task lists |
| `.claude/file-history` | New edits |

### 3. Tier 2 — Reinstallable toolchains

Larger items that require manual effort to restore (Node.js via nvm, Rust via rustup, Android SDK, etc.). Listed but not included in the default cleanup.

### 4. Extensions — individual audit

Each VS Code extension is listed individually with smart flags:

| Flag | Meaning |
|---|---|
| **DUPLICATE** | Old version left behind after an update. Safe to remove. |
| **STALE** | Not modified in >90 days. Review before removing. |
| **UNUSED** | Not modified in >180 days. Likely a test or trial extension. |

Deleting an extension only removes the installed package — your settings for it are preserved in VS Code's global state. Reinstalling picks up where you left off.

## Interactive menu options

After scanning, choose how to clean:

```
 Your choice [a/1/d/s/c] (default: 1):
```

| Option | What it does |
|---|---|
| `1` | Clean Tier 1 caches only (safe, recommended) |
| `a` | Clean everything listed |
| `d` | Remove duplicate extensions only |
| `s` | Remove stale + duplicate extensions |
| `4,7,19` | Remove specific items by index number |
| `c` | Cancel |

Everything shows a confirmation preview before any deletion.

## Examples

```bash
# Quick check — what's eating disk space?
dw scan

# Remove safe caches
dw clean
# → press 1 → press y

# Clean up duplicate and stale extensions only
dw clean
# → press s → press y

# Quick disk space check
dw size

# Find the biggest folders
dw hogs
```

## Uninstall

```bash
dw uninstall
rm -rf ~/CascadeProjects/dwcleaner   # or wherever you cloned it
```

## Why `dw`?

`dw` is the CLI namespace for [Dwindi](https://github.com/dwindiramadhana) tools. It follows the same pattern as `git`, `docker`, or `mo` (Mole) — one command, many subcommands. Future tools will live under the same `dw` entry point as new subcommands.

## Requirements

- macOS (uses `stat -f`, `du -sk`, and Apple's filesystem layout)
- Bash 4+

## License

MIT
