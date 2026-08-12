# Package Recommender CLI — Project Guide

A command-line tool that scans a project directory, detects the language(s) and package manager(s) in use, asks the user what kind of package they need, and returns a ranked, annotated shortlist of real candidates — with maintenance/security status, a match score, docs links, and one-command install.

---

## 1. High-Level Flow

```
$ pkgrec

1. Scan current directory + subdirectories
2. Detect language(s) present (Python, Go, Rust, Java, JS/TS, ...)
3. If multiple languages found → ask user which one to search in
   If only one found → auto-select it and notify the user
4. Detect the package manager for that language from manifest/lockfiles
5. Prompt: "What do you need?" (e.g. "pdf generator")
6. Query the language's package registry API for candidates
7. Score + rank candidates (semantic match, health, security, conflicts)
8. Display top 10 in a navigable list (arrow keys, select with Enter)
9. On selection: confirm → install via detected manager
10. Print success message + docs link
```

---

## 2. Feature Breakdown

### 2.1 Directory Scanning & Language Detection

**What it does:** Walks the target directory tree and looks for manifest files rather than guessing from source file extensions (more reliable, no false positives from vendored/generated code).

| Language | Manifest signal(s) |
|---|---|
| Python | `pyproject.toml`, `requirements.txt`, `Pipfile`, `setup.py` |
| JavaScript/TypeScript | `package.json` |
| Go | `go.mod` |
| Rust | `Cargo.toml` |
| Java | `pom.xml`, `build.gradle`, `build.gradle.kts` |

**Implementation approach:**
- Use `os.walk()` or `pathlib.Path.rglob()`, skipping common noise directories (`.git`, `node_modules`, `venv`, `target`, `__pycache__`, `.mypy_cache`, etc.).
- Build a set of detected languages based on which manifest files were found.
- If the set has one entry → auto-select and print `"Detected Python project — proceeding."`
- If the set has multiple entries → present a select prompt (`questionary.select`) listing detected languages.

**Solves:** "get context of a directory," "detect if Python/Go/Rust/Java," "single language = auto-notify, multiple = ask."

---

### 2.2 Package Manager Detection (No Guessing Needed)

You don't need a heuristic/ML detector — the manifest + lockfile combination tells you directly:

| Language | Manifest | Lockfile present | → Manager |
|---|---|---|---|
| Python | `pyproject.toml` w/ `[tool.poetry]` | `poetry.lock` | Poetry |
| Python | `pyproject.toml` w/ `[tool.pdm]` | `pdm.lock` | PDM |
| Python | `requirements.txt` only | — | pip |
| JS/TS | `package.json` | `package-lock.json` | npm |
| JS/TS | `package.json` | `yarn.lock` | Yarn |
| JS/TS | `package.json` | `pnpm-lock.yaml` | pnpm |
| Go | `go.mod` | `go.sum` | go modules |
| Rust | `Cargo.toml` | `Cargo.lock` | cargo |
| Java | `pom.xml` | — | Maven |
| Java | `build.gradle` | — | Gradle |

**Implementation approach:** A simple lookup table/dict, checked in priority order. This resolves your open question — automatic detection is fully achievable and doesn't need machine learning.

**Solves:** "I don't know how to automatically detect package manager but if it can, let's do that."

---

### 2.3 Package Data Source (Registries, Not Scraping)

Instead of scraping npm's website (slow, fragile, ToS-risky, and no one should mirror millions of packages locally), query the **free public registry APIs** directly and cache results locally.

| Language | Registry API |
|---|---|
| Python | PyPI JSON API — `https://pypi.org/pypi/{package}/json` |
| JS/TS | npm Registry API — `https://registry.npmjs.org/{package}` |
| Rust | crates.io API — `https://crates.io/api/v1/crates/{package}` |
| Java | Maven Central Search API |
| Go | pkg.go.dev + proxy.golang.org |

**Search strategy:** These registries support text search endpoints (e.g., npm's `/-/v1/search?text=`). Use that to pull an initial candidate pool (e.g., top 30–50 results for the query), then re-rank locally with your own scoring (below) rather than trusting the registry's default sort.

**Local caching:** Store fetched package metadata in a local SQLite DB or JSON cache with a TTL (e.g., 24h), so repeated searches don't re-hit the network every time.

**Solves:** "database that scrapes packages from a site like npm" — reframed as a live-query + cache system, which is faster, more accurate, and doesn't require maintaining a stale mirror of millions of packages.

---

### 2.4 Semantic Matching ("PyTorch-powered" search)

**What it does:** Ranks candidate packages by how well their description matches what the user asked for.

**Implementation approach:**
- Use `sentence-transformers` (a PyTorch-based embedding library) to embed the user's query (e.g. "pdf generator") and each candidate package's description.
- Rank candidates by cosine similarity between query embedding and package embedding.
- Convert similarity score to a 0–100% "match score" for display.

**Important framing:** Rebuilding Google-scale search ranking is out of scope for a CLI tool — that's a dedicated research problem. A local sentence-embedding similarity model is the right-sized version of "PyTorch + smart search" that's actually buildable, and it will feel accurate for this use case (short queries against short package descriptions).

**Solves:** "generated through PyTorch and search recommendations Google uses" → scoped down to something real and shippable. "Percentage of how closely related" → literally the similarity score.

---

### 2.5 Ranking / Prioritization Signals

Since registries don't have a review/star system like an app store, "reviews" gets reframed as a **composite health & popularity score** built from real, freely available signals:

| Signal | Source |
|---|---|
| Download counts | Registry API (PyPI stats, npm downloads API) |
| GitHub stars / forks | GitHub API (repo linked in package metadata) |
| Last commit / release date | GitHub API |
| Is the repo archived? | GitHub API (`archived: true/false` — direct signal) |
| Open issue response rate | GitHub API (issue timestamps) |
| Known vulnerabilities | OSV.dev API or GitHub Advisory Database API |

**Final ranking = weighted combination of:**
1. Semantic match score (does it do what the user asked?)
2. Health score (maintenance activity, not archived, no CVEs)
3. Popularity (downloads/stars, as a tiebreaker)
4. Compatibility (see 2.6)

**Solves:** "prioritized based on reviews" (reframed), "widely used and best-fitting = high rating" (this is exactly what the weighted score produces).

---

### 2.6 Conflict Detection with Existing Packages

**What it does:** Warns if installing a candidate would conflict with the user's existing dependencies/versions.

**Implementation approach — don't reinvent a resolver, use the manager's own dry-run:**
- `pip install --dry-run <package>` and parse the output
- `npm install <package> --dry-run`
- Cargo/Go: parse `Cargo.lock`/`go.sum` version constraints directly, since dry-run support varies

This piggybacks on the package manager's own battle-tested dependency resolution instead of trying to replicate it.

**Solves:** "eliminate conflicts" — the hard part (actual resolution logic) is delegated to tools that already do it correctly.

---

### 2.7 Maintenance Status & Security Warnings

This is the answer to your open question — **"how would a program find that a package has been disbanded or has security risks?"**

| Status | How it's detected |
|---|---|
| **Active** | Commit/release within the last ~6–12 months, repo not archived |
| **Poorly maintained** | No commits/releases in 1–2+ years, slow/no issue responses |
| **Disbanded/abandoned** | GitHub repo `archived: true`, or explicit deprecation notice in registry metadata (npm/PyPI both support marking a package "deprecated") |
| **Security risk** | Any entries returned from OSV.dev or GitHub Advisory Database for that package/version range |

**Rule:** If a package is archived, deprecated, or has an unresolved high/critical CVE, it's automatically excluded from the top 10 (or shown in a separate "not recommended" section with the reason) — never silently ranked highly.

**Display:** Each result shows a status badge (🟢 Active / 🟡 Low activity / 🔴 Abandoned) plus a one-line security note when relevant, e.g. `⚠ 1 known moderate vulnerability (CVE-2023-XXXX) — fixed in v2.1.4`.

**Solves:** the maintenance/disbanded/security detection questions directly, and the "obviously don't recommend disbanded packages" rule.

---

### 2.8 Results Display & Docs Link

Each of the top 10 results shows:
- Package name + version
- Match score (%)
- One-line "why this matches" description (can be templated from the embedding comparison + package tags/keywords)
- Maintenance status badge
- Security warning (if any)
- Docs/homepage link (pulled from registry metadata — most registries include a `homepage`/`documentation` field)

**UI:** A navigable terminal list using `questionary` or `textual` (arrow keys to move, Enter to select).

---

### 2.9 Install Flow

1. User selects a package from the list.
2. Tool shows a final confirmation prompt: `Install requests via pip? [y/N]` — even after selection, this is a cheap safeguard against installing something automatically that shouldn't be (recommender tools that silently execute installs are a real supply-chain risk).
3. Runs the install via `subprocess` using the detected manager (`pip install`, `npm install`, `cargo add`, `go get`, etc.).
4. On completion, prints:
   ```
   ✔ Installed reportlab==4.2.0 via pip
   📖 Docs: https://www.reportlab.com/docs/
   ```

**Solves:** "auto-install with the manager," "show docs link and confirm success before closing."

---

## 3. Command Structure (git-style subcommands)

Rather than one monolithic prompt-driven flow, the tool should use git-style subcommands. This also solves the "don't rescan every time" requirement — one command scans and caches the directory context, and every other command just reads from that cache until told otherwise.

### 3.1 Context Caching

- `pkgrec scan` walks the directory and writes the detected languages/managers to a local cache file, e.g. `.pkgrec/context.json` (same pattern as `.git/`), with a timestamp.
- Every other command reads from that cache if it exists and is "fresh enough" (e.g. under 24h old) instead of rescanning.
- If the cache is stale or missing, prompt: `No scan found (or scan is 3 days old) — rescan now? [Y/n]`
- A `--rescan` flag on any command forces a fresh scan regardless of cache age (like `git fetch --force`).
- `search` may auto-run `scan` implicitly only if no cache exists at all (first-run convenience). If a cache exists but is old, prompt instead of silently rescanning — silent rescans behind an expected search feel slow/unpredictable.
- Package install versions can also be cached at scan time, feeding directly into conflict detection (2.6) without re-running `pip list`/`npm list` on every search.

### 3.2 Core Commands

**`pkgrec scan`**
Walks the directory, detects languages/managers, and writes the result to the context cache. The one command that does the expensive work.

```
$ pkgrec scan
✔ Detected: Python (pip), JavaScript (npm)
  Cached to .pkgrec/context.json
```

**`pkgrec status`**
Shows the cached context without rescanning — mirrors `git status`.

```
$ pkgrec status
Languages: Python (pip), JavaScript (npm)
Last scanned: 2 hours ago
Installed packages tracked: 34
```

**`pkgrec search "<query>"`**
The main flow — prompts for language if the cache shows multiple and none was specified via flag, runs the match/rank pipeline, shows the top 10.

```
$ pkgrec search "pdf generator"
$ pkgrec search "pdf generator" --lang python   # skip the language prompt
```

**`pkgrec install <package>`**
Installs a known package directly, skipping search — still runs conflict/security checks first and shows the confirmation + docs link.

```
$ pkgrec install reportlab
⚠ reportlab has no known vulnerabilities. Install via pip? [y/N]
```

### 3.3 Additional Commands

**`pkgrec history`**
Log of packages installed through the tool, with timestamps.

**`pkgrec doctor`**
Re-checks all *already installed* project dependencies against OSV.dev/GitHub Advisory data — flags newly discovered vulnerabilities or now-abandoned packages in existing dependencies, not just new search results. Turns the tool from "find new packages" into "audit what I already have."

**`pkgrec info <package>`**
Shows the full detail card (health, security, docs link, description) for a single named package without going through search.

**`pkgrec config`**
Sets persistent preferences — default language when ambiguous, cache TTL, whether to skip the install confirmation prompt, etc. Stored in `~/.pkgrecrc` or `.pkgrec/config.toml`.

**`pkgrec cache clear`**
Clears the local registry-metadata cache (separate from the directory-context cache) for fresh data before the TTL expires.

### 3.4 Command Summary

| Command | Purpose | Uses cache? |
|---|---|---|
| `scan` | Detect languages/managers, write context cache | Writes |
| `status` | Show current cached context | Reads only |
| `search <query>` | Find & rank packages | Reads |
| `install <pkg>` | Install a known package directly | Reads |
| `info <pkg>` | Show full detail card for one package | Reads |
| `doctor` | Audit already-installed packages for new risks | Reads |
| `history` | Show past installs via the tool | Reads |
| `config` | Set persistent preferences | — |
| `cache clear` | Clear registry metadata cache | — |

---

## 4. Distribution & Installation

### 4.1 How Installation Works

`pkgrec` is a normal pip-installable Python package that registers a **console script entry point**, which is what turns `pip install pkgrec` into a globally available `pkgrec` command on the user's PATH — the same mechanism every Python CLI tool (`black`, `poetry`, `ruff`, etc.) uses.

```toml
[project]
name = "pkgrec"
version = "0.1.0"
dependencies = [
    "click",
    "questionary",
    "httpx",
    "sentence-transformers",
]

[project.scripts]
pkgrec = "pkgrec.cli:main"
```

`[project.scripts]` maps the shell command `pkgrec` to a `main()` function inside the package. Once installed, `pkgrec` works in any terminal, the same way `git` does.

### 4.2 Install Is One-Time, Like Git

This is the same mental model as `git`: you install once per machine, and the command is then available everywhere, forever, in every existing and future directory — with no reinstall needed per project or per new folder.

```bash
$ pipx install pkgrec        # ONE TIME, ever, on this machine
$ cd ~/my-python-app
$ pkgrec scan                 # just works
$ mkdir ~/brand-new-go-project && cd ~/brand-new-go-project
$ pkgrec scan                 # still just works — no reinstall
```

The only time you'd run an install command again is to *upgrade* to a newer version (`pip install --upgrade pkgrec`), same as occasionally running `brew upgrade git`.

### 4.3 pip vs. pipx

Plain `pip install pkgrec` works, but installs into whatever Python environment happens to be active, which risks dependency conflicts with other tools/projects on the same machine. The standard convention for Python CLI tools is **[pipx](https://pipx.pypa.io)** instead:

```bash
pipx install pkgrec
```

`pipx` installs each CLI tool into its own isolated virtual environment automatically, while still exposing the `pkgrec` command globally on PATH. This avoids "installing this tool broke my other project's dependencies" entirely, and is what the README should recommend as the primary install path.

### 4.4 Publishing to PyPI

To make `pip install pkgrec` / `pipx install pkgrec` work at all, the package needs to be published:

1. Build the package: `python -m build` (produces a wheel + sdist)
2. Upload with `twine upload dist/*`
3. Requires a free PyPI account + API token

Once published, anyone can install it from anywhere in the world.

### 4.5 Language of the Tool vs. Languages It Detects

Worth stating explicitly since it's a common point of confusion: **the language `pkgrec` is written in (Python) is unrelated to which project languages it can detect and analyze (Python, Go, Rust, JS, Java, etc.).** Language/manager detection (2.1, 2.2) works by reading manifest files as plain text (`go.mod`, `Cargo.toml`, `package.json`) — it never needs to execute Go, Rust, or JS code. This is the same relationship `git` has to the codebases it manages: git is written in C, but manages repos in any language, because managing a repo doesn't require running the code inside it.

The one real tradeoff: a user with zero Python on their machine needs to install Python first to use `pkgrec` (same friction a Python developer has installing a Node-based CLI tool). This is solvable later via a standalone bundled binary (see 4.7) if it becomes a real adoption barrier.

### 4.6 Homebrew Distribution (Optional, Post-v1 Polish)

Homebrew doesn't host the package's code directly — it hosts a **formula**, a small Ruby-syntax metadata file that tells Homebrew where to download the code from and how to install it. Writing a Homebrew formula does **not** mean rewriting the tool in Ruby — `pkgrec` stays 100% Python. The formula is pure installation metadata, comparable to a `Dockerfile` or `pyproject.toml`: those use their own syntax too, without changing what language the actual program is written in.

**What the formula does, conceptually:**
1. Points to the already-published PyPI release (URL + SHA256 checksum)
2. Declares Python dependencies as `resource` blocks (can be auto-generated from `pyproject.toml` via `homebrew-pypi-poet`, instead of writing them by hand)
3. Uses Homebrew's `Language::Python::Virtualenv` helper to install everything into an isolated venv (same spirit as `pipx`)
4. Symlinks the entry point so `pkgrec` ends up on the user's PATH

**Distribution path — start with your own tap:**
```bash
# You create and publish: github.com/yourusername/homebrew-pkgrec
# Users then run:
brew tap yourusername/pkgrec
brew install pkgrec
```
Getting merged into `homebrew-core` directly (so users skip the `brew tap` step, just like `brew install git`) requires meeting Homebrew's [acceptance criteria](https://docs.brew.sh/Acceptable-Formulae) — realistically a later goal once the tool has real usage/traction, not a v1 target.

**Recommended sequencing:** ship `pipx install pkgrec` first as the complete, professional distribution story. Add the Homebrew tap afterward as portfolio polish — it signals packaging/distribution maturity but isn't a blocker for a functional v1.

### 4.7 Optional Future Distribution Upgrades

- **Homebrew tap** (above)
- **Standalone binary via GitHub Releases** — bundling with `pyinstaller` or `shiv` so users don't need Python installed at all; directly solves the 4.5 friction point
- **`homebrew-core` inclusion** — once the project has enough traction to qualify

---

## 5. Suggested Tech Stack

| Concern | Tool |
|---|---|
| CLI framework | `click` or `typer` |
| Interactive prompts/nav | `questionary` or `textual` |
| Directory scanning | `pathlib` |
| HTTP requests | `httpx` or `requests` |
| Semantic matching | `sentence-transformers` (PyTorch-backed) |
| Local caching | `sqlite3` or simple JSON cache w/ TTL |
| Security data | OSV.dev API, GitHub Advisory Database API |
| Repo health data | GitHub REST API |
| Subprocess install | `subprocess.run()` |

---

## 5. Suggested Build Order (MVP → Full)

1. Directory scanner → language + manager detection (2.1, 2.2)
2. Registry API client — start with just PyPI + npm (2.3)
3. Embedding-based semantic match + percentage score (2.4)
4. Health/security scoring via GitHub API + OSV.dev (2.7)
5. Composite ranking (2.5) → top 10 output
6. CLI selection UI (2.8)
7. Conflict check via dry-run install (2.6)
8. Install + confirmation + docs link (2.9)
9. Expand language/registry coverage (Go, Rust, Java) once Python+JS path works end to end

---

## 6. Known Limitations to Communicate to Users

- "Match %" reflects semantic similarity between the query and package descriptions — it's a relative ranking signal, not a certainty guarantee.
- "Reviews" are approximated via downloads/stars/activity, since most registries don't have a review system.
- Security data depends on OSV.dev/GitHub Advisory coverage — a clean scan means "no known reported issues," not "guaranteed safe."