# HTB Writeups — AGENTS.md

GitHub Pages site for Hack The Box machine walkthroughs, authored as static HTML.

## Repo state

- **Git**: 0 commits, no remote, branch `master`. First commit must include `.gitignore`.
- **Structure**: writeups live at repo root as `.md` source files. HTML output for GitHub Pages is manual (no build step yet).
- **SDD**: managed via `openspec/` (file artifacts) + Engram (persistent memory).

## Architecture

- **Two page types**: `index.html` (home/catalog) and per-machine writeup pages (e.g. `responder.html`).
- **No framework**: vanilla HTML + CSS. Keep it dependency-free so it deploys to any static host with zero config.
- **Design**: dark theme with terminal/cybersecurity aesthetic. Consistent nav bar, syntax-highlighted code blocks, section anchors for deep linking.

## Workflow

1. Write the walkthrough as Markdown (source of truth).
2. Convert/publish to HTML for the site.
3. Add entry to index page.
4. Commit both HTML files together.

## SDD conventions

- `sdd-init` already ran — project is bootstrapped as `htb-writeups` with hybrid persistence (OpenSpec + Engram).
- Strict TDD is **disabled** (no code to test).
- Changes follow the SDD dependency graph: `propose → spec → design → tasks → apply → verify → archive`.
- Session preflight is required before any SDD command (pace, artifact store, PR strategy, review budget).

## Gotchas

- **No commits exist yet.** First `sdd-apply` must include `.gitignore` and initial commit.
- **No remote configured.** GitHub Pages needs a remote (likely `origin` on `main` branch).
- **Single-file project.** Adding a new writeup = new `.md` source + new `.html` page + update index.
- **SDD preflight question gate** — every SDD session starts with four grouped questions (pace, artifacts, PRs, review budget).
