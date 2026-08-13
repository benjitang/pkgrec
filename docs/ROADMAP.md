# pkgrec — Build Roadmap

A week-by-week task breakdown for building `pkgrec` on a **2 sessions/week, ~6–8 hours/week** schedule. Each week has a clear goal, split into two sessions (~3–4 hrs each) so you always know what "today's task" is instead of facing the whole project at once.

Total: **12 weeks** to a fully working, installable, published CLI tool. Weeks 11–12 are optional polish and can be skipped if you want to call it done sooner.

Check off sessions as you go — this doc is meant to be your working task list, not just a reference.

---

## How to use this

- Each week = one milestone you can actually demo/test at the end of it.
- Each session = a scoped chunk that ends in something working, not half-finished.
- If a session runs short or long, that's fine — the goal is the week, not the exact hour split.
- Don't skip ahead to features in later weeks even if they sound more fun — each week builds on a working version of the last one.

---

## Week 1 — Project Skeleton + Directory Scanning
**Goal by end of week:** `pkgrec scan` runs and correctly prints detected language(s) for a test directory.

- [ ] **Session 1 (~3–4 hrs):**
  - Set up repo: `pyproject.toml`, package structure (`pkgrec/`, `pkgrec/cli.py`), git init, virtualenv
  - Install `click` (or `typer`), wire up a bare `pkgrec` command that just prints `"hello"`
  - Confirm `pip install -e .` works and `pkgrec` runs from any directory
- [ ] **Session 2 (~3–4 hrs):**
  - Write the directory scanner (`pathlib.rglob`, skip `.git`/`node_modules`/`venv`/etc.)
  - Build the manifest-file → language lookup table (2.1 in the project guide)
  - Wire it into a real `pkgrec scan` command; test against 2–3 sample project folders (make fake ones: a Python folder, a JS folder, a mixed folder)

**Reference:** Guide §2.1

---

## Week 2 — Package Manager Detection + Context Caching
**Goal by end of week:** `pkgrec scan` also detects the package manager, and writes results to a local cache file that `pkgrec status` can read back.

- [ ] **Session 1:**
  - Build the manifest+lockfile → package manager lookup table (2.2)
  - Extend `scan` to output both language and manager per detected language
- [ ] **Session 2:**
  - Design the `.pkgrec/context.json` cache format (languages, managers, timestamp)
  - Implement `pkgrec status` (reads cache, no rescan)
  - Add staleness check + `--rescan` flag logic (3.1)

**Reference:** Guide §2.2, §3.1
**Demo at end of week:** `pkgrec scan` → `pkgrec status` shows cached results; running `status` in a new empty directory correctly says "no scan found."

---

## Week 3 — Registry API Clients (PyPI + npm)
**Goal by end of week:** Given a package name, you can pull real metadata (description, version, homepage, downloads) from PyPI and npm.

- [ ] **Session 1:**
  - Write a PyPI client: fetch package JSON, parse out description/version/homepage/latest release date
  - Write a PyPI **search** call to get candidate packages for a text query
- [ ] **Session 2:**
  - Same for npm (metadata fetch + search endpoint)
  - Normalize both into one common internal data shape (e.g. a `PackageCandidate` dataclass) so downstream code doesn't care which registry it came from

**Reference:** Guide §2.3

---

## Week 4 — Local Metadata Caching + Semantic Matching Setup
**Goal by end of week:** Search queries are cached locally, and you can compute a similarity score between a query and a package description.

- [ ] **Session 1:**
  - Add a local cache (SQLite or JSON+TTL) for registry lookups so repeated searches don't re-hit the network
  - Wire cache into the PyPI/npm clients from Week 3
- [ ] **Session 2:**
  - Install `sentence-transformers`, load a small embedding model
  - Write a function: given a query string + list of package descriptions, return cosine similarity scores
  - Test manually: does "pdf generator" actually rank `reportlab`/`fpdf` above unrelated packages?

**Reference:** Guide §2.3 (caching), §2.4

---

## Week 5 — Health & Security Scoring
**Goal by end of week:** For a given package, you can determine active/low-activity/abandoned status and pull known vulnerabilities.

- [ ] **Session 1:**
  - Write a GitHub API client: given a repo URL, fetch last commit date, archived status, star count
  - Turn that into a maintenance status classifier (Active / Low activity / Abandoned) per the rules in 2.7
- [ ] **Session 2:**
  - Write an OSV.dev API client: given package name + ecosystem, return known vulnerabilities
  - Combine into a single "health check" function that returns status badge + any security warnings for a package

**Reference:** Guide §2.7

---

## Week 6 — Composite Ranking + `pkgrec search` (v1, no UI polish yet)
**Goal by end of week:** `pkgrec search "<query>"` returns a real, ranked, filtered top 10 printed as plain text.

- [ ] **Session 1:**
  - Write the composite scoring function: combine semantic match + health score + popularity into one ranking (2.5)
  - Auto-exclude archived/deprecated/critical-CVE packages from ranking (2.7 rule)
- [ ] **Session 2:**
  - Wire everything into `pkgrec search`: take query → language (auto or prompt if multiple cached) → candidate pool → score → print top 10 as a plain list (name, %, one-line reason, status badge)

**Reference:** Guide §2.5, §3.2 (`search`)
**Demo at end of week:** `pkgrec search "pdf generator"` gives a real, sensible, ranked top 10 in the terminal.

---

## Week 7 — Interactive Selection UI
**Goal by end of week:** The top 10 list becomes a navigable menu instead of static text.

- [ ] **Session 1:**
  - Install `questionary` (or `textual` if you want to go further), replace the plain-text output from Week 6 with an arrow-key-navigable list
  - Each item shows match %, status badge, and short description in the list view
- [ ] **Session 2:**
  - On selection, show a detail view: full description, docs link, security notes, maintenance status
  - Add a "back to list" option

**Reference:** Guide §2.8

---

## Week 8 — Conflict Detection + Install Flow
**Goal by end of week:** Selecting a package actually installs it, with a conflict check and confirmation step first.

- [ ] **Session 1:**
  - Implement dry-run conflict checking (`pip install --dry-run`, `npm install --dry-run`) and surface warnings before confirming (2.6)
- [ ] **Session 2:**
  - Build the install confirmation prompt → `subprocess.run()` install call → success message + docs link (2.9)
  - Add `pkgrec install <package>` as a direct command too (3.2), reusing the same install logic

**Reference:** Guide §2.6, §2.9, §3.2 (`install`)
**Demo at end of week:** Full flow works start to finish — `pkgrec search` → select → confirm → installed → docs link shown.

---

## Week 9 — Remaining Commands (`doctor`, `history`, `info`, `config`)
**Goal by end of week:** The full command set from the guide exists and works.

- [ ] **Session 1:**
  - `pkgrec info <package>` — reuse the detail-view code from Week 7 as a standalone command
  - `pkgrec history` — log every install (package, manager, timestamp) to a local file, add command to display it
- [ ] **Session 2:**
  - `pkgrec doctor` — re-run health/security checks (Week 5 code) against currently installed packages instead of search results
  - `pkgrec config` + `pkgrec cache clear` — basic preference file + cache-wipe command

**Reference:** Guide §3.3, §3.4

---

## Week 10 — Testing, Error Handling, Edge Cases
**Goal by end of week:** The tool doesn't break on real-world messy input.

- [ ] **Session 1:**
  - Test against real, larger repos (not just your fake test folders) — multi-language repos, repos with no manifest, empty repos
  - Handle network failures, rate limits, missing GitHub repo links gracefully (don't crash, show a useful message)
- [ ] **Session 2:**
  - Write a handful of automated tests (`pytest`) for the scoring logic and language detection — these are cheap to write and are a good resume signal
  - Clean up CLI help text (`--help` output) for every command

**Reference:** N/A — hardening pass

---

## Week 11 — Packaging & Publishing (Optional but recommended)
**Goal by end of week:** `pipx install pkgrec` works for a stranger on the internet.

- [ ] **Session 1:**
  - Finalize `pyproject.toml` metadata (description, license, entry point), write the actual README for end users (separate from this roadmap)
  - Build the package (`python -m build`), test install locally via `pipx install ./dist/pkgrec-*.whl`
- [ ] **Session 2:**
  - Create a PyPI account, upload via `twine upload dist/*`
  - Verify `pipx install pkgrec` works fresh on a clean environment/machine

**Reference:** Guide §4.1–4.4

---

## Week 12 — Homebrew Tap + Portfolio Polish (Optional)
**Goal by end of week:** `brew install pkgrec` works via your own tap, and the project is presentable for a resume/portfolio.

- [ ] **Session 1:**
  - Create the `homebrew-pkgrec` tap repo, generate the formula (via `homebrew-pypi-poet` from your `pyproject.toml`)
  - Test locally with `brew install --build-from-source`
- [ ] **Session 2:**
  - Write up the project README with screenshots/GIF of the tool in action, add an architecture section explaining the design decisions (why registry APIs over scraping, why dry-run over custom resolver, etc. — this is what makes it interview-worthy)
  - Optional stretch: expand language coverage to Go/Rust/Java if time allows

**Reference:** Guide §4.6, §4.7

---

## Quick Reference: Weekly Goals at a Glance

| Week | Goal |
|---|---|
| 1 | `pkgrec scan` detects languages |
| 2 | Manager detection + context caching (`status`) |
| 3 | Real PyPI/npm metadata + search |
| 4 | Local metadata caching + semantic similarity scoring |
| 5 | Health/security scoring (GitHub + OSV.dev) |
| 6 | Working `pkgrec search` with real ranked results |
| 7 | Interactive navigable results UI |
| 8 | Conflict check + full install flow |
| 9 | `doctor`, `history`, `info`, `config`, `cache clear` |
| 10 | Testing, error handling, edge cases |
| 11 | *(optional)* Published to PyPI, `pipx install pkgrec` works |
| 12 | *(optional)* Homebrew tap + portfolio polish |

**Minimum viable finish line:** Week 10. Weeks 11–12 are distribution/portfolio polish — valuable, but the tool is fully functional and demoable without them.