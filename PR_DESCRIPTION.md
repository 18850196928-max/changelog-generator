## Solution for Bounty #1: CHANGELOG Generator

### What
A bash script that automatically generates a structured `CHANGELOG.md` from git history since the last tag.

### How It Works
1. Finds the most recent git tag
2. Collects all commits since that tag
3. Auto-categorizes using conventional commit prefixes:
   - `feat:`, `add:`, `new:` → **Added**
   - `fix:`, `bug:`, `patch:` → **Fixed**
   - `remove:`, `drop:`, `delete:` → **Removed**
   - Everything else → **Changed**
4. Outputs a properly formatted `CHANGELOG.md` in Keep a Changelog format

### Acceptance Criteria
- ✅ Works via `bash changelog.sh`
- ✅ Fetches commits since the last git tag
- ✅ Auto-categorizes into Added / Fixed / Changed / Removed
- ✅ Outputs properly formatted CHANGELOG.md
- ✅ Tested on a real repo (see sample below)
- ✅ README with 2-step setup

### Sample Output (tested on this repo itself)
```
# Changelog

## [v1.0.0] - 2026-05-24

### Added
  - feat: add --dry-run flag

### Fixed
  - fix: correct categorization regex

Done! 2 commits categorized:
  Added:   1
  Fixed:   1
  Changed: 0
  Removed: 0
```

### Options
| Flag | Description |
|------|-------------|
| `--output FILE` | Output file (default: CHANGELOG.md) |
| `--since TAG` | Start from a specific tag |
| `--dry-run` | Print to stdout instead of writing |
| `--help` | Show usage |
